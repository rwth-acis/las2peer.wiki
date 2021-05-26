This page contains information about frequent exceptions and how to fix them

* Exception registry configuration file incomplete!
This problem most likely stems from the fact that you have not provided a valid registry configuration. The information which is required has the following form:
```
endpoint = 
gasPrice = 
gasLimit = 
communityTagIndexAddress = 
userRegistryAddress = 
reputationRegistryAddress = 
serviceRegistryAddress = 
```
Most namespaces provide a Config Map storing the configuration. You can provide it in your deployment file