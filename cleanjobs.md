[/cleanjobs/ endpoint in QA ](http://peviitorqa.go.ro/api/v0/cleanjobs/)



[/cleanjobs/ endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/General/delete_cleanjobs_)


`curl -X 'DELETE' \
  'http://peviitorqa.go.ro/api/v0/cleanjobs/' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'company=brd'`

***
***
# Technical Documentation: Delete Jobs Endpoint

## Request and Response Structure

- **Method:** `DELETE`
- **Endpoint name:** `/cleanjobs`
- **Request Parameters:**
  - `company` – The company name whose jobs are to be deleted (passed via request body).

- **Response Format:** `application/json; charset=utf-8`

## Expected Data Format

### Request Body
```json
{
    "company": "<string>"
}
```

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
  
  ```json
  {
    "error": "<message>",
    "code": "<number>"
  }
  ```  

## Business Logic Applied
- Verifies the request method is `DELETE`.
- Reads the `company` from the request body.
- Queries the SOLR server to count jobs for the specified company.
- If no jobs are found, returns a `200` with a message indicating zero jobs.
- If jobs are found, sends a delete request to the SOLR server to remove them.
- Returns a success response with the number of deleted jobs.
- Handles errors such as missing parameters and SOLR downtime gracefully.

## Security Measures
- **CORS policy:** Open to all (`Access-Control-Allow-Origin: *`).
- **Rate Limits:** Not specified but should be implemented for production.

## Dependencies
- **SOLR Search Server** – Required for querying and deleting job data.
- **PHP `file_get_contents` function** – Fetches SOLR API responses.

## Known Limitations & Edge Cases
- **SOLR Downtime:** Returns a `503` error if SOLR is unreachable.
- **Empty Dataset:** If no jobs match the provided company, a `200` response is returned with zero jobs deleted.
- **Non-negative counts**: `jobcount` will always be a non-negative integer. 
- **Invalid Request Method:** Returns `405 Method Not Allowed` for methods other than `DELETE`.
- **Security Risks:** Currently, no authentication is required.
- **To do**:  Secure the endpoint with API keys or tokens.
- **To do**:  To prevent abuse of the endpoint.
- **To do**:  Protect SOLR with `security.json` and IP whitelisting.



***
***
# Business Requirement Document: Delete Jobs by Company from SOLR Index

## Objective:
The objective of this project is to develop an API endpoint that deletes all jobs from a SOLR index for a specified company. This endpoint will be used to manage job listings efficiently by removing all jobs associated with a particular company.

## Key Requirements:

1. **Functionality:**
   - The endpoint should accept a company identifier (e.g., company name) as input.
   - It should delete all job listings from the SOLR index that are associated with the specified company.
   - The endpoint should return the number of jobs deleted.

2. **Error Handling:**
   - The endpoint should handle errors gracefully, providing meaningful error messages to users.
   - Specific error handling should include scenarios where the company identifier is missing, invalid, or when technical issues prevent job deletion.

3. **User Experience:**
   - The endpoint should respond quickly to ensure a seamless user experience.
   - The response should include a clear message indicating whether the deletion was successful and the number of jobs deleted.

4. **Data Integrity:**
   - Ensure that only jobs associated with the specified company are deleted.
   - The endpoint should not affect jobs from other companies.

5. **Security:**
   - Implement appropriate security measures to protect user data and prevent unauthorized access to the SOLR index.

6. **Scalability:**
   - The endpoint should be designed to handle a high volume of requests without impacting performance.

## Acceptance Criteria:

- The endpoint successfully deletes all jobs for the specified company from the SOLR index.
- The endpoint returns the correct number of jobs deleted.
- Error messages are clear and informative for users.
- The endpoint responds within an acceptable time frame.

## Assumptions and Dependencies:

- The SOLR index is properly configured and populated with job data.
- Necessary infrastructure and resources are available to support the endpoint.

## Risks and Mitigation Strategies:

- **Risk:** Technical issues with the SOLR index could prevent job deletion.
  - **Mitigation:** Regularly monitor the SOLR index for errors and perform maintenance as needed.

- **Risk:** High traffic could impact performance.
  - **Mitigation:** Implement load balancing and optimize server resources to handle increased traffic.

- **Risk:** Unauthorized access could lead to data breaches.
  - **Mitigation:** Implement robust security measures, including authentication and authorization checks.

***

