[/logo/ endpoint in QA ](http://peviitorqa.go.ro/api/v0/logo/)



[/logo/ endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/Logo/get_logo_)

### Windows
`curl -X GET http://peviitorqa.go.ro/api/v0/logo/ \ -H 'accept: application/json'`

### Linux
`curl -X 'GET'   'http://localhost:8080/api/v0/random/'   -H 'accept: application/json'`


***
***

# Technical Documentation

#### **Request and Response Structure**  

- **Method:** `GET`  
- **Endpoint name:** `/logo`  
- **Request Parameters:** None  
- **Response Format:** `application/json; charset=utf-8`    

#### **Expected Data Format**  

```json
{
  "total": "<number>",
  "companies": [
    {
      "name": "<string>",
      "logo": "<string>"
    }
  ]
}
```

- `total`: Total number of companies with available logos.  
- `companies`: List of companies with their respective logos.  
- `name`: Unique identifier (`id`) of the company.  
- `logo`: URL of the company's logo.  

#### **List of Status Codes and Error Messages**  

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
  ```

#### **Specific Conditions or Filters Applied**  

- Fetches company logo data from the **SOLR search index** (`auth` core).  
- Only companies that have a **logo field** are included in the response.  
- If SOLR is unavailable, returns a `503 Service Unavailable` error.  

#### **Database Schema Used**  

- Queries **SOLR search index** (`auth` core) for company data.  
- Filters only documents where the `logo` field exists (`q=logo:*`).  
- Uses `rows=20000000` to retrieve all available records.  

#### **Business Logic Applied**  

- Queries all companies with logos using `q=logo:*`.  
- If SOLR is unavailable, returns an error message.  
- Extracts the `id` as the company name and the first `logo` URL.  

#### **Security Measures**  

- **CORS policy:** Open to all (`Access-Control-Allow-Origin: *`).  
- **Authentication & Authorization:** Not implemented in current version.  
- **Rate Limits:** Not specified but should be considered for production.  

#### **Dependencies**  

- **SOLR Search Server** – Required to fetch company logo data.  
- **PHP `file_get_contents` function** – Fetches SOLR API response.  

#### **Known Limitations & Edge Cases**  

- **SOLR Downtime**: If SOLR is unavailable, API returns a `503` error.  
- **Empty Dataset**: If no companies with logos exist, `total` will be `0`, and `companies` will be an empty list.  
- **Large Data Retrieval**: Fetching a large number of records (`rows=20000000`) may cause performance issues.  
- **Non-empty Fields**: `name` and `logo` fields must always contain valid values.  
- **To do**: Secure SOLR with `security.json`.  
- **To do**: Protect SOLR by IP whitelist.  


***
***



# Business Requirement Document: Retrieve Company Logos Endpoint

## Objective:
The objective of this project is to develop an API endpoint that retrieves a list of company logos from a SOLR index. This endpoint will be used to provide users with a comprehensive list of company logos.

## Key Requirements:

1. **Functionality:**
   - The endpoint should retrieve a list of company logos from the SOLR index.
   - It should return the company name and logo URL for each entry.
   - The endpoint should return all available logos without pagination.

2. **Error Handling:**
   - The endpoint should handle errors gracefully, providing meaningful error messages to users.
   - Specific error handling should include scenarios where technical issues prevent data retrieval from the SOLR index.

3. **User Experience:**
   - The endpoint should respond quickly to ensure a seamless user experience.
   - The response should include clear and relevant company logo information.

4. **Data Integrity:**
   - Ensure that the retrieved logo data is accurate and up-to-date.
   - The endpoint should only return logos that are present in the SOLR index.

5. **Security:**
   - Implement appropriate security measures to protect user data and prevent unauthorized access to the SOLR index.

6. **Scalability:**
   - The endpoint should be designed to handle a high volume of requests without impacting performance.

## Acceptance Criteria:

- The endpoint successfully retrieves a list of company logos from the SOLR index.
- The endpoint returns the correct company name and logo URL for each entry.
- Error messages are clear and informative for users.
- The endpoint responds within an acceptable time frame.

## Assumptions and Dependencies:

- The SOLR index is properly configured and populated with company logo data.
- Necessary infrastructure and resources are available to support the endpoint.

## Risks and Mitigation Strategies:

- **Risk:** Technical issues with the SOLR index could prevent logo retrieval.
  - **Mitigation:** Regularly monitor the SOLR index for errors and perform maintenance as needed.

- **Risk:** High traffic could impact performance.
  - **Mitigation:** Implement load balancing and optimize server resources to handle increased traffic.

- **Risk:** Inaccurate logo data could lead to poor user experience.
  - **Mitigation:** Regularly validate logo data integrity in the SOLR index.

***

***
