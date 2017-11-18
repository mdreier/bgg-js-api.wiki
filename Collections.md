# Methods

| Action | Method | URL |
| ------ | ------ | --- |
| Read   |        | |
| Create | POST   | `https://boardgamegeek.com/api/collectionitems` |
| Update | PUT    | `https://boardgamegeek.com/api/collectionitems/<ITEM_ID>` |
| Search | GET    | `https://boardgamegeek.com/api/collections?objectid=<OBJECT_IC>&objecttype=thing&userid=<USER>` |

# Request Data

| Field | Type | Value |
| ----- | ---- | ------- |
| item | <object> | |
| - collid | String | Collection item ID |
| - versionid | Object | `null` |
| - objecttype | String | `"thing"` |
| - objectid | String | ID of the saved object, e.g. ID of the game |
| - imageid | String | ID of custom image, may be `null` |
| - publisherid | String | Name of the publisher, may be `null` |
| - languageid | String | ID of the game language, may be `null`|
| - year | String | Year field of the collection entry, may be `null` |
| - other	| String | Generic field, may be `null` |
| - barcode | String | Barcode, may be `null` |
| - user | Object | Not required during update |
| - - username | String | User name |
| - - avatar | Number | Avatar ?? |
| - - avatarfile | ?? | ?? |
| - - country | ?? | ?? |
| - - city | ?? | ?? |
| - - state | ?? | ?? |
| - - microbadges | Array | ??
| - - flagimgurl | ?? | ?? |
| - objectname	| String | Name of stored object, may be `null` |
| - sunglasses | ?? | ??, may be `null` |
| - images | Object | Not required during update |
| - - micro | String | https://cf.geekdo-images.com/images/picXXXXXX_mt.jpg |
| - - thumb | String | https://cf.geekdo-images.com/images/picXXXXXX_t.jpg |
| - status | Object | | 
| - - own | Boolean | true/false (Owned) |
| - - prevowned | Boolean | true/false (Previously owned) |
| - - fortrade | Boolean | true/false (For trade) |
| - - wanttoplay | Boolean | true/false (Want to play) |
| - - want | Boolean | true/false (want in trade) |
| - - wanttobuy | Boolean | true/false (want to buy) |
| - - preordered | Boolean | true/false (preordered) |
| - - wishlist | Boolean | true/false (on wish list) |
| - status_tstamp | Timestamp | Timestamp of last status change |
| - wishlistpriority | Number | 1 = Must Have, 2 = Love to have, 3 = Like to have, 4 = Thinking about it, 5 = Don't buy this |
| - pp_currency	| String | Currency for field `pricepaid` |
| - pricepaid | Number | Price paid |
| - cv_currency | String | Currency for field `currvalue` |
| - currvalue | Number | Current value |
| - quantity | Number | Quantity |
| - acquisitiondate | String | YYYY-MM-DD of acquisition |
| - acquiredfrom | String | Acquired From |
| - privatecomment | String | Private Comment |
| - invdate | String | YYYY-MM-DD of inventory |
| - invlocation | String | Inventory location |
| - textfield | Object | |
| - - privatecomment | Object | Private Comment |
| - - - value | String | Value (`null` for blank) |
| - - - rendered | String | Rendered Value (empty for blank) |
| - - comment | Object | Public Comment |
| - - - value | String | Value (`null` for blank) |
| - - - tstamp | String | YYYY-MM-DD  hh:mm:ss |
| - - - rendered | String | Rendered Value (empty for blank) |
| - - conditiontext | Object | |
| - - - value | String | Value (`null` for blank) |
| - - - tstamp | String | YYYY-MM-DD  hh:mm:ss |
| - - - rendered | String | Rendered Value (empty for blank) |
| - - wantpartslist | Object | |
| - - - value | String | Value (`null` for blank) |
| - - - tstamp | String | YYYY-MM-DD  hh:mm:ss |
| - - - rendered | String | Rendered Value (empty for blank) |
| - - haspartslist | Object | |
| - - - value | String | Value (`null` for blank) |
| - - - tstamp | String | YYYY-MM-DD  hh:mm:ss |
| - - - rendered | String | Rendered Value (empty for blank) |
| - - wishlistcomment | Object | |
| - - - value | String | Value (`null` for blank) |
| - - - tstamp | String | YYYY-MM-DD  hh:mm:ss |
| - - - rendered | String | Rendered Value (empty for blank) |
| - - customname | Object | |
| - - - value | String | Value (`null` for blank) |
| - - - tstamp | String | YYYY-MM-DD  hh:mm:ss |
| - - - rendered | String | Rendered Value (empty for blank) |
| - rating | Number | `1` - `10`, `null` for no rating |
| - rating_tstamp | String | Timestamp of rating update (YYYY-MM-DD hh:mm:ss) |
| - tstamp | String | Timestamp of current data (YYYY-MM-DD hh:mm:ss) |
| - postdate | String | Timestamp of last post (YYYY-MM-DD hh:mm:ss) |
| - lastmodified | String | Timestamp of last modification (YYYY-MM-DD hh:mm:ss) |
| - comment_tstamp | String | Timestamp of comment update (YYYY-MM-DD hh:mm:ss) |
| - review_tstamp | String | Timestamp of review update (YYYY-MM-DD hh:mm:ss) |
| - hasDetails | Boolean | true/false ′
| - pretty_status_string | String | |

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