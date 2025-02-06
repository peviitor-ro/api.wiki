# /total/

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
- **Performance Issues**: Large datasets may cause response delays due to SOLR faceting.  

Let me know if you need further details!