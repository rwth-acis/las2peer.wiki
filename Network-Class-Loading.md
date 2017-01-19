To make service replication possible the class files must be loadable from the network.

To circumvent manipulations all files are signed with the uploaders (usually developers) agent.

The dependency management is still handled by the build system, which generates a "fat"-jar. This jar file includes the service classes and all dependencies of the service.

Then the "fat"-jar can be uploaded to a las2peer network with the L2pNodeLauncher on any node instance. Therefore the jar and the developers agent with password is required. In the network all class files are identified by their service prefix and canonical name. Each class file is stored independently to improve performance.