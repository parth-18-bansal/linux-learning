## service

**A. Service in kubernetes get create in 3 layers**
   - service object
   - endpointslice object
   - ebpf program and ebpf map programmed on every node by agent(here cilium)

**B. flow:creation**
   - First, apiserver pick a free IP from the range defined via flag: service-cluster-ip-range.
      And write the service object in etcd with choosen free ip.
   - After that, there is endpointslice controller that monitors the services and pods.
     So when it sees a new service then it collects the ip of all the ready pods that have same
     labels as service and creates a endpointslice object via apiserver
   - This controller will keep updated the endpoint slice object as a new pod come or old pod get     deleted.
   - After that, cilium agent in every node will monitor the services and endpoint-
     slice object via apiserver and updates the eBPF maps accordlingly.

**C. flow:working**
   - Let say there are two pods A and B and pod B is behind service S
   - Now when pod A wants to talk to pod B then it will curl the service S
   - There is an eBPF program cli_sock4_connect that is hooked to "cgroup/connect4", so when 
     pod A will curl then connect system call will run and then this ebpf program will run.
   - this ebpf program do the translation(redirection), loadbalancing, connection tracking
     for example: let say pod A wants to connect to Pod B via service S. then this pod A will 
     curl the service S and then ebpf program will run which before creation of packet, change the
     destination ip from service S's IP to Pod B's ip.
   - this ebpf program do this redirection via ebpf maps.
   - there are two ebpf map: cilum_lb4_services_v2 and cilium_lb4_backends_v3,
   - in first ebpf map there is data store like this: key = <service_ip>, slot n and key: count or pod id number
   - second ebpf map stores data like this key = pod id number and value = pod's ip.
   - so ebpf program see the service ip and then find the pod ips that are connected to that services 
     and then change the redirection ip.
   - Also cilium agents monitors the service object and endpointslice object and update the ebpf maps
     accordingly.

**Note**: For understanding the how ip change works, we can refer the ebpf program: connect_block written in ebpf repo. 
