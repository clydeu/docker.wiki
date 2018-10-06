1. Create busy box pod `kubectl create -f https://k8s.io/examples/admin/dns/busybox.yaml`.
2. Use nslookup `kubectl exec -ti busybox -- nslookup <service name>`.


Reference: https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/