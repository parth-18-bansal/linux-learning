**1. check resource**
```bash
kubectl get deployments -A
kubectl get endpointslices
kubectl get endpointslices -l kubernetes.io/service-name=web
```

**2. detailed info**
```bash
kubectl describe <resourcetype> <resourcename>
kubectl get node -o wide
```

**3. direct access of etcd**
```bash
etcdctl get /registry/services/specs/default/kubernetes --endpoints=http://127.0.0.1:2379 | strings
```

**4. Configuration of resource**
```bash
kubectl get clusterroles system:kubelet-api-admin -o yaml
```

**5. hitting some api and asking kubelet of that node to get the info**
```bash
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/metrics"
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/stats/summary"
```


---
## Trouble-shooting
**1. to see the logs of containers inside pod**
```bash
kubectl logs <pod-name> -c <container-name>
```

**2. run command inside container**
```bash
kubectl -n kube-system exec ds/cilium -- cilium-dbg service host
```
- -c flag to specify the container name in which we want to execute the command
- ds = daemone set we can specify the pod name like this also.
