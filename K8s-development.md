### Note: As of July 2018, Docker CE for Windows has been added with [Kubernetes](https://blog.docker.com/2018/07/kubernetes-is-now-available-in-docker-desktop-stable-channel/).

1. Install [kubectl](https://chocolatey.org/packages/kubernetes-cli) and [minikube](https://kubernetes-cn.github.io/docs/tasks/tools/install-minikube/).
2. Run `minikube start` and let it download and install everything.
3. Make sure all pods have a status _running_ by running `kubectl get pods --all-namespaces`.
4. Run `minikube dashboard` to launch _Kubernetes dashboard_.
5. Apply deployments and services using _kubectl_ commands.
6. `minikube <service name>` will launch your service.

Note: Follow these [steps](https://medium.com/@JockDaRock/minikube-on-windows-10-with-hyper-v-6ef0f4dc158c) to run minikube side by side with other hyper-v resources like Docker machine.