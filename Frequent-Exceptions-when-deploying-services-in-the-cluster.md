# Frequent exceptions

This page contains information about frequent exceptions and how to fix them

## Exception registry configuration file incomplete!

This problem most likely stems from the fact that you have not provided a valid registry configuration in your docker container. The information which is required has the following form:

```properties
endpoint =
gasPrice =
gasLimit =
communityTagIndexAddress =
userRegistryAddress =
reputationRegistryAddress =
serviceRegistryAddress =
```

Most namespaces provide a Config Map storing the configuration. You can provide it in your deployment file. The volume should be mounted to the `/src/etc/i5.las2peer.registry.data.RegistryConfiguration.properties` location.

Example:

```yml
# ...
spec:
  volumes:
    - name: registry-config-volume
      configMap:
        name: registry-config
  containers:
    - name: your-service-name
      # ...
      volumeMounts:
        - name: registry-config-volume
          mountPath: >-
            /src/etc/i5.las2peer.registry.data.RegistryConfiguration.properties
          subPath: registry-config.properties
# ...
```

Alternatively, the main las2peer node which is running as an ethereum node provides this configuration file, which can be accessed trough the default port `8001`.
So by providing the global env variable `LAS2PEER_ETH_HOST` hinting at the main las2peer node which is running as an ethereum and inserting this into your docker entrypoint if not already there:

```sh
ETH_PROPS_DIR=/app/las2peer/etc/
ETH_PROPS=i5.las2peer.registry.data.RegistryConfiguration.properties

if [ -n "$LAS2PEER_ETH_HOST" ]; then
    echo Replacing Ethereum client host in config files ...
    ETH_HOST_SUB=$(host $LAS2PEER_ETH_HOST)
    sed -i "s|^endpoint.*$|endpoint = http://${LAS2PEER_ETH_HOST}|" "${ETH_PROPS_DIR}${ETH_PROPS}"
    echo done.
fi
```

The configuration file can be downloaded from the node itself. Pay attention of the `ETH_PROPS_DIR` as it may vary depending on your Dockerfile.
