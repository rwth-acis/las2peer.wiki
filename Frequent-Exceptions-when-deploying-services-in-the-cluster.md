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

## Exception: i5.las2peer.security.InternalSecurityException: deserializiation problems with decryption!

```
problematic message:
<las2peer:message>
	<sendingNode encoding="base64">...</sendingNode>
	<content encoding="base64">...</content>
	<signature encoding="base64" method="SHA256withRSA">...</signature>
</las2peer:message>
Exception: i5.las2peer.security.InternalSecurityException: deserializiation problems with decryption!
i5.las2peer.security.InternalSecurityException: deserializiation problems with decryption!
	at i5.las2peer.communication.Message.open(Message.java:708)
	at i5.las2peer.communication.Message.open(Message.java:610)
	at i5.las2peer.security.ServiceAgentImpl.receiveMessage(ServiceAgentImpl.java:125)
	at i5.las2peer.p2p.Node.receiveMessage(Node.java:929)
	at i5.las2peer.p2p.pastry.NodeApplication$2.run(NodeApplication.java:485)
	at java.base/java.lang.Thread.run(Thread.java:832)
Caused by: i5.las2peer.serialization.SerializationException: IO problems
	at i5.las2peer.serialization.SerializeTools.deserialize(SerializeTools.java:91)
	at i5.las2peer.serialization.SerializeTools.deserializeBase64(SerializeTools.java:117)
	at i5.las2peer.communication.Message.open(Message.java:701)
	... 5 more
Caused by: java.io.InvalidClassException: i5.las2peer.api.p2p.ServiceVersion; local class incompatible: stream classdesc serialVersionUID = {{id}}, local class serialVersionUID = 1
	...
```
The origin of the issue is still unknown.

To fix it try to update to the latest las2peer core version (right now 1.1.2)

Also, note that the `lib` folder might contain an old las2peer bundle. Make sure to delete that one also when building the docker container locally