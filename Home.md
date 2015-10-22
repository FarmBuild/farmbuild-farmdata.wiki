<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [What is FarmData?](#what-is-farmdata)
- [FarmData structure:](#farmdata-structure)
- [FarmBuild attributes description](#farmbuild-attributes-description)
- [Component specific information for FarmData](#component-specific-information-for-farmdata)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# What is FarmData?
FarmData provides a standard data format which is used by FarmBuild components.

The FarmBuild components, including the web services and the Javascript based API sample code, deal with a common view of a farm comprising one or more paddocks. These paddocks can be optionally grouped into paddock groups. 

The farm itself and the paddocks are represented by a polygon, along with a name, area and possibly other information. 

There are a number of examples of farm data blocks in the FarmBuild GitHub repositories, such as [this one](https://github.com/FarmBuild/farmbuild-farmdata/blob/master/examples/susan-farm-final-example.json).

To facilitate the integration of the various components, a standard data model of a farm has been developed as part of FarmBuild, to serve as the shared block of data to be created, used by and passed between the components. This farm data block is passed into web services or loaded into the Javascript APIs, the farm data is parsed and used by the service or API and any data generated is added into the farm data block, before it is passed back from the web service or exported out of the API.

# FarmData structure:

```json
{
  "version": 1,
  "dateCreated": "2015-03-30T21:19:00",
  "dateLastUpdated": "2015-06-18T05:25:38.784Z",
  "id": "1432602446885",
  "name": "Susan's Farm",
  "area": 28.14975537903255,
  "areaUnit": "hectare",
  "geometry": {
    "type": "Polygon",
    "coordinates": [],
    "crs": "EPSG:4283"
  },
  "paddocks": [
    {
      "name": "P10",
      "_id": 1434598791135,
      "geometry": {
        "type": "Polygon",
        "coordinates": [],
        "crs": "EPSG:4283"
      }
    }
  ],
  "paddockGroups": [
    {
      "name": "A - Average Use and Soil Type Paddock",
      "paddocks": ["P10"]
    }
  ]
}
```

# FarmBuild attributes description
* `version`: Version number of the FarmData. Use this attribute to maintain multiple versions of your FarmData.

* `dateCreated`: Creation date of the FarmData. This date is a string representation of the date in American English. (Required)

* `dateLastUpdated`: Last updated date of the FarmData. Similar to `dateCreated`, it is a string representation of the date in American English. FarmBuild components update this date after applying any change to FarmData. (Required)

* `id`: Optional id value that can be used to link FarmData block with third party systems. (Optional)

* `name`: Farm's name. A string value that represents your farm name. (Required)

* `area`: Farm's area. A JavaScript [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) that shows area of the farm. Value will be in the unit specified with `areaUnit` attribute. This area is derived from FarmData geometry and if farm's geometry is changed, area should be calculated and updated as well. If you use FarmData in [webmapping](https://github.com/FarmBuild/farmbuild-web-mapping) component, this area will be updated after changing farm geometry. (Required)

* `areaUnit`: Area unit for farm's area value. Default unit among FarmBuild components is "hectare", if you are using any other unit you need to make sure to convert it back to hectare before passing to FarmBuild component which consumes it. (Required)

* `geometry`: Farm geometry object. This is a GeoJSON like object representing farm coordinates and data projection.
geometry must have: 
    * `type`: it can be '[Polygon](http://geojson.org/geojson-spec.html#id4)' or '[MultiPolygon](http://geojson.org/geojson-spec.html#id7)'. (Required)
    * `crs`: CRS identifier string. definition that describe coordinates projection. (Required)
    * `coordinates`: an array that represents farm coordinates data. Here you can find list of [supported projections](https://github.com/FarmBuild/farmbuild-web-mapping/blob/master/src/projections/README.md). (Required)

* `paddocks`: an array that represents farm paddocks, each paddock has following information:
    * `name`: Name of paddock. This must be a unique name, if you have duplicate name your farmdata block would be invalid. (Required)
    * `_id`: Unique identifier of this paddock, this property is used and managed by FarmBuild component to query paddock information. (Required)
    * `geometry`: Paddock geometry object. This is a GeoJSON like object representing farm coordinates and data projection.
geometry must have: 
        * `type`: Geometry type of paddock. It can be '[Polygon](http://geojson.org/geojson-spec.html#id4)' or '[MultiPolygon](http://geojson.org/geojson-spec.html#id7)'. (Required)
        * `crs`: CRS identifier string. definition that describe coordinates projection. (Required)
        * `coordinates`: an array that represents paddock coordinates data. Here you can find list of [supported projections](https://github.com/FarmBuild/farmbuild-web-mapping/blob/master/src/projections/README.md). (Required)

* `paddockGroups`: an array that represents paddock groups, each group has following informations:
    * `name`: Name of this group. This should be unique between groups. (Required)
    * `paddocks`: An array which represents paddocks in this group. Items are paddock names in this group.

# Component specific information for FarmData

As mentioned above FarmData is a standard data format that enables FarmBuild component to work with each other.

Apart from that some components like [Dairy Nutrient Calculator](https://github.com/FarmBuild/farmbuild-dairy-nutrient-calculator) or [Soil Sample Importer](https://github.com/FarmBuild/farmbuild-soil-sample-importer) maintain their own data block inside the FarmData to write and read their respected values.

To understand more about structure of the component specific data blocks, take a look at the FarmData section in wiki section of the FarmBuild components.