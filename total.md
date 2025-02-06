[/total/ endpoint in QA ](http://peviitorqa.go.ro/api/v0/total/)



[/total/ endpoint in SWAGGER-UI](http://peviitorqa.go.ro/swagger-ui/#/General/get_total_)

***


#### **Request and Response Structure**  
- **Method:** `GET`  
- **Endpoint name:** `/total`  
- **Request Parameters:** None  
- **Response Format:** JSON  

#### **Expected Data Format**  
```json
{
  "total": {
    "jobs": "<number>",
    "companies": "<number>"
  }
}
```
- `"jobs"`: Total number of jobs available.  
- `"companies"`: Number of companies that have at least one job listing.  

#### **List of Status Codes and Error Messages**  
- **`200 OK`** – Request successful, returns total job and company count.
- **`400 Bad Request`** – Invalid request parameters or missing required fields. 
- **`401 Unauthorized`** – Authentication is required or invalid credentials.  
- **`403 Forbidden`** – Access denied due to insufficient permissions.
- **`404 Not Found`** – The requested endpoint or resource does not exist.
- **`500 Internal Server Error`** – An unexpected error occurred on the server.
- **`502 Bad Gateway`** – The primary and fallback servers are both unreachable.
- **`503 Service Unavailable`** – The SOLR server is down or unreachable. 
- **`507 Insufficient Storage`** – SOLR or API server runs out of space/memory

  ```json
  {
    "error": "<message>",
    "code": "<number>"
  }
  ```  

#### **Specific Conditions or Filters Applied**  
- Fetches job data from the **SOLR search index** (`jobs` core).  
- Uses **facet fields** to count unique companies that have job postings.  
- Jobs are counted based on the `numFound` field in SOLR’s response.  
- Companies with **at least one job posting** are included in the count.  


#### **Database Schema Used**  
- The API retrieves job and company data from a **SOLR search index** (`jobs` core).  
- Uses **facet counting** on `company_str` to determine how many unique companies have job listings.  

#### **Business Logic Applied**  
- Queries all job listings using `q=*:*`.  
- Uses **faceting** (`facet.field=company_str`) to count the number of unique companies.  
- Only companies with at least **one job posting** are included in the count.  

#### **Security Measures**  
- **CORS policy:** Open to all (`Access-Control-Allow-Origin: *`).  
- **Authentication & Authorization:** Not implemented in current version.  
- **Rate Limits:** Not specified but should be considered for production.  

#### **Dependencies**  
- **SOLR Search Server** – Required to fetch job and company data.  
- **PHP `file_get_contents` function** – Fetches SOLR API response.  

#### **Known Limitations & Edge Cases**  
- **SOLR Downtime**: If SOLR is unavailable, API returns a `503` error.  
- **Empty Dataset**: If no jobs exist, `jobs` will be `"0"`, and `companies` will be `"0"`. 
- **Non-negative counts**: `jobs` and `companies` will always have positive values. 
- **Performance Issues**: Large datasets may cause response delays due to SOLR faceting.  
- **TBD**: Max number of documents in PROD giving the infrastructure Raspberry Pi 5.
- **To do**: secure SOLR with security.json
- **To do**: protect SOLR by IP whitelist