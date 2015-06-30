FarmData provides a standard data format which is understood by FarmBuild components.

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

# Attributes description
* `version`: Version number of the farmdata block. Use this attribute to maintain multiple versions of your farmdata.
* `dateCreated`: Creation date of the farmdata block. This date is a string representation of the date in American English.
* `dateLastUpdated`: Last updated date of the farmdata block. Similar to `dateCreated`, it is a string representation of the date in American English.
* `id`: Optional id value that can be used to link farmdata block with third party systems.
* `name`: Farm's name. A string value that represents your farm name.
* `area`: Farm's area. A JavaScript [Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number) that shows area of the farm. Value will be in the unit specified with `areaUnit` attribute. This area is derived from farmdata geometry and if farm's geometry is changed, area should be calculated and updated as well.