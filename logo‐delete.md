[/logo/delete/ endpoint in QA ](http://peviitorqa.go.ro/api/v0/logo/delete/)


[/logo/delete/ endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/Logo/delete_logo_delete_)

`curl -X 'DELETE' \
  'http://localhost:8080/api/v0/logo/delete/?id=id' \
  -H 'accept: application/json'`

# Technical Documentation

## Request and Response Structure

- **Method:** `DELETE`
- **Endpoint name:** `/logo/delete`
- **Request Parameters:**
  - `id` – The unique identifier of the company to be deleted.
- **Response Format:** `application/json; charset=utf-8`

---

## Expected Data Format

### Request Format

**Query String Parameter:**
```
{
    "id":"<id>"
}

## Example Response

### Success
```json
{
  "message": "Document with ID <id> has been successfully deleted.",
  "response": {
    "responseHeader": {
      "status": 0,
      "QTime": 5
    }
  }
}
```

### Error
```json
{
    "error": "<message>",
    "code": "<number>"
}
```

---

## List of Status Codes and Error Messages

- **`200 OK`** – Request successful, returns list of companies and job counts if applicable.  
- **`400 Bad Request`** – Invalid request parameters or missing required fields.   
- **`401 Unauthorized`** – Authentication is required or invalid credentials.  
- **`403 Forbidden`** – Access denied due to insufficient permissions.  
- **`404 Not Found`** – The requested endpoint or resource does not exist.  
- **`405 Method Not Allowed`** – Only `DELETE` requests are supported.  
- **`500 Internal Server Error`** – An unexpected error occurred on the server.  
- **`502 Bad Gateway`** – The primary and fallback servers are both unreachable.  
- **`503 Service Unavailable`** – The SOLR server is down or unreachable.  
- **`507 Insufficient Storage`** – SOLR or API server runs out of space/memory.   

---

## Business Logic Applied

- Loads environment variables (SOLR credentials and server URL) from a `.env` file.
- Verifies that `id` query parameter is present.
- Deletes the document from the SOLR `logo` core using its ID.
- Commits the deletion immediately using `commit=true`.
- Uses HTTP Basic Authentication with credentials loaded from `.env`.

---

## Security Measures

- **CORS policy:** Open to all (`Access-Control-Allow-Origin: *`).
- **Authentication:** Uses Basic Auth via `SOLR_USER` and `SOLR_PASS` from environment.
- **Authorization:** Assumes correct credentials grant deletion rights.
- **Rate Limits:** Not implemented but recommended for production environments.

---

## Dependencies

- **SOLR Search Server** – Required for storing and deleting logo documents.
- **cURL (PHP)** – Used to make HTTP requests to SOLR server.
- **`.env` File** – Stores environment-specific variables securely:
  - `LOCAL_SERVER`
  - `SOLR_USER`
  - `SOLR_PASS`

---

## Known Limitations & Edge Cases

- **Missing ID Parameter**: Returns `400 Bad Request` if `id` is not provided.
- **SOLR Downtime**: Returns `503` if SOLR is unreachable or times out.
- **Authentication Failure**: Returns error if SOLR user/pass is incorrect.
- **Improper .env Setup**: If `.env` is missing or invalid, server exits with error.
- **Response Parsing**: SOLR responses are passed as-is without deep parsing.
- **To do**:
  - Handle SOLR 404 errors explicitly.
  - Implement logging and audit trails.
  - Restrict access via IP or secure tokens.


***

***


# Business Requirement Document: Delete Company Logo Endpoint

## Objective:
The objective of this project is to develop an API endpoint that deletes a company logo from a SOLR index. This endpoint will be used to manage company logo data efficiently by removing existing logos.

## Key Requirements:

1. **Functionality:**
   - The endpoint should accept a company identifier as input.
   - It should delete the logo associated with the specified company from the SOLR index.
   - The endpoint should use Solr's atomic update feature to remove the logo field.

2. **Error Handling:**
   - The endpoint should handle errors gracefully, providing meaningful error messages to users.
   - Specific error handling should include scenarios where the company identifier is missing or the deletion operation fails.

3. **User Experience:**
   - The endpoint should respond quickly to ensure a seamless user experience.
   - The response should include a clear success message or error details.

4. **Data Integrity:**
   - Ensure that the logo data is removed correctly from the SOLR index.
   - The endpoint should only affect the specified company's data.

5. **Security:**
   - Implement appropriate security measures to protect user data and prevent unauthorized access to the SOLR index.

6. **Scalability:**
   - The endpoint should be designed to handle a high volume of requests without impacting performance.

## Acceptance Criteria:

- The endpoint successfully deletes the company logo from the SOLR index.
- The endpoint returns a clear success message or error details.
- Error messages are clear and informative for users.
- The endpoint responds within an acceptable time frame.

## Assumptions and Dependencies:

- The SOLR index is properly configured and populated with company data.
- Necessary infrastructure and resources are available to support the endpoint.

## Risks and Mitigation Strategies:

- **Risk:** Technical issues with the SOLR index could prevent logo deletion.
  - **Mitigation:** Regularly monitor the SOLR index for errors and perform maintenance as needed.

- **Risk:** High traffic could impact performance.
  - **Mitigation:** Implement load balancing and optimize server resources to handle increased traffic.

- **Risk:** Unauthorized access could lead to data breaches.
  - **Mitigation:** Implement robust security measures, including authentication and authorization checks.

***
