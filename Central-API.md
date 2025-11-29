# API
## Hospital
* POST /hospitals/register - create new hospital (body: {string name, string city, string address})
* GET /hospitals/get/{id} - get hospital by id 

## Listings
* POST /listings/create - create new listing (body: {double price, date expirationDate, int quantity, long medicineFK}, query param: {long hospitalId})
* GET /listings/get-all - gets all listings
* GET /listings/get-by-hospital - get listings for hospital (query param: {long hospitalId})
* GET /listings/get/{id} - get listing by id
* DELETE /listings/delete/{id} - deletes listing by id

## Requests
* POST /requests/create - create request (body: {long from, long to, int amount, long medicineFK, date expirationDate})
* GET /requests/get/{id} - returns request by id
* GET /requests/get-all - returns all requests
* DELETE requests/delete/{id} - deletes request by id
* PUT requests//update-status/{id} - updates the status of a request (query param: {string status})
* GET requests/get-to-hospital/{id} - gets all requests to the hospital with given id
* GET requests/get-from-hospital/{id} - gets all requests from the hospital with given id
* GET requests/get-about-hospital/{id} - gets all requests from or to the hospital with given id

# Models

## Hospital

* long id - generated
* string name - size [1, 50]
* string city - size [1, 100]
* string address - non-empty
* List<Listings> listings - one to many

## Listing

* long id - generated
* double price
* int quantity > 1
* date expirationDate
* long medicineFK - unique
* Hospital hospital = Many to one

## Request

* Hospital from
* Hospital to
* int amount
* long medicineFK
* date expirationDate
* date postedAt
* string status = "PENDING". Size in [5, 20]