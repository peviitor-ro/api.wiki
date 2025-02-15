# Technical Documentation: Add Logo Endpoint

## Request and Response Structure

- **Method:** `POST`
- **Endpoint name:** `/logo/add`
- **Request Parameters:**
  - `id` – Unique identifier for the company (passed via query string).
  - `logo` – URL of the company’s logo (passed via query string).

- **Response Format:** `application/json; charset=utf-8`

## Expected Data Format
```json
{
  "success": "Data successfully inserted into Solr"
}
```

## List of Status Codes and Error Messages
## List of Status Codes and Error Messages
- **`200 OK`** – Request successful, returns list of companies and job counts if applicable.  
- **`400 Bad Request`** – Invalid request parameters or missing required fields.   
- **`401 Unauthorized`** – Authentication is required or invalid credentials.  
- **`403 Forbidden`** – Access denied due to insufficient permissions.  
- **`404 Not Found`** – The requested endpoint or resource does not exist.  
- **`405 Method Not Allowed`** – Only `GET` requests are supported.  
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
- Verifies the request method is `POST`.
- Reads `id` and `logo` from query parameters.
- Validates that both `id` and `logo` are provided.
- Sends a request to the SOLR server to insert or update the logo for the specified `id`.
- Responds with a success message or appropriate error code.

## Security Measures
- **CORS policy:** Open to all (`Access-Control-Allow-Origin: *`).
- **Rate Limits:** Not specified but should be implemented for production.

## Dependencies
- **SOLR Search Server** – Required for updating logo data.
- **PHP `file_get_contents` function** – Interacts with SOLR API.

## Known Limitations & Edge Cases
- **SOLR Downtime:** Returns `503` if SOLR is unreachable.
- **Missing Parameters:** Returns `400` if `id` or `logo` is not provided.
- **Security Risks:** No authentication currently implemented.

## To-Do Items
- **Implement Authentication:** Secure the endpoint using API keys.
- **Add Rate Limiting:** Protect against abuse.
- **Secure SOLR:** Add `security.json` and IP whitelisting.

