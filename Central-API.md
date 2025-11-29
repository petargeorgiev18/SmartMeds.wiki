# API
## Hospital
* POST /hospitals/register - create new hospital (body: {string name, string city, string address})
* GET /hospitals/get/{id} - get hospital by id 

## Listings
* POST /listings/create - create new listing (body: {double price, date expiration, int quantity, long medicineFK}, query param: {long hospitalId})
* GET /listings/get-all - gets all listings
* GET /listings/get-by-hospital - get listings for hospital (query param: {long hospitalId})
* GET /listings/get/{id} - get listing by id
* DELETE /listings/delete/{id} - deletes listing by id

## Requests
* POST /requests/create - create request (body: {long from, long to, int amount, long medicineFK, date expirationDate})