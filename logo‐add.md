[/logo/add/ endpoint in QA ](http://peviitorqa.go.ro/api/v0/logo/add/)



[/logo/add/ endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/Logo/post_logo_add_)

Linux

`curl -X 'POST' \
  'http://peviitorqa.go.ro/api/v0/logo/add/?id=id&logo=logo' \
  -H 'accept: application/json' \
  -d ''`

Windows

`curl -X POST "http://peviitorqa.go.ro/api/v0/logo/add/?id=id&logo="www.logo.com" -H "accept: application/json"`

***
***

# Technical Documentation: Add Logo Endpoint

## Request and Response Structure

- **Method:** `POST`
- **Endpoint name:** `/logo/add`
- **Request Parameters:**
  - `id` – Unique identifier for the company (passed via query string).
  - `logo` – URL of the company’s logo (passed via query string).

- **Response Format:** `application/json; charset=utf-8`

## Expected Data Format
### Request Body/ Parameters
```json
{
    "id": "<string>",
    "logo": "<string>"
}
```

## List of Status Codes and Error Messages
- **`200 OK`** – Request successful, returns list of companies and job counts if applicable.  
- **`400 Bad Request`** – Invalid request parameters or missing required fields.   
- **`401 Unauthorized`** – Authentication is required or invalid credentials.  
- **`403 Forbidden`** – Access denied due to insufficient permissions.  
- **`404 Not Found`** – The requested endpoint or resource does not exist.  
- **`409 Conflict`** - The logo is already registered with another company into the data base.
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
- **SOLR Downtime:** Returns `503 Service Unavailable` if SOLR is unreachable.
- **Missing Parameters:** Returns `400 Bad Request` if `id` or `logo` is not provided.
- **Avoiding Duplicated:** Returns `409 Conflict` if `logo` already exists.
- **Non-empty string**: All fields must be non-empty. 
- **Security Risks:** No authentication currently implemented.
- **To do:** Secure the endpoint using API keys.
- **To do:** Protect against abuse.
- **To do:** Add `security.json` and IP whitelisting.


# Business Requirement Document: Add/Update Company Logo Endpoint

## Objective:
The objective of this project is to develop an API endpoint that adds or updates a company logo in a SOLR index. This endpoint will be used to manage company logo data efficiently.

## Key Requirements:

1. **Functionality:**
   - The endpoint should accept a company identifier and logo URL as input.
   - It should add or update the company logo in the SOLR index.
   - The endpoint should overwrite existing data if the company identifier already exists.
   - The endpoint does not allow inserting the same logo for 2 companies.

2. **Error Handling:**
   - The endpoint should handle errors gracefully, providing meaningful error messages to users.
   - Specific error handling should include scenarios where required parameters are missing or the update operation fails.

3. **User Experience:**
   - The endpoint should respond quickly to ensure a seamless user experience.
   - The response should include a clear success message or error details.

4. **Data Integrity:**
   - Ensure that the updated logo data is accurate and consistent.
   - The endpoint should only update data for the specified company.

5. **Security:**
   - Implement appropriate security measures to protect user data and prevent unauthorized access to the SOLR index.

6. **Scalability:**
   - The endpoint should be designed to handle a high volume of requests without impacting performance.

## Acceptance Criteria:

- The endpoint successfully adds or updates a company logo in the SOLR index.
- The endpoint returns a clear success message or error details.
- Error messages are clear and informative for users.
- The endpoint responds within an acceptable time frame.

## Assumptions and Dependencies:

- The SOLR index is properly configured and populated with company data.
- Necessary infrastructure and resources are available to support the endpoint.

## Risks and Mitigation Strategies:

- **Risk:** Technical issues with the SOLR index could prevent logo updates.
  - **Mitigation:** Regularly monitor the SOLR index for errors and perform maintenance as needed.

- **Risk:** High traffic could impact performance.
  - **Mitigation:** Implement load balancing and optimize server resources to handle increased traffic.

- **Risk:** Unauthorized access could lead to data breaches.
  - **Mitigation:** Implement robust security measures, including authentication and authorization checks.
