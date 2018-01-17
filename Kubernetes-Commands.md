### change context
kubectl config use-context [cluster-name]

### list pods
kubectl -n [app-name] get pods

### rails console
kubectl -n [app-name] exec [pod for console] -i -t /runner/init rails c