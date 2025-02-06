# /total/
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
- **`503 Service Unavailable`** – The SOLR server is down or unreachable. 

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
