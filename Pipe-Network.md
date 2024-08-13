An extendable pipe network for RimWorld.

Basic behavior is XML configurable with Custom ThingComps available for extensions.

Others have pipe systems. Why reinvent the wheel? My dream is for a system that is more akin to fluid flow utilizing pressure differences. Similar to Factorio.

![image](https://github.com/user-attachments/assets/5852c0ca-bce3-4123-bca8-5ed39ba71c5a)

## HowTo

### The Network
Is a `TeleCore.NetworkDef` xml. It informs the framework building roles within the network.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

  <TeleCore.NetworkDef>
    <!-- The internal name of your pipe network. -->
    <defName>YourNetworkDef</defName>

    <!-- The Network Controller, if not empty, this structure will be necessary for the Network to operate. -->
    <controllerDef></controllerDef>

    <!-- The main piping structure for this Network. -->
    <transmitterDef></transmitterDef>


    <!-- If set, uses the default container graphics with the provided label.
       [Optional] -->
    <containerLabel></containerLabel>

    <!-- Allows you to set a custom portable container def, for all NetworkContainers with "leaveContainer" set to true.
       [Optional] -->
    <portableContainerDef></portableContainerDef>


    <!-- Custom GraphicData for the connection overlay of the NetworkDef -->
    <overlayGraphic></overlayGraphic>

    <!-- Custom GraphicData for all pipes in the network -->
    <transmitterGraphic></transmitterGraphic>
  </TeleCore.NetworkDef>

</Defs>
```

#### Controllers
Defined in NetworkDef's `controllerDef`. Usually a child of [Tele_StationBase](https://github.com/RealTelefonmast/TeleCore/blob/0015fef67990afee7b8f4dbc98bfdea095b1eb5f/Defs/Buildings/Building_Bases.xml#L33). But, can be a custom ThingDef as well.

##### CompProperties NetworkStructure
Controllers need to have a `CompProperters_NetworkStructure` set in their `<networks` list to define a structure for the network. Multiple network structures may be defined, which allows the controller to take part in multiple pipe networks.

A patterns may also be set to define cells other transmitters may connect to. Just in In case you want your piping to be unique for a structure.

```XML
<comps Inherit="False">
  <li Class="TeleCore.CompProperties_Network">
    <networks>
      <li>
        <networkDef></networkDef>
        <roles>
          <!-- <li>Transmitter</li> -->
          <!-- <li>Controller</li>  -->
          <!-- <li>Storage</li> -->
        </roles>
        <volumeConfig>
          <capacity></capacity>
          <area></area>
          <elevation></elevation>
          <height></height>
          <values>
            <fromCollection></fromCollection>
          </values>
        </volumeConfig>
      </li>
    </networks>
    <!--
        If viewed in Rimworld, the following example would look like:

        #XX#
        X++X
        X++X
        #XX#

        within rimworld. Where...
            `+` is the building
            `X` are connection points
            `#` are unused tiles
            `|` are line delimiters.
    -->
    <generalIOConfig>
      <pattern>#XX#|X++X|X++X|#XX#</pattern>
    </generalIOConfig>
  </li>
</comps>
```

#### Containers
Defined in NetworkDef as `containerLabel` or `portableContainerDef`. Defaults to [PortableContainer](https://github.com/RealTelefonmast/TeleCore/blob/0015fef67990afee7b8f4dbc98bfdea095b1eb5f/Defs/ThingDefs/Items_Network.xml#L4) if a `portableContainerDef` is not provided. Containers are a thingDef which allows the transfer of a resource outside of a network. 

#### Transmitter (aka the Pipes)
Usually a child of [NetworkPipeBase](https://github.com/RealTelefonmast/TeleCore/blob/0015fef67990afee7b8f4dbc98bfdea095b1eb5f/Defs/Networks/Building_Network_Bases.xml#L4). Whatever gets the fluids from point A to point B.


## An Example Network
This is the network used in [Atmospheres Extended](https://github.com/RealTelefonmast/AtmospheresExtended/tree/main).

### NetworkDef
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>

  <TeleCore.NetworkDef>
    <defName>AtmosphericNetwork</defName>
    <containerLabel>Atmospheres</containerLabel>
    <transmitterDef>AtmosphericPipe</transmitterDef>
    <controllerDef>AtmosphericController</controllerDef>
    <transmitterGraphic>
      <texPath>Buildings/Network/Pipe_Air</texPath>
      <graphicClass>Graphic_Single</graphicClass>
    </transmitterGraphic>
    <overlayGraphic>
      <texPath>Buildings/Network/Pipe_Air_overlay</texPath>
      <graphicClass>Graphic_Single</graphicClass>
      <shaderType>MetaOverlay</shaderType>
      <color>(140, 230, 255)</color>
    </overlayGraphic>
  </TeleCore.NetworkDef>
  
</Defs>
```

### controllerDef
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
  <ThingDef ParentName="Tele_StationBase">
    <defName>AtmosphericController</defName>
    <label>Atmospheric Controller</label>
    <description>.</description>
    <thingCategories Inherit="false" />
    <altitudeLayer>Building</altitudeLayer>
    <passability>PassThroughOnly</passability>
    <drawerType>MapMeshAndRealTime</drawerType>
    <designationCategory>Atmospheric</designationCategory>
    <graphicData>
      <!-- Note, this is a place holder graphic -->
      <texPath>Things/Building/Power/WoodFiredGenerator</texPath>
      <graphicClass>Graphic_Single</graphicClass>
      <drawSize>(2,2)</drawSize>
    </graphicData>
    <statBases>
      <MaxHitPoints>200</MaxHitPoints>
      <WorkToBuild>1000</WorkToBuild>
      <Flammability>1.0</Flammability>
      <Beauty>-5</Beauty>
    </statBases>
    <size>(2,2)</size>
    <costList>
      <Steel>100</Steel>
      <ComponentIndustrial>5</ComponentIndustrial>
    </costList>
    <comps Inherit="False">
      <li Class="TeleCore.CompProperties_Network">
        <networks>
          <li>
            <networkDef>AtmosphericNetwork</networkDef>
            <roles>
              <li>Transmitter</li>
              <li>Controller</li>
              <li>Storage</li>
            </roles>
            <volumeConfig>
              <capacity>1000</capacity>
              <area>1</area>
              <elevation>0</elevation>
              <height>1</height>
              <values>
                <fromCollection>AtmosphericNetwork</fromCollection>
              </values>
            </volumeConfig>
          </li>
        </networks>
        <generalIOConfig>
          <pattern>#XX#|X++X|X++X|#XX#</pattern>
        </generalIOConfig>
      </li>
      <li Class="CompProperties_Power">
        <compClass>CompPowerTrader</compClass>
        <basePowerConsumption>1000</basePowerConsumption>
      </li>
    </comps>
    <rotatable>true</rotatable>
    <tickerType>Never</tickerType>
    <castEdgeShadows>false</castEdgeShadows>
    <staticSunShadowHeight>0</staticSunShadowHeight>	
    <fillPercent>1</fillPercent>			
    <surfaceType>Item</surfaceType>
    <modExtensions>
      <li Class="TeleCore.SubMenuExtension">
        <groupDef>TAEBasics</groupDef>
        <category>System</category>
      </li>
    </modExtensions>
  </ThingDef>
</Defs>
```

### transmitterDef
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
  <ThingDef ParentName="NetworkPipeBase">
    <defName>AtmosphericPipe</defName>
    <label>gas pipe</label>
    <description>This structure connects Atmospheric processing structures on the Atmospheric Network.</description>
    <building>
      <blueprintGraphicData>
        <texPath>Buildings/Network/Pipe_Air_blueprint</texPath>
        <graphicClass>TeleCore.Graphic_LinkedWithSame</graphicClass>
      </blueprintGraphicData>
    </building>
    <statBases>
      <MaxHitPoints>100</MaxHitPoints>
      <WorkToBuild>100</WorkToBuild>
      <Flammability>0.2</Flammability>
      <Beauty>-18</Beauty>
    </statBases>
    <costList>
      <Steel>5</Steel>
    </costList>
    <comps>
      <li Class="TeleCore.CompProperties_Network">
        <networks>
          <li>
            <networkDef>AtmosphericNetwork</networkDef>
            <roles>
              <li>Transmitter</li>
            </roles>
            <volumeConfig>
              <capacity>400</capacity>
              <area>1</area>
              <elevation>0</elevation>
              <height>1</height>
              <values>
                <fromCollection>AtmosphericNetwork</fromCollection>
              </values>
            </volumeConfig>
          </li>
        </networks>
      </li>
    </comps>
    <modExtensions>
      <li Class="TeleCore.SubMenuExtension">
        <groupDef>TAEBasics</groupDef>
        <category>System</category>
      </li>
    </modExtensions>
  </ThingDef>
</Defs>