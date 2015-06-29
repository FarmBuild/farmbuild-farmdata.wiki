FarmData provides a standard data format which is understood by FarmBuild components.

# FarmData structure:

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
