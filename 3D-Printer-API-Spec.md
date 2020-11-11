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
  "requestedFilament": "string",
  "requestedFill": "number" # percentage,
  "model": "File",
  "primaryImage": "string", # base64
  "images": "List<string>", # base64
  "details": "string",
  "budget": "number",
  "acceptedOffer": "FK -> VendorOffer",
  "modeler": "FK -> User",
}
```

-  Vendor Offer
```jsonc
{
  "vendor": "FK -> User",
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

- Login ✅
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
 
- Register ✅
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

- Verify JWT ✅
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

- Refresh JWT ✅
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
    
- Modeler - Get Models

- Modeler - Get Offers

- Modeler - Get Jobs in Progress

- Modeler - Get Past Jobs
  - Method: GET
  - URI: /job/past
  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "token": "string" # token received from logging in
    }
    ```
  - Response Body JSON Spec
    ```jsonc
    {
      "image": "string", #this is stored as a base64 encoded string. There may be a list of them, just give us the first one
      "title": "string",
      "value": "int",
      "filament": "string",
      "dim": "string",
    }
    ```

- Modeler - Create Job
  - Method: POST
  - URI: /job/create
  - Request Body JSON Spec (not valid on GET)
    ```jsonc
    {
      "title": "string",
      "filament": "string",
      "fill": "int",
      "printDimensionX": "number",
      "printDimensionY": "number",
      "printDimensionZ": "number",
      "dimensionUnit": "string"
      "primaryImage": "string" # base64 encoded string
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
      "id": "string"
    }
    ```

- Modeler - Accept Bid


-- -- -- -- --


- Vendor - Get Available Jobs

- Vendor - Get My Bids

- Vendor - Get Current Jobs

- Vendor - Get Past Jobs

- Vendor - Make Bid