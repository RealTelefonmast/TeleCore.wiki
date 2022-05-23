This framework adds a sophisticated extendable Pipe-Network system to RimWorld.
Basic behaviour is fully configurable in XML, while more complex functionality can easily be extended with custom ThingComps.
The networks work with a custom container-based value system, with each structure in a network able to fulfill multiple pre-defined roles.

///Image

## Creating a NetworkDef

```xml
<TeleCore.NetworkDef>
	<defName>YourNetworkDef</defName>
        <!-- Defines a the Network Controller, if not empty, this structure will be necessary for the Network to operate. -->
	<controllerDef>TiberiumNetworkController</controllerDef>
	<!-- Defines a the main piping structure for this Network. -->
        <transmitterDef>TiberiumPipe</transmitterDef>
        <!-- Allows you to set a custom portable container def, for all NetworkContainers with "leaveContainer" set to true. -->
        <portableContainerDef></portableContainerDef>
        <!-- Custom GraphicData for all pipes in the network -->
	<transmitterGraphic></transmitterGraphic>
        <!-- Custom GraphicData for the connection overlay of the NetworkDef -->
	<overlayGraphic></overlayGraphic>
</TeleCore.NetworkDef>
```