[/firme/brand/add endpoint in QA ](http://peviitorqa.go.ro/api/v0/firme/brand/add/)

[/firme/brand/add endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/Firme/post_firme_brand_add_)

**Linux**

```bash
curl -X 'POST' \
  'http://peviitorqa.go.ro/api/v0/firme/brand/add/' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'id=company-123&brands=BrandA'
```

**Windows**

```powershell
curl -X POST "http://peviitorqa.go.ro/api/v0/firme/brand/add/" \
  -H "accept: application/json" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "id=company-123&brands=BrandA"
```

# Technical Documentation: Firme/Brand/Add Endpoint

## Request and Response Structure

* **Method:** `POST`

* **Endpoint name:** `/firme/brand/add`

* **Request Body Parameters:**

  * `id` – Unique identifier of the company (required).
  * `brands` – Brand or list of brands to associate with the company (required).

* **Response Format:** `application/json; charset=utf-8`

## Expected Data Format

### Request Body (form-data or x-www-form-urlencoded)

```json
{
  "id": "company-123",
  "brands": ["BrandA", "BrandB"]
}
```

## List of Status Codes and Error Messages
- **`200 OK`** – Request successful, returns list of companies and job counts if applicable.  
- **`400 Bad Request`** – Invalid request parameters or missing required fields.   
- **`401 Unauthorized`** – Authentication is required or invalid credentials.  
- **`403 Forbidden`** – Access denied due to insufficient permissions.  
- **`404 Not Found`** – The requested endpoint or resource does not exist.  
- **`409 Conflict`** - The logo is already registered with another company into the data base.
- **`405 Method Not Allowed`** – Only `POST` requests are supported.  
- **`500 Internal Server Error`** – An unexpected error occurred on the server.  
- **`502 Bad Gateway`** – The primary and fallback servers are both unreachable.  
- **`503 Service Unavailable`** – The SOLR server is down or unreachable.  
- **`507 Insufficient Storage`** – SOLR or API server runs out of space/memory.  
  
  ```json
  {
    "error": "<message>",
    "code": "<number>"
  }

## Business Logic Applied

* Validates request method: only `POST` is allowed.
* Checks for mandatory parameters `id` and `brands`.
* Builds JSON payload to update the company document in the `firme` core of SOLR.
* Sends update with `commitWithin=1000` and `overwrite=true` options.

## Security Measures

* **CORS Policy:** Open to all (`Access-Control-Allow-Origin: *`).
* **Authentication:** Uses Basic Authentication with credentials loaded from `api.env`.

## Dependencies

* **SOLR Search Server** – Required to update brand data.
* **PHP `stream_context_create`** – Used to communicate with SOLR API.
* **Environment Variables (`api.env`)** – Required for `PROD_SERVER`, `SOLR_USER`, and `SOLR_PASS`.

## Known Limitations & Edge Cases

* **SOLR Downtime:** Returns `503` if SOLR is unavailable.
* **Missing Fields:** Returns `400` if `id` or `brands` is missing.
* **Environment Misconfiguration:** Returns `500` if `PROD_SERVER` is not configured.

## To-Do Items

* **Error Logging:** Implement detailed error logs for debugging.
* **Enhanced Security:** Replace Basic Auth with token-based authentication.
* **Validation:** Add schema validation for brand data before sending to SOLR.
