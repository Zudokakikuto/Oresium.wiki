This page describes the content of a CZMLSecondaryObject document. Please read [CZMLSecondaryObject](/Zudo/oreczml/-/wikis/CZMLSecondaryObject) for the intern architecture of CZMLPrimaryObjects.

# Cylinder

The cylinder object is used here in order to create a geometric cone to display the [Visibility Cone](VisibilityCone), but has a builder that allows other usages if needed.

**Implements** : [CZMLSecondaryObject](/Zudo/oreczml/-/wikis/CZMLSecondaryObject)

**Example** :

```json
    "cylinder":{
      "bottomRadius":10,
      "topRadius":31188660.731582925,
      "length":3464000,
      "material":{
        "solidColor":{
          "color":{
            "rgba":[
              0,0,0,0
            ]
          }
        }
      },
      "heightReference":"CLAMP_TO_GROUND"
    }
```

# Properties

**availability** - [TimeInterval](https://cesium.com/learn/cesiumjs/ref-doc/TimeInterval.html) : Time interval when the cylinder is displayed.

**lenght** - double : The lenght base-to-base of the cylinder. _default_ : (Let `a` the semi major axis of the satellite) <span dir="">\\frac{a}{2}</span> .

**topRadius** - double : The radius of the top base of the cylinder. _default_ : <span dir="">lenght \* \\tan{angleOfAperture}</span> .

**bottomRadius** - double : The radius of the bottom base of the cylinder. _default_ : 10.0

**cesiumHeightReference** - [CesiumHeightReference](https://github.com/AnalyticalGraphicsInc/czml-writer/blob/main/DotNet/CesiumLanguageWriter/CesiumHeightReference.cs) : The height reference of an object, which indicates if the object's position is relative to terrain or not. It can take several values :

* `NONE` : The position is absolute.
* `CLAMP_TO_GROUND` :
* `RELATIVE_TO_GROUND` : The position is clamped to the terrain
* _default_ : `CLAMP_TO_GROUND` : The position height is the height above the terrain.

**color** - [Color](https://docs.oracle.com/javase/8/docs/api/java/awt/Color.html) : The RGBA color of the cylinder. _default_ : red = 255, green = 255, blue = 255, alpha = 50.

**show** - boolean : Whether or not the cylinder is shown. _default_ : true.

**position** - [Position](Position) : The position of the cylinder in a given frame.

## Intrinsinc arguments

These arguments can be used to build a cylinder object :

**angle of aperture** - Double : The angle of aperture of the station.

**topocentricFrame** - [TopocentricFrame](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/frames/TopocentricFrame.html) : An Orekit Topocentric Frame object

# Build

The cylinder object can be build with :

* A lenght, a radius of the top base, a radius of the bottom base, a color, a position, a cesiumHeightReference :

```java
Cylinder cylinder = new Cylinder(lenght, topRadius, bottomRadius, color, position, cesiumHeightReference);
```

* A [CZMLGroundStation](CZMLGroundStation), a [Satellite](Satellite), an angle of aperture :

```java
Cylinder cylinder = new Cylinder(groundStation, satellite, angleOfAperture);
```

* A [CZMLGroundStation](CZMLGroundStation), an angle of aperture :

```java
Cylinder cylinder = new Cylinder(groundStation,angleOfAperture);
```

* A [TopocentricFrame](https://www.orekit.org/site-orekit-development/apidocs/org/orekit/frames/TopocentricFrame.html), a [Header](Header), an angleOfAperture :
```java
Cylinder cylinder = new Cylinder(topocentricFrame, header, angleOfAperture);
```
