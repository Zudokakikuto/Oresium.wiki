This page describes the content of a CZML document. Please read [Get Started](Get-Started) for an explanation of how a CZML document is put together.

# Central Body Reference System

**Implements** : [CzmlPrimaryObject](CZMLPrimaryObjects)

**Extends** : [AbstractPrimaryObject](AbstractPrimaryObject)

This object creates three packets that are numbered from 0 to 2, that are polylines describes like this :

```json
{
    "id":"CENTRAL_BODY_REFERENCE_SYSTEM 0",
    "name":"Reference system of the central body",
    "availability":"2024-03-15T00:00:00Z/2024-03-15T10:00:00Z",
    "position":{
      "cartesian":[
        0,0,0
      ]
    },
    "polyline":{
      "width":2,
      "arcType":"NONE",
      "show":true,
      "distanceDisplayCondition":{
        "distanceDisplayCondition":[
          1,1000000000
        ]
      },
      "material":{
        "solidColor":{
          "color":{
            "rgba":[
              255,10,10,255
            ]
          }
        }
      },
      "positions":{
        "referenceFrame":"FIXED",
        "cartesian":[
          0.1,0.1,0.1,
          19134411,0,0
        ]
      },
      "show":{
        "interval":"2024-03-15T00:00:00Z/2024-03-15T10:00:00Z",
        "boolean":true
      }
    }
  }
```

# Properties

**id** - String : Identification of the Central Body Reference System object, _default_ : "CENTRAL_BODY_REFERENCE_SYSTEM {number from 0 to 2}".

**name** - String : Name of the Central Body Reference System, _default_ : "Reference system of the central body".

**availability** - [TimeInterval](https://cesium.com/learn/cesiumjs/ref-doc/TimeInterval.html) : Time interval when the Central Body Reference System is displayed, _default_ : The availability of the clock of the header.

## Intrinsic parameters

These arguments can be used to build a Central Body Reference System object :

**body** - [OneAxisEllipsoid](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/bodies/OneAxisEllipsoid.html) : The body to which the reference system must be fixed, _default_ : earth

**color1** - [Color](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html) : The color of the 'x' axis, _default_ : red

**color2** - [Color](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html) : The color of the 'y' axis, _default_ : green

**color3** - [Color](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html) : The color of the 'z' axis, _default_ : blue

# Build

The CentralBodyReferenceSystem object can be build with :

* Nothing :

```java
CentralBodyReferenceSystem system = new CentralBodyReferenceSystem();
```

* A [color1](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html), a [color2](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html), a [color3](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html) :

```java
CentralBodyReferenceSystem system = new CentralBodyReferenceSystem(color1, color2, color3);
```

* A [body](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/bodies/OneAxisEllipsoid.html), an id, a name, a [color1](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html), a [color2](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html), a [color3](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html) :

```java
CentralBodyReferenceSystem system = new CentralBodyReferenceSystem(body, id, name, color1, color2, color3);
```