# KEDA

## Goal

Learn how `KEDA` works in `k8s` and see test it our for yourself.

## Prerequisites

A `k8s` cluster.

## What we have

Let's start with a deployment dedicated to test horizontal pod autoscaling:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: php-apache
  namespace: testapp
spec:
  selector:
    matchLabels:
      run: php-apache
  template:
    metadata:
      labels:
        run: php-apache
    spec:
      containers:
      - name: php-apache
        image: registry.k8s.io/hpa-example
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 200m
          limits:
            cpu: 500m
```
, a service:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: php-apache
  namespace: testapp
spec:
  ports:
  - port: 80
  selector:
    run: php-apache
```
, and a namespace:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: testapp
```
If the yaml file is found in a directory named *testapp*, we can add it and other future yaml files to the cluster with the following command:
```sh
kubectl apply -f testapp
```

## Install KEDA

Let's download the yaml file for `KEDA` installation:
```sh
curl -L https://github.com/kedacore/keda/releases/download/v2.19.0/keda-2.19.0.yaml \
  -o keda/keda.yaml
```
Consider using a newer version in your case. Now we can apply it:
```sh
kubectl apply -f keda
```
Note: If you encounter:
```sh
The CustomResourceDefinition "scaledjobs.keda.sh" is invalid: metadata.annotations: Too long: may not be more than 262144 bytes
```
error, try using:
```sh
kubectl apply --server-side -f keda
```
instead. This bypasses client-side size limitations by letting the API server handle the resource creation. A `github` issue related to this can be found at https://github.com/kedacore/keda/issues/4740

## Basic understanding

To configure autoscaling for your `k8s` resources you can define a *ScaledObject* `k8s` resource. This object has a few important fields like *scaleTargetRef* field, where you define what exactly you want to scale, and 
*triggers*, which have various types, where you define what kind of metric or logic you want to use for autoscaling; most of the other fields you can set are configuration options.

In the documentation `KEDA` refers to the trigger types as *scalers*. While the horizontal pod autoscaler only supports CPU and memory, `KEDA` supports many more. A full list of them can be found at *https://keda.sh/docs/2.19/scalers/*

For all of the `KEDA` scalers you usually have to set up something other component, so that `KEDA` can retrieve information about the `k8s` resource you want to configure autoscaling.

## Trying things out

We want to start by configuring autoscaling based on CPU data. From the corresponding `KEDA` scaler documentation found at *https://keda.sh/docs/2.19/scalers/cpu/* we are instructed to first set up a metrics server. Let's find out if there already is one in our cluster:
```sh
kubectl get apiservices | grep metrics
```
If this returns nothing, we must add a metrics server.
To find out what version of the metrics server we need to add, we must first find out our cluster `k8s` version. Let's call:
```sh
kubectl version
```
We are interested in the server version. With this version, navigate in your browser to *https://github.com/kubernetes-sigs/metrics-server* to find out what version of the metrics server you should install. You can see all latest releases if you navigate to *https://github.com/kubernetes-sigs/metrics-server/releases* in your browser. Now we can download the right version:
```sh
curl -L https://github.com/kubernetes-sigs/metrics-server/releases/download/v0.8.1/components.yaml \
  -o metrics-server/metrics-server.yaml
```
Change the *0.8.1* version with the right one for your `k8s` cluster.
If your `k8s` cluster is not a distribution for production, and uses self-signed certificates, you need to add the *--kubelet-insecure-tls* flag:
```sh
sed -i '/- --cert-dir/a\
        - --kubelet-insecure-tls' \
metrics-server/metrics-server.yaml
```
Now apply the metrics server:
```sh
kubectl apply -f metrics-server
kubectl delete -f metrics-server
```
After 1 minute or so call:
```sh
kubectl get apiservices | grep metrics
```
again, and you should get something like:
```sh
v1beta1.metrics.k8s.io            kube-system/metrics-server   True        11m
```
Now calling:
```sh
kubectl top nodes
```
will also return meaningful information like:
```sh
NAME                 CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
kind-control-plane   160m         1%     825Mi           10%
```

Once the metric server is up and running we can create create an autoscaler for CPU usage:
```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: php-apache-scaler-cpu
  namespace: testapp
spec:
  scaleTargetRef:
    name: php-apache
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
  - type: cpu
    metricType: Utilization
    metadata:
      value: "50"
  pollingInterval: 5
  cooldownPeriod: 20
