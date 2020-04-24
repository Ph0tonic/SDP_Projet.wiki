```json
{
  "groups":{
    "1":{
      "group_name": "Zinal",
      "base_location":{
        "latitude": 12,
        "longitude": 12
      },
      "search_location":{
        "latitude": 12,
        "longitude": 12
      },
      "heatmap": {
        //... TODO see
      },
      "markers": [
        {
          "id":1,
          "latitude": 12,
          "longitude": 12
        },
        {
          "id":2,
          "latitude": 12,
          "longitude": 12
        }
      ],
      //whitelist emails
      "operators": [ // Or google id it exist
        'test@gmail.com',
        'yep@bluewin.ch'
      ],
      //whitelist emails
      "rescuers": [ // Or google id it exist
        'test@gmail.com',
        'yep@bluewin.ch'
      ]
    },
    "2":{
      "group_name": "Verbier",
    }
  }
}
```