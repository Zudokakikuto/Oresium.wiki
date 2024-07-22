This page describes the interface that groups the caracteristics and functions of the primary objects of the CZML file generated.

# CZMLPrimaryObject

## Parameters

**STRING_WRITER** - [StringWriter](https://docs.oracle.com/javase%2F8%2Fdocs%2Fapi%2F%2F/java/io/StringWriter.html) : Writer that write strings inside the output

**OUTPUT** - [CesiumOutputStream](https://help.agi.com/STKComponentsJava/Javadoc/agi-foundation-cesium-CesiumOutputStream.html) : Output where the strings are written

**STREAM** - CesiumStreamWriter : A stream where the output will be put

## Functions

**generateCZML()** - void : Write the CZML corresponding to the associated object

**endFile()** - void : Write the end of the file after the last object (do not call this function if this is not the last object of the file)

