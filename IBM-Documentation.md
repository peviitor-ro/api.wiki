#### **Request and Response Structure**  
- **Method:** `GET`  
- **Endpoint:** `/total`  
- **Request Parameters:** None  
- **Response Format:** JSON  

#### **Expected Data Format**  
```json
{
  "total": {
    "jobs": "10000",
    "companies": "500"
  }
}
```
- `"jobs"`: Total number of jobs available.  
- `"companies"`: Number of companies that have at least one job listing.  

#### **List of Status Codes and Error Messages**  
- **`200 OK`** – Request successful, returns total job and company count.  
- **`503 Service Unavailable`** – The SOLR server is down or unreachable. 
- **`503 Service Unavailable`** – The SOLR server is down or unreachable. 
- **`503 Service Unavailable`** – The SOLR server is down or unreachable. 
400 Bad Request 
  ```json
  {
    "error": "message,
    "code": number
  }
  ```  

#### **Specific Conditions or Filters Applied**  
- Fetches job data from the **SOLR search index** (`jobs` core).  
- Uses **facet fields** to count unique companies that have job postings.  
- Jobs are counted based on the `numFound` field in SOLR’s response.  
- Companies with **at least one job posting** are included in the count.  