```
Let's apply it also:
```sh
kubectl apply -f testapp
```
If you now try to retrieve all resources from the *testapp* namespace by calling something like:
```sh
kubectl get $(kubectl api-resources --verbs=list --namespaced -o name | paste -sd ',' -) -n testapp
```
you will notice that a horizontal pod autoscaler was also created. The reason for it is that the `KEDA` scaler for CPU creates a horizontal pod autoscaler and works together with it to handle scaling.

Let's get to testing. In one terminal, run:
```sh
kubectl -n testapp run -i --tty load-generator --rm --image=busybox:1.28 --restart=Never -- \
  /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"
```
This will cause traffic on our testing app. the console here will show something like:
```sh
If you don't see a command prompt, try pressing enter.
OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!
```
In another terminal run:
```sh
kubectl -n testapp get hpa -w
```
You will notice here that the CPU usage starts to get higher and stay relatively high:
```sh
NAME                             REFERENCE               TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        1          7m53s
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 131%/50%   1         10        1          8m16s
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 250%/50%   1         10        3          8m31s
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 214%/50%   1         10        5          8m46s
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 62%/50%    1         10        5          9m1s
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 56%/50%    1         10        5          9m16s
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 60%/50%    1         10        6          9m31s
```
Note that the replicas starts to increase.
If you stop the traffic to our testing application in the first terminal by pressing *Ctrl+C*, you will see:
```sh
If you don't see a command prompt, try pressing enter.
OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!^C
```
After around 5 minutes, you will notice in the other terminals that pods are starting to scale down. So you will see something like:
```sh
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 52%/50%    1         10        6          9m46s
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 48%/50%    1         10        6          10m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 5%/50%     1         10        6          10m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        6          10m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        6          15m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        1          15m
```
But wait a bit, why did the scale down happened after 5 minutes? We configured: *cooldownPeriod: 20*, so my expectation is that scaling down should happen after 20 seconds, not 5 minutes. The reason for this is because the `KEDA` scaler for CPU creates a horizontal pod autoscaler and works together with it to handle scaling, so the *cooldownPeriod: 20* only applies to the `KEDA` scaler, while the horizontal pod autoscaler still has it's default cooldown period of 5 minutes. If we want to overwrite configuration of the horizontal pod autoscaler, we can extend our `KEDA` scaler like this:
```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: php-apache-scaler-cpu
  namespace: testapp
spec:
  scaleTargetRef:
    name: php-apache
  minReplicaCount: 1
  maxReplicaCount: 10
  triggers:
  - type: cpu
    metricType: Utilization
    metadata:
      value: "50"
  pollingInterval: 5
  cooldownPeriod: 20
  advanced:
    horizontalPodAutoscalerConfig:
      behavior:
        scaleDown:
          stabilizationWindowSeconds: 20
```
Let's update it:
```sh
kubectl apply -f testapp
```
If we now run:
```sh
kubectl -n testapp run -i --tty load-generator --rm --image=busybox:1.28 --restart=Never -- \
  /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"
```
to generate traffic to our application, the console here will show something like:
```sh
If you don't see a command prompt, try pressing enter.
OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!
```
In another terminal run:
```sh
kubectl -n testapp get hpa -w
```
You will notice here that the CPU usage starts to get higher and stay relatively high:
```sh
NAME                             REFERENCE               TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        1          27m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 179%/50%   1         10        1          28m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 111%/50%   1         10        4          28m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 88%/50%    1         10        4          28m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 55%/50%    1         10        8          28m
```
Note that the replicas starts to increase.
If you stop the traffic to our testing application in the first terminal by pressing *Ctrl+C*, you will see:
```sh
If you don't see a command prompt, try pressing enter.
OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!OK!^C
```
In this case, much faster you will notice that the replicas are starting to scale down:
```sh
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 15%/50%    1         10        8          29m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        8          29m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        3          29m
keda-hpa-php-apache-scaler-cpu   Deployment/php-apache   cpu: 0%/50%     1         10        1          29m
```
, so the cooldown period must be set up in the horizontal pod autoscaler also.

These values are for testing purposes. Consider optimizing the configuration for your cluster.

Some other configuration for `KEDA` scalers that you might want to look into is:
```yaml
spec:
  scaleTargetRef:
    apiVersion: apps/v1 
    kind: Deployment
  pollingInterval: 30
  cooldownPeriod: 300
  minReplicaCount: 0
  maxReplicaCount: 100
