
# Config.yml
***
## CrossNetworkStorage - CNS
```yaml
NetworkShare:
  CrossNetworkStorage: #CNS is a custom network storage solution developed by me, with LPS in-mind
    Enabled: false #disable or enable the NetworkShare - REQUIRES A RESTART
    Address: 127.0.0.1 #this is the binding address of the proxy, this is how the server will communicate
    Port: 3000 #this is a additional port you need to open if the proxy is on a different network/machine to the server
    ServerID: #this server ID is generated on boot, this will be tagged by the CNS proxy
```