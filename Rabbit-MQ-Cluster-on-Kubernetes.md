Run the following commands in machine with Kubectl
1. kubectl create namespace rabbitmq-cluster
2. kubectl create -f [RBAC](https://github.com/clydeu/docker/blob/master/RabbitMQ_K8s/RBAC.yaml)
3. kubectl create -f [ConfigMap](https://github.com/clydeu/docker/blob/master/RabbitMQ_K8s/ConfigMap.yaml)
4. kubectl create -f [Service](https://github.com/clydeu/docker/blob/master/RabbitMQ_K8s/Service.yaml)
5. kubectl create -f [Pods](https://github.com/clydeu/docker/blob/master/RabbitMQ_K8s/Pods.yaml)

Reference
* RabbitMQ [Kubernetes plugin](https://github.com/rabbitmq/rabbitmq-peer-discovery-k8s/tree/master/examples/k8s_statefulsets)


