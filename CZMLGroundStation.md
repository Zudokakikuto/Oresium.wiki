This page describes the content of a CZML document. Please read the [Tutorial](Tutorial) for an explanation of how a CZML document is put together.

**Implements** : [CZMLPrimaryObject](CZMLPrimaryObject)

**Extends** : [AbstractPrimaryObject](AbstractPrimaryObject)

**Example** :

```json
{
    "id":"Toulouse Frame",
    "name":"Toulouse Frame",
    "availability":"2022-01-17T12:00:00Z/2022-01-17T13:00:00Z",
    "billboard":{
      "horizontalOrigin":"CENTER",
      "color":{
        "rgba":[
          0,255,255,195
        ]
      },
      "image":"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAAJcEhZcwAADsMAAA7DAcdvqGQAAACvSURBVDhPrZDRDcMgDAU9GqN0lIzijw6SUbJJygUeNQgSqepJTyHG91LVVpwDdfxM3T9TSl1EXZvDwii471fivK73cBFFQNTT/d2KoGpfGOpSIkhUpgUMxq9DFEsWv4IXhlyCnhBFnZcFEEuYqbiUlNwWgMTdrZ3JbQFoEVG53rd8ztG9aPJMnBUQf/VFraBJeWnLS0RfjbKyLJA8FkT5seDYS1Qwyv8t0B/5C2ZmH2/eTGNNBgMmAAAAAElFTkSuQmCC",
      "scale":1.5,
      "show":true
    },
    "label":{
      "fillColor":{
        "rgba":[
          0,255,255,255
        ]
      },
      "font":"11pt Lucida Console",
      "horizontalOrigin":"LEFT",
      "verticalOrigin":"CENTER",
      "text":"Toulouse Frame",
      "show":true
    },
    "position":{
      "interval":"2022-01-17T12:00:00Z/2022-01-17T13:00:00Z",
      "cartesian":[
        4624415.12018318,116587.90809901741,4376399.285187051
      ]
    }
  },
```

# Properties

**id** - String : Identification of the CZML ground station

**name** String : Name of the CZML ground station

**availability** - [TimeInterval](https://cesium.com/learn/cesiumjs/ref-doc/TimeInterval.html) : Time interval where the CZML ground station is displayed.

**description** - String : An optional description of the satellite, _default_ : "Nameless ground station".

The label is written in 11pt Lucida Console, and displays only the name of the ground station.

## Intrinsinc arguments

These arguments can be used to build a CZML ground station object :

**topocentricFrame** - [TopocentricFrame](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/frames/TopocentricFrame.html) : An Topocentric Frame object that represents the geodetic point on earth of the station and the associated frame.

**topocentricFrames** - [List of TopocentricFrame](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/frames/TopocentricFrame.html) : The list all of the topocentric frame when several ground stations are inputted.

**modelPath** - String : The path to the model used for the ground station.

**modelPathsInput** - List of String : The paths used to load several models when several stations are computed.

## Other parameters

**multipleName** - List of String : A list of all the names when several ground stations are inputted.

**multipleId** - List of String : A list of all the id when several ground stations are inputted.

**multipleAvailability** - [List of TimeInterval](https://cesium.com/learn/cesiumjs/ref-doc/TimeInterval.html) : A list of all the availalability when several ground stations are inputted.

**positionOnEarth** - [Vector3d](https://www.hipparchus.org/apidocs/org/hipparchus/geometry/euclidean/threed/Vector3D.html) : The cartesian position of the point on the surface of the earth.

**multiplePositionOnEarth** - [List of Vector3D](https://www.hipparchus.org/apidocs/org/hipparchus/geometry/euclidean/threed/Vector3D.html) : All the cartesian positio of the points on the surface of the earth when several ground stations are inputted.

**billboard** - [Billboard](Billboard) : The billboard is used when no 3D models are used and a 2D image is necessary to display the station.

**multipleBillboards** - [List of Billboard](Billboard) : The list of billboard that is used to display 2D images when no 3D models are used with several stations.

**model** - [CzmlModel](CzmlModel) - The model loaded for the station (can be a 2D or 3D model).

**multipleModel** - [List of CzmlModel](CzmlModel) - The list of models when several stations are computed with different models.

**positionObject** - [Position](Position) : The position of the object to be written in the czml file.

**multiplePositionObject** - [List of Position](Position) : All the position of the objects to be written when several ground stations are inputted.

**modelPaths** - List of String : The list of all the paths used for the models.

# Build

The ground station object can be build with only a topocentric frame or a list of topocentric frames. 
In order to build the ground station you should use the [ground station builder](CzmlGroundStationBuilder). Be cause there are 2 ways of building a ground station (one station or several station), there are 2 builders :

```java
// Single station builder
final CzmlGroundStation singleStation = CzmlGroundStation.builder(topocentricFrame).build();
// Multiple stations builder
final CzmlGroundStation multipleStations = CzmlGroundStation.builder(listOfTopocentricFrames).build();
```

This way you can add a model to a single ground station like this : (model to several stations can be add too)

```java
// Single station builder
final CzmlGroundStation singleStation = CzmlGroundStation.builder(topocentricFrame).withModel(modelPath).build();
```