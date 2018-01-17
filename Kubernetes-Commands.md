### View what cluster are you on. (ALWAYS KNOW WHAT CLUSTER YOUR ON)
kubectl cluster-info

### View Namespaces on cluster (One Per application in Deis)
kubectl get ns

### view logs
kubectl -n [app-name] logs [pod]

### change context
kubectl config use-context [cluster-name]

### Viewing the Kubernetes dashboard
kubectl proxy

### list pods
kubectl -n [app-name] get pods

### rails console
kubectl -n [app-name] exec [pod for console] -i -t /runner/init rails c