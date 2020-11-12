# Unite3D REST API Spec

Response Codes:
- 200 OK
- 201 Created
  - Response from succesful POST Request
- 400 Bad request
  - Accompanying JSON Response will detail what parameter were incorrect
- 401 Unauthorized
  - Invalid JWT Token in Header for Authorized Endoint
- 404 Not found
  - Incorrect Endpoint
- 405 Method Not Allowed
  - Used wrong HTTP Method on existing endpoint

## Models

- User
```jsonc
{
  "first_name": "string",
  "last_name": "string",
  "email": "string",
  "password": "string",
  "isVendor": "boolean"
}
```

- Printer
```jsonc
{
  "vendor": "FK -> User",
  "make": "string",
  "model": "string",
  "filaments": "string[]",
  "printDimensionX": "number",
  "printDimensionY": "number",
  "printDimensionZ": "number",
  "dimensionUnit": "string"
}
```

- Print Job
```jsonc
{
  "name": "string",
  "filament": "string",
  "fill": "number" # percentage,
  "model": "File",
  "primaryImage": "string", # base64
  "images": "List<string>", # base64
  "details": "string",
  "budget": "number",
  "acceptedVendorOfferID": "FK -> VendorOffer",
  "modeler": "FK -> User",
  "completed": "Boolean",
  "streetAddress": "string",
  "city": "string",
  "state": "string",
  "zip": "number"
}
```

-  Vendor Offer
```jsonc
{
  "vendor": "FK -> User",
  "printJobID" "FK -> Print Job"
  "bid": "number",
  "details": "string"
}
```

### Endpoint Definition Template

- Endpoint Name
  - Method: GET || POST || PUT || DELETE etc.
  - URI: /uri/to/this/endpoint/with/{urlparams}/in/{braces}
    - urlparams: description of this url parameter
    - braces: descripton of this url parameter
  - QueryParams (if present)
    - Required
      - key: valid-values
      - key: valid-values
    - Optional
      - key: valid-values
      - key: valid-values
  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "key": "type"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "key": "type"
    }
    ```

## Endpoints
**All fields in Request Bodies are required unless stated otherwise**

**Authorized Endpoints (all except for Login, Register, Verify, and Refresh) require the HTTP Header: `Authorization: Bearer <your_token>`. This verifies the current user, and provides the backend all it needs to know which user to CRUD data for.**

### Login ✅
  - Method: POST
  - URI: /user/login
  - **No Auth Header**
  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "email": "string",
      "password": "string" # Do not hash on front-end
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "token": "string",
      "user": {
        "id": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "isVendor": "boolean"
      }
    }
    ```
 
### Register ✅
  - Method: POST
  - URI: /user/register
  - **No Auth Header**
  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "first_name": "string",
      "last_name": "string",
      "email": "string",
      "password": "string", # Do not hash on front-end
      "isVendor": "boolean"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "token": "string",
      "user": {
        "id": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "isVendor": "boolean"
      }
    }
    ```

### Verify JWT ✅
  - Used to check if JWT is valid, can also retrieve Currently Authorized User
  - Method: POST
  - URI: /user/verify
  - **No Auth Header**
  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "token": "string"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "token": "string",
      "user": {
        "id": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "isVendor": "boolean"
      }
    }
    ```

### Refresh JWT ✅
  - Used to get a new JWT, IE keep session alive. Each JWT token survives an hour, and you can refresh for 7 days until forced to Login again. There is a 5 minute forgiveness leeway for refreshing. Once a JWT expires, it cannot be refreshed, even if within the 7 day limit.
  - Method: POST
  - URI: /user/refresh
  - **No Auth Header**
  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "token": "string"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "token": "string",
      "user": {
        "id": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "isVendor": "boolean"
      }
    }
    ```
    
### ~Modeler - Who Am I~ ^See Verify Endpoint
  - Method: POST
  - URI: /me
  - Request Body JSON Spec
     ```jsonc
    {
      "token": "string"
    }
    ```
              
  - Response Body JSON Spec
     ```jsonc
    {
        "id": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "isVendor": "boolean"
    }
    ```
    
     
### Modeler - Create Job
  - Method: POST
  - URI: /jobs/create
  - Request Body JSON Spec
    ```jsonc
    {
      "title": "string",
      "filament": "string",
      "fill": "int",
      "printDimensionX": "number",
      "printDimensionY": "number",
      "printDimensionZ": "number",
      "dimensionUnit": "string",
      "primaryImage": "string", # base64 encoded string
      "images: "List<string>",
      "model": "File",
      "details": "string",
      "streetAddress": "string",
      "city": "string",
      "state": "string",
      "zip": "string",
      "token": "string" # token received from logging in
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "printJobId": "string"
    }
    ```
    
### Modeler - Accept offer
  - Method: POST
  - URI: /jobs/accept-offer
  - Request Body JSON Spec
  - Notes: *We should probably delete all the other people that had made offers when we finally accept an offer. That way, a vendor doesn't look at their 'bids' page and have it be filled with jobs that other people got*
    ```jsonc
    {
     "token": "string",
     "vendorOfferID": "string"
    }
    ```
  - Response Body JSON Spec
    - Status Code 200

### Vendor - Register Printer
  - Method: POST
  - URI: /printer/register
  - Request Body JSON Spec
    ```jsonc
    {
      "vendor": "FK -> User",
      "make": "string",
      "model": "string",
      "filaments": "string[]",
      "printDimensionX": "number",
      "printDimensionY": "number",
      "printDimensionZ": "number",
      "dimensionUnit": "string"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "printerID": "string"
    }

