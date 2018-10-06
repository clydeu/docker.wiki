1. Use _docker login_ command
`docker login -u <username> -p <password> -e <email> <server>`.
2. Create _docker-registry_ secret
`kubectl create secret docker-registry regcred --docker-server=<server> --docker-username=<username> --docker-password=<password> --docker-email=<email>`.

Reference: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/