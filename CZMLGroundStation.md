This page describes the content of a CZML document. Please read [Get Started](https://gitlab.orekit.org/Zudo/oreczml/-/wikis/Get-Started) for an explanation of how a CZML document is put together.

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

**billboard** - [Billboard](Billboard) : A 2D object that allows to display a given image to represents the ground station. _default_ : A 2D image representing a ground station will be used.

**position** - [Position](Position) : The position in a given frame of the ground station

## Other parameters

**multipleName** - List of String : A list of all the names when several ground stations are inputted.

**multipleId** - List of String : A list of all the id when several ground stations are inputted.

**multipleAvailability** - [List of TimeInterval](https://cesium.com/learn/cesiumjs/ref-doc/TimeInterval.html) : A list of all the availalability when several ground stations are inputted.

**positionOnEarth** - [Vector3d](https://www.hipparchus.org/apidocs/org/hipparchus/geometry/euclidean/threed/Vector3D.html) : The cartesian position of the point on the surface of the earth.

**multiplePositionOnEarth** - [List of Vector3D](https://www.hipparchus.org/apidocs/org/hipparchus/geometry/euclidean/threed/Vector3D.html) : All the cartesian positio of the points on the surface of the earth when several ground stations are inputted.

**groundStation** - [GroundStation](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/estimation/measurements/GroundStation.html) : The Orekit GroundStation object built from the czml ground station.

**multipleGroundStations** - [List of GroundStation](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/estimation/measurements/GroundStation.html) : All the orekit GroundStation objects built when several ground stations are inputted.

**positionObject** - [Position](Position) : The position of the object to be written in the czml file.

**multiplePositionObject** - [List of Position](Position) : All the position of the objects to be written when several ground stations are inputted.

# Build

The CZML ground stration object can be build with :

* A name, an id, an [availability](https://cesium.com/learn/cesiumjs/ref-doc/TimeInterval.html), a [position](Position), a [billboard](Billboard) :

```Java
CZMLGroundStation groundStation = new CZMLGroundStation(name, id, availability, position, billboard);
```

* An [TopocentricFrame](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/frames/TopocentricFrame.html) :

```Java
CZMLGroundStation groundStation = new CZMLGroundStation(topocentricFrame);
```

* A [List of TopocentricFrame](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/frames/TopocentricFrame.html) : (**This function can create several groundStation, with each topocentricFrame assigned to each station**)

```Java
CZMLGroundStation groundStation = new CZMLGroundStation(topocentricFrameList);
```