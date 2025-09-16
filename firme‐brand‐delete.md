[/firme/brand/delete endpoint in QA](http://peviitorqa.go.ro/api/v6/firme/brand/delete/)

[/firme/brand/delete endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/Firme/delete_firme_brand_delete_)

**Linux**

```bash
curl -X 'DELETE' \
  'http://peviitorqa.go.ro/api/v6/firme/brand/delete/' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -d '{
  "id": "company-123",
  "brands": ["BrandA", "BrandB"]
}'
```

**Windows**

```powershell
curl -X DELETE "http://peviitorqa.go.ro/api/v6/firme/brand/delete/" ^
  -H "accept: application/json" ^
  -H "Content-Type: application/json" ^
  -d "{ \"id\": \"company-123\", \"brands\": [\"BrandA\", \"BrandB\"] }"
```

# Technical Documentation: Firme/Brand/Delete Endpoint

## Request and Response Structure

* **Method:** `DELETE`

* **Endpoint name:** `/firme/brand/delete`

* **Request Body Parameters:**

  * `id` – Unique identifier of the company (required).
  * `brands` – Brand or list of brands to remove from the company (required).

* **Response Format:** `application/json; charset=utf-8`

## Expected Data Format

### Request Body (JSON)

```json
{
  "id": "company-123",
  "brands": ["BrandA", "BrandB"]
}
```

---

## List of Status Codes and Error Messages

* **`200 OK`** – Brands successfully deleted from the company record in SOLR.
* **`400 Bad Request`** – Missing `id` or `brands` in the request body.
* **`405 Method Not Allowed`** – Only `DELETE` method is allowed.
* **`500 Internal Server Error`** – `PROD_SERVER` not set or Solr request failed.
* **`503 Service Unavailable`** – SOLR server is down or unreachable.

### Example Responses

* **Success Response (`200 OK`):**

```json
{
    "responseHeader": {
        "status": 0,
        "QTime": 1
    }
}
```

* **Error Response (`400 Bad Request`):**

```json
{
    "error": "Missing id or brands"
}
```

* **Error Response (`500 Internal Server Error`):**

```json
{
    "error": "PROD_SERVER is not set in api.env"
}
```

## Business Logic Applied

* Validates request method: only `DELETE` is allowed.
* Checks for mandatory parameters `id` and `brands`.
* Builds JSON payload to update the company document in the `firme` core of SOLR.
* Sends update with `commitWithin=1000` and `overwrite=true` options.
* Removes the specified brands from the company’s list.

## Security Measures

* **CORS Policy:** Open to all (`Access-Control-Allow-Origin: *`).
* **Authentication:** Uses Basic Authentication with credentials loaded from `api.env`.

## Dependencies

* **SOLR Search Server** – Required to delete brand data.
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