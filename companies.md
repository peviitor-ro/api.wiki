[/companies/ endpoint in QA ](http://peviitorqa.go.ro/api/v0/companies/)



[/companies/ endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/General/get_companies_)


`curl -X 'GET' \
  'http://peviitorqa.go.ro/api/v0/companies/?count=true' \
  -H 'accept: application/json'`

***
***



# Technical Documentation

#### **Request and Response Structure**  
- **Method:** `GET`  
- **Endpoint name:** `/companies`  
- **Request Parameters:**  
  - `count` – Must be either `true` or `false`
- **Response Format:** application/json; charset=utf-8   

#### **Expected Data Format**  
```json
{
  "total": "<number>",
  "companies": [
    {
      "name": "<company_name>",
      "jobs": "<number>" (optional)
    }
  ]
}
```
- `total`: Number of unique companies with job listings.  
- `companies`: List of companies with at least one job posting.  
- `jobs`: (Optional) Number of jobs available per company. Returned only if `count=true` is provided in the request.  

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
- Fetches job data from the **SOLR search index** (`jobs` core).  
- Uses **facet fields** to count unique companies that have job postings.  
- Only companies with **at least one job posting** are included in the count.  
- Supports an optional parameter (`count=true` or `count=false`) to return the job count for each company. Any other value will result in a `400 Bad Request error`.

#### **Database Schema Used**  
- The API retrieves job and company data from a **SOLR search index** (`jobs` core).  
- Uses **facet counting** on `company_str` to determine how many unique companies have job listings.  

#### **Business Logic Applied**  
- Queries all job listings using `q=*:*`.  
- Uses **faceting** (`facet.field=company_str`) to count the number of unique companies.  
- Only companies with at least **one job posting** are included in the count.  
- If `count=true` is provided, the number of jobs per company is also returned.
- If `count` has an invalid value, a `400 Bad Request error` is returned.

#### **Security Measures**  
- **CORS policy:** Open to all (`Access-Control-Allow-Origin: *`).  
- **Authentication & Authorization:** Not implemented in the current version.  
- **Rate Limits:** Not specified but should be considered for production.  

#### **Dependencies**  
- **SOLR Search Server** – Required to fetch job and company data.  
- **PHP `file_get_contents` function** – Fetches SOLR API response.  

#### **Known Limitations & Edge Cases**  
- **SOLR Downtime**: If SOLR is unavailable, API returns a `503` error.  
- **Non-negative counts**: `total` will always be a non-negative integer. 
- **Empty Dataset**: If no jobs exist, `total` will be `0`, and `companies` will be an empty list.  
- **Non-empty string**: `name` of a company is a non-empty string. 
- **Performance Issues**: Large datasets may cause response delays due to SOLR faceting.  
- **SOLR Facet Limit**: Only **1,000,000** companies can be returned due to `facet.limit`.  
- **To do**: Secure SOLR with `security.json`.  
- **To do**: Protect SOLR by IP whitelist.  


***
***


# Business Requirement Document: Retrieve Companies from SOLR Index

## Objective:
The objective of this project is to develop an API endpoint that retrieves a list of companies from a SOLR index. This endpoint will be used to provide users with a comprehensive list of companies that have job listings available.

## Key Requirements:

1. **Functionality:**
   - The endpoint should retrieve a list of unique company names from the SOLR index.
   - Optionally, it should include the number of jobs associated with each company if requested.
   - The endpoint should return the total count of companies.

2. **Error Handling:**
   - The endpoint should handle errors gracefully, providing meaningful error messages to users.
   - Specific error handling should include scenarios where technical issues prevent data retrieval from the SOLR index.

3. **User Experience:**
   - The endpoint should respond quickly to ensure a seamless user experience.
   - The response should include a clear and organized list of companies.

4. **Data Integrity:**
   - Ensure that the retrieved company data is accurate and up-to-date.
   - The endpoint should not return duplicate company names.

5. **Security:**
   - Implement appropriate security measures to protect user data and prevent unauthorized access to the SOLR index.

6. **Scalability:**
   - The endpoint should be designed to handle a high volume of requests without impacting performance.

## Acceptance Criteria:

- The endpoint successfully retrieves a list of companies from the SOLR index.
- The endpoint returns the correct total count of companies.
- If requested, the endpoint includes the correct job count for each company.
- Error messages are clear and informative for users.
- The endpoint responds within an acceptable time frame.

## Assumptions and Dependencies:

- The SOLR index is properly configured and populated with job data.
- Necessary infrastructure and resources are available to support the endpoint.

## Risks and Mitigation Strategies:

- **Risk:** Technical issues with the SOLR index could prevent data retrieval.
  - **Mitigation:** Regularly monitor the SOLR index for errors and perform maintenance as needed.

- **Risk:** High traffic could impact performance.
  - **Mitigation:** Implement load balancing and optimize server resources to handle increased traffic.

- **Risk:** Data inconsistencies could lead to incorrect company listings.
  - **Mitigation:** Regularly validate data integrity in the SOLR index.

***