### Vendor - Make Bid
  - Method: POST
  - URI: /jobs/bid
  - Request Body JSON Spec
    ```jsonc
    {
      "printJobID" "FK -> Print Job"
      "bid": "number",
      "details": "string"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "vendorOfferID": "string"
    }
    
### Vendor - Mark Job as Completed
  - Method: POST
  - URI: /jobs/completed
  - Request Body JSON Spec
    ```jsonc
    {
      "printJobID" "FK -> Print Job"
    }
    ```
  - Response Body JSON Spec
    - Status Code 200

   ## Pop Up Endpoints
   
   ### Get General Job Details
  - Method: GET
  - URI: /jobs/details/current-job
  - Request Body JSON Spec
    ```jsonc
    {
      "printJobID": "string"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "details": "string", 
      "images": "List<string>",
      "acceptedVendorOfferID" : "string | null",
    }
    ```
    
   ### Modelers - Get All Vendor Offer Details
 - Method: POST
  - URI: /jobs/details/offers
  - Request Body JSON Spec
    ```jsonc
    {
        "printJobID": "string"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {[
    {
      "vendorOfferID" "string",
      "firstName": "string",
      "lastName": "string",
      "bid": "number",
      "details": "string"
    }, 
    ...
    {
      "vendorOfferID" "string",
      "firstName": "string",
      "lastName": "string",
      "bid": "number",
      "details": "string"
    }
    ]
    ```

### Vendor - Get Accepted Job Details
  - Method: GET
  - URI: /jobs/details/current-job
  - Request Body JSON Spec
    ```jsonc
    {
      "printJobID": "string"
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "modelerFirstName": "string", 
      "modelerLastName": "string",
      "modelerEmail": "string",
      "streetAddress": "string",
      "city": "string",
      "state": "string",
      "zip": "number",
      "modelFile": "File"
    }
    ```

   ## Getting Models / Jobs
### The below APIs all have the same request and response format which are as follows:

  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "token": "string" # token received from logging in
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      [
        {
          "image": "string", #this is stored as a base64 encoded string. There may be a list of them, just give us the first one
          "title": "string",
          "budget": "int",
          "filament": "string",
          "printDimensionX": "number",
          "printDimensionY": "number",
          "printDimensionZ": "number",
          "dimensionUnit": "string",
          "completed": "boolean",
          "printJobID" "string",
          "state": "string",
          "city": "string"
        },
        .
        .
        .
        {
          "image": "string", #this is stored as a base64 encoded string. There may be a list of them, just give us the first one
          "title": "string",
          "budget": "int",
          "filament": "string",
          "printDimensionX": "number",
          "printDimensionY": "number",
          "printDimensionZ": "number",
          "dimensionUnit": "string"
          "completed": "boolean",
          "printJobID" "string"
          "state": "string",
          "city": "string"
        }
      ]
    }
    ```
### Modeler - Get Models
  - Method: GET
  - URI: /jobs/models-created
  - Description: *List of all the models the modeler has created*
 
### Modeler - Get Offers
  - Method: GET
  - URI: /jobs/received-offers
  - Description: *List of all the models the modeler has received offers on but hasn't accepted an offer yet.*

### Modeler - Get Jobs in Progress
  - Method: GET
  - URI: /jobs/printing-in-progress
  - Description: *List of all the models the modeler has accepted offeres on but have not yet been completed.*

### Modeler - Get Past Jobs

  - Method: GET
  - URI: /jobs/models-completed
  - Description: *List of all the models the modeler has accepted offeres on AND have been completed.*
 
### Vendor - Get Available Jobs
  - Method: GET
  - URI: /jobs/available
  - Description: *List of all the jobs a vendor can put a bid on.*

### Vendor - Get My Bids
  - Method: GET
  - URI: /jobs/bid
  - Description: *List of all the jobs a vendor has bidded for.*
 
### Vendor - Get Current Jobs
  - Method: GET
  - URI: /jobs/current
  - Description: *List of all the jobs a vendor has won the bid and has not marked as completed.*

### Vendor - Get Past Jobs
  - Method: GET
  - URI: /jobs/past
  - Description: *List of all the jobs a vendor has won the bid and are completed.*

 -- -- -- -- -- 
