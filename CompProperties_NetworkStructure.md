To define a structure for a network, you need to attach a Comp_NetworkStructure to it.
This framework allows your network structures to be part of multiple networks at once, defined in the <networks> list.

Another unique feature is the option to set a unique "connection pattern", this will set the cells other transmitters can connect to. In case you want your piping to be unique for a structure.

```XML
<li TeleCore.CompProperties_NetworkStructure>
    <networks>
        <li>
            <!--<workerType>TeleCore.NetworkComponent</workerType> Allows you to set a subclass of NetworkComponent. -->
            <networkDef></networkDef>
            <containerProps></containerProps>
            <networkRoles></networkRoles>
            <networkDefForValues></networkDefForValues>
            <handledValues></handledValues>
        </li>
    </networks>
    <!-- -->
    <connectionPattern>
    #+#
    +++
    #+#
    </connectionPattern>
</li>
```