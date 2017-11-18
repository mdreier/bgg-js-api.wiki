# Methods

| Action | Method | URL |
| ------ | ------ | --- |
| Read   |        | |
| Create | POST   | `https://boardgamegeek.com/api/collectionitems` |
| Update | PUT    | `https://boardgamegeek.com/api/collectionitems/<ITEM_ID>` |
| Search | GET    | `https://boardgamegeek.com/api/collections?objectid=<OBJECT_IC>&objecttype=thing&userid=<USER>` |

# Request Data

# Response Data

# Samples

## Sample request

```JSON
{
  "item": {
    "objecttype": "thing",
    "objectid": "45315",
    "objectname": "Dungeon Lords",
    "quantity": 1,
    "collid": "0",
    "pricepaid": 40,
    "pp_currency": "EUR",
    "currvalue": 38,
    "cv_currency": "EUR",
    "status": {
      "own": true,
      "prevowned": true,
      "fortrade": true,
      "wanttoplay": true,
      "want": true,
      "wanttobuy": true,
      "preordered": true,
      "wishlist": true,
    },
    "textfield": {
      "comment": {
        "value": "Public Comment"
      }
    },
    "privatecomment": "Private Comment",
    "rating": "10",
    "acquisitiondate": "2016-03-08",
    "acquisitiondateobj": "2016-03-07T23:00:00.000Z",
    "acquiredfrom": "Acquired From",
    "invdate": "2017-11-18",
    "invdateobj": "2017-11-17T23:00:00.000Z",
    "invlocation": "Home"
  }
}
```

## Sample Response - Create/Update



## Sample Response - Search

```JSON
{
  "items": [
    { <Same Structure as single item> }
  ]
}
```