```
The values from my examaple are the default values. You should overwrite some of them for your scenario. Do note that the *minReplicaCount* has a default of 0. This does not work for all `KEDA` scalers. In our case, it will not work, because if the replica count were to be reduced to 0, there would be no more CPU utilization, and that would never change, so it would not make sence either way. But if the scaler is based from some input that has nothing to do with metrics related to the deployment, you could be able to use a *minReplicaCount* configuration with a value of 0 in a meaningful way.

## Scaling to 0

Let's cry out a `KEDA` scaler that can scale to 0. To achieve this without setting up other resources, we can test this with a cron scaler:
```sh
START=$(date -u --date='+30 seconds' '+%M %H %d %m *')
END=$(date -u --date='+1 minute 30 seconds' '+%M %H %d %m *')

cat <<EOF | kubectl apply -f -
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: cron-test
  namespace: testapp
spec:
  scaleTargetRef:
    name: php-apache
  minReplicaCount: 0
  maxReplicaCount: 5
  cooldownPeriod: 10
  triggers:
  - type: cron
    metadata:
      timezone: Etc/UTC
      start: "$START"
      end: "$END"
      desiredReplicas: "3"
EOF
```
We are creating a cron scaler that starts it's work after 30 seconds and ends it after 90 seconds, so 60 seconds after the start time. During this 60 seconds period, the replicas are set to be 3. With the minimum replica count set to 0, the target deployment should scale to 0 outside of the 60 seconds window. Do not that `KEDA` scalers have a cooling period also, so we set it to 10.

If you followed along, you will get the following error:
```sh
Error from server (Forbidden): error when creating "testapp/cron-scaler.yaml": admission webhook "vscaledobject.kb.io" denied the request: the workload 'php-apache' of type 'apps/v1.Deployment' is already managed by the ScaledObject 'php-apache-scaler-cpu'
```
, because the deployment is already managed by another autoscaler, so let's delete it:
```sh
kubectl delete -f testapp/cpu-scaling.yaml
```
Now you can create the cron scaler again.

Let's observe some results by calling:
```sh
kubectl -n testapp get hpa -w
```
This will show:
```sh
NAME                 REFERENCE               TARGETS             MINPODS   MAXPODS   REPLICAS   AGE
keda-hpa-cron-test   Deployment/php-apache   <unknown>/1 (avg)   1         5         0          4m2s
keda-hpa-cron-test   Deployment/php-apache   <unknown>/1 (avg)   1         5         0          4m8s
keda-hpa-cron-test   Deployment/php-apache   3/1 (avg)           1         5         1          4m46s
keda-hpa-cron-test   Deployment/php-apache   1/1 (avg)           1         5         3          5m1s
keda-hpa-cron-test   Deployment/php-apache   0/1 (avg)           1         5         3          5m31s
keda-hpa-cron-test   Deployment/php-apache   <unknown>/1 (avg)   1         5         0          5m46s
```
Delete it after you are done with it, so that you don't have to worry about it later:
```sh
kubectl -n testapp delete scaledobject cron-test
```

Now let's check the results. We notice that the replicas is set to 0 from the beginning, so scaling down to 0 works as expected. During the 60 minute window, we notice that the replicas start to increase to 1 and afterwards to 3, and shortly afterwards it goes down to 0 again, so the `KEDA` scaler did work as expected.

But there's something strange. We are observing the replicas with a command that retrieves data from the horizontal pod autoscaler, yet it shows the replica count going to 0, even though the horizontal pod autoscaler itself cannot scale to zero. So what's happening here? The answer lies in how `KEDA` and the horizontal pod autoscaler work together. For every ScaledObject, `KEDA` creates a horizontal pod autoscaler. The horizontal pod autoscaler is responsible for scaling the deployment from 1 to N replicas based on the metrics. However, `KEDA`'s operator itself handles the final step of scaling from 0 to 1 and from 1 back to 0. When the cron window is inactive, `KEDA` directly scales the deployment to 0. When the window starts, `KEDA` first scales it up to 1, which activates the horizontal pod autoscaler. The horizontal pod autoscaler then takes over and scales it up to the desired 3 replicas. When the window ends, the horizontal pod autoscaler scales it back down to 1, and after a brief cooldown, `KEDA` scales it the rest of the way to 0. This is why you can see the deployment reach 0 replicas even though a horizontal pod autoscaler exists.

## Where to go from here

Now that we have a basic understanding of `KEDA`, more an more scalers are developed. There are other scalers used more frequently in real-case scenarios, like `Kafka` for message queue lag, `RabbitMQ` for queue depth, or `Prometheus` for custom application metrics, all demonstrating `KEDA`'s power beyond traditional resource-based scaling, so you might want to check out some of those also.

## Cleanup

If you followed along, run the command to clean everything up:
```sh
kubectl delete scaledobject cron-test -n testapp
kubectl delete -f testapp
kubectl delete -f metrics-server
kubectl delete -f keda
```
