**1. check resource**
```bash
kubectl get deployments -A
kubectl get endpointslices
kubectl get endpointslices -l kubernetes.io/service-name=web
```

**2. Detailed Info**
```bash
kubectl describe <resourcetype> <resourcename>
kubectl get node -o wide
```

**3. Direct access of ETCD**
```bash
etcdctl get /registry/services/specs/default/kubernetes --endpoints=http://127.0.0.1:2379 | strings
```

**4. Configuration of resource**
```bash
kubectl get clusterroles system:kubelet-api-admin -o yaml
```

**5 hitting some api and asking kubelet of that node to get the info**
```bash
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/metrics"
kubectl get --raw "/api/v1/nodes/<node-name>/proxy/stats/summary"
```


---
## Trouble-shooting
**1. To see the logs of containers inside pod**
```bash
kubectl logs <pod-name> -c <container-name>
```