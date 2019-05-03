
##### POST /api/requests/dispatch
###### Headers
```
X-Access-Token:token
```
###### Request
```
{
    "orderId": 1,
    "rad":     5,         //optional
    "long":    106.703003,
    "lat":     -6.25254011,
    "unit":    "km",      //optional
    "size":    3,         //optional
}
```
###### Response
```json
{
   "requestId": "11512afEs",
   "orderId": 14123,
   "userId": 1377098,
   "acceptedBy": null,
   "canceled": false,
   "note": "",
   "openedAt": "2019-02-15T10:51:30.111Z",
   "closeAt": "2019-02-15T10:51:30.111Z",
   "createdAt": "2019-02-15T10:51:30.111Z",
   "agentDetail": null
}
```

##### GET /api/requests/{orderId}
###### Headers
```
X-Access-Token:token
```
###### Response
```json	
{
   "requestId": "11512afEs",
   "orderId": 14123,
   "userId": 1377098,
   "acceptedBy": null,
   "canceled": false,
   "note": "",
   "openedAt": "2019-02-15T10:51:30.111Z",
   "closeAt": "2019-02-15T10:51:30.111Z",
   "createdAt": "2019-02-15T10:51:30.111Z",
   "agentDetail": null
}
```

##### GET /api/requests/{orderId}/receive?publicId=faa0beb6-102e-41d2-9b7c-21a168292fc7
###### Headers
```
X-Access-Token:token
```

###### Response
```json	
{
   "requestId": "11512afEs",
   "orderId": 14123,
   "userId": 1377098,
   "acceptedBy": 4317095,
   "canceled": false,
   "note": "",
   "openedAt": "2019-02-15T10:51:30.111Z",
   "closeAt": "2019-02-15T10:51:30.111Z",
   "createdAt": "2019-02-15T10:51:30.111Z",
   "agentDetail": {
        "id": "payfazz-store-faa0beb6-102e-41d2-9b7c-21a168292fc7",
        "realm": "payfazz",
        "type": "store",
        "typeId": "faa0beb6-102e-41d2-9b7c-21a168292fc7",
        "name": "didi",
        "longitude": 106.703003,
        "latitude": -6.25254011,
        "distance": 0,
        "unit": "km",
        "agentLevel": "regular",
        "province": "Banten",
        "city": "Kota Tangerang",
        "district": "Ciledug",
        "village": "Parung Serab",
        "address": "Jl H Safri Rt03/03 No 3 Belankang Indomaret",
        "zipcode": "15153",
        "products": ["Top-Up Saldo Payfazz", "Transfer Bank", "Top-Up Gopay", "Token PLN", "Data dan Pulsa Seluler", "Tagihan Pascabayar"],
        "storeType": "-",
        "operatingHour": "",
        "phone": "0817216676",
        "displayLocation": false,
        "displayPhone": false
    }
}
```

##### POST /api/requests/{orderId}/cancel
###### Headers
```
X-Access-Token:token
```

###### Request
```json
{
   "note": "canceling note",
}
```
###### Response
```json
{
   "requestId": "11512afEs",
   "orderId": 14123,
   "userId": 1377098,
   "acceptedBy": 4317095,
   "canceled": true,
   "note": "canceling note",
   "openedAt": "2019-02-15T10:51:30.111Z",
   "closeAt": "2019-02-15T10:51:30.111Z",
   "createdAt": "2019-02-15T10:51:30.111Z",
   "agentDetail": {
        "id": "payfazz-store-faa0beb6-102e-41d2-9b7c-21a168292fc7",
        "realm": "payfazz",
        "type": "store",
        "typeId": "faa0beb6-102e-41d2-9b7c-21a168292fc7",
        "name": "didi",
        "longitude": 106.703003,
        "latitude": -6.25254011,
        "distance": 0,
        "unit": "km",
        "agentLevel": "regular",
        "province": "Banten",
        "city": "Kota Tangerang",
        "district": "Ciledug",
        "village": "Parung Serab",
        "address": "Jl H Safri Rt03/03 No 3 Belankang Indomaret",
        "zipcode": "15153",
        "products": ["Top-Up Saldo Payfazz", "Transfer Bank", "Top-Up Gopay", "Token PLN", "Data dan Pulsa Seluler", "Tagihan Pascabayar"],
        "storeType": "-",
        "operatingHour": "",
        "phone": "0817216676",
        "displayLocation": false,
        "displayPhone": false
    }
}
```
