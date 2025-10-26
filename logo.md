[/firme/logo/ endpoint in QA](http://zimbor.go.ro:8091/api/v6/firme/logo/)

[/firme/logo/ endpoint in SWAGGER-UI](http://zimbor.go.ro:8091/swagger-ui/#/Firme/get_firme_logo_)

### Windows

`curl -X GET "http://zimbor.go.ro:8091/api/v6/firme/logo/?logo=https://example.com/logo.png" -H "accept: application/json"`

### Linux

`curl -X 'GET' \
  'http://zimbor.go.ro:8091/api/v6/firme/logo/?logo=https://example.com/logo.png' \
  -H 'accept: application/json'`

---

---

# Technical Documentation

#### **Request and Response Structure**

* **Method:** `GET`
* **Endpoint name:** `/firme/logo/`
* **Request Parameters:**

  * `logo` (string) – URL or identifier for the logo (required).
* **Response Format:** `application/json; charset=utf-8`

#### **Expected Data Format**

**Request Example:**

```
GET /firme/logo/?logo=https://example.com/logo.png
```

**Response Example:**

```json
{
  "cui": "12345678",
  "denumire": "Company A"
}
```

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

* Queries the **`firme`** Solr core for documents matching the provided logo.
* Returns only the first document found.
* Filters the result to include only `denumire` (company name) and `id` (CUI).

#### **Database Schema Used**

* **Solr core:** `firme`
* **Queried fields:** `logo`, `denumire`, `id`
* **Query example:** `q=logo:"<logo>"`

#### **Business Logic Applied**

* Validates the presence of the `logo` parameter.
* Uses Basic Authentication with Solr credentials from `bootstrap.php`.
* Constructs a query to match documents by their `logo` field.
* Returns a JSON object containing the company’s `id` and `denumire`.

#### **Security Measures**

* **CORS Policy:** Open to all (`Access-Control-Allow-Origin: *`).
* **Authentication:** Basic Authentication required for Solr access.
* **Authorization:** Limited to users with valid credentials.

#### **Dependencies**

* **SOLR Search Server** – Provides indexed company data.
* **PHP Environment:** Requires `bootstrap.php` and environment variables.
* **Environment Variables:**

  * `LOCAL_SERVER`
  * `SOLR_USER`
  * `SOLR_PASS`

#### **Known Limitations & Edge Cases**

* **Single Result Only:** Only the first document is returned.
* **SOLR Downtime:** Returns `503` when the server is unreachable.
* **Invalid Parameters:** Returns `400` when `logo` is missing.
* **Credential Errors:** Returns `500` when Solr credentials are not found.

#### **To Do**

* Add pagination for multiple results.
* Improve security using token-based authentication.
* Implement logging for API errors and performance tracking.

---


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
