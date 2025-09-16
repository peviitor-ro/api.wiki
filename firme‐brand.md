[/firme/brand/ endpoint in QA](http://peviitorqa.go.ro/api/v6/firme/brand/?brand=BrandA)

[/firme/brand/ endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/Firme/get_firme_brand_)

**Linux**

```bash
curl -X 'GET' \
  'http://peviitorqa.go.ro/api/v6/firme/brand/?brand=BrandA' \
  -H 'accept: application/json'
```

**Windows**

```powershell
curl -X GET "http://peviitorqa.go.ro/api/v6/firme/brand/?brand=BrandA" ^
  -H "accept: application/json"
```


# Technical Documentation: Firme/Brand Endpoint

## Request and Response Structure

* **Method:** `GET`

* **Endpoint name:** `/firme/brand/`

* **Query Parameters:**

  * `brand` – Brand name to search for in company records (required).

* **Response Format:** `application/json; charset=utf-8`

## Expected Data Format

```json
[
    {
        "cui": [
            12345678
        ],
        "denumire": [
            "S.C example S.R.L."
        ]
    }
]
```

---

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

---

## Business Logic Applied

* Validates request method: only `GET` is allowed.
* Checks for mandatory parameter `brand`.
* Constructs Solr query to search companies by brand name.
* Returns only `denumire` and `cui` fields from matching documents.

## Security Measures

* **CORS Policy:** Open to all (`Access-Control-Allow-Origin: *`).
* **Authentication:** Uses Basic Authentication with credentials loaded from `api.env`.

## Dependencies

* **SOLR Search Server** – Required to query brand data.
* **PHP `stream_context_create`** – Used to send HTTP requests to SOLR API.
* **Environment Variables (`api.env`)** – Required for `PROD_SERVER`, `SOLR_USER`, and `SOLR_PASS`.

## Known Limitations & Edge Cases

* **SOLR Downtime:** Returns `503` if SOLR is unavailable.
* **Missing Fields:** Returns `400` if `brand` parameter is missing.
* **Environment Misconfiguration:** Returns `500` if `PROD_SERVER` is not configured.

## To-Do Items

* **Error Logging:** Implement detailed error logs for debugging.
* **Enhanced Security:** Replace Basic Auth with token-based authentication.
* **Extended Queries:** Support case-insensitive and partial brand matches.