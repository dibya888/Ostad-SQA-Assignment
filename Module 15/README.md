# Module 15 Assignment: Manual API Testing

| | |
|---|---|
| **Name** | Dibya Jyoti Dhar |
| **Assignment** | Understanding API Request/Response Structure |
| **Base URL** | https://dummyjson.com |
| **API Documentation** | https://dummyjson.com/docs |

## Table of Contents

- [Objective](#objective)
- [Tools Used](#tools-used)
- [HTTP Methods](#http-methods)
- [Manual API Testing](#manual-api-testing)
- [Screenshot Evidence](#screenshot-evidence)
- [Anomaly Observation](#anomaly-observation)
- [Conclusion](#conclusion)

## Objective

The objective of this assignment was to understand API request and response structures using Claude AI and Postman.

## Tools Used

- **Postman Desktop:** to send and test API requests.
- **Claude AI:** to understand HTTP methods, analyse JSON responses and identify anomalies.
- **DummyJSON API:** practice API for testing.

## HTTP Methods

| Method | Description |
|---|---|
| `GET` | Retrieves existing data from the server. |
| `POST` | Creates a new resource. |
| `PUT` | Updates an existing resource. |
| `DELETE` | Deletes a resource. |

## Manual API Testing

| Test | Request | Status |
|---|---|---|
| 1. Get Product | `GET /products/1` | ✅ Passed |
| 2. Add Product | `POST /products/add` | ✅ Passed |
| 3. Update Product | `PUT /products/1` | ✅ Passed |
| 4. Delete Product | `DELETE /products/1` | ✅ Passed |

### Test 1: GET Product

**Endpoint:** `GET /products/1`

**Expected Result:** HTTP 200 OK with product details, including title and price.

**Actual Result:** Received HTTP 200 OK with valid JSON containing product information.

### Test 2: POST Add Product

**Endpoint:** `POST /products/add`

**Request Body:**

```json
{
  "title": "QA Testing Laptop",
  "price": 750
}
```

**Expected Result:** HTTP 201 Created with the submitted title, price and a generated product ID.

**Actual Result:** The response matched the expected data.

```json
{
  "id": 195,
  "title": "QA Testing Laptop",
  "price": 750
}
```

### Test 3: PUT Update Product

**Endpoint:** `PUT /products/1`

**Request Body:**

```json
{
  "title": "Updated QA Testing Product"
}
```

**Expected Result:** HTTP 200 OK with the updated product title.

**Actual Result:** The response contained the updated title, “Updated QA Testing Product”, while retaining other product information.

### Test 4: DELETE Product

**Endpoint:** `DELETE /products/1`

**Expected Result:** HTTP 200 OK with the product information and deletion confirmation.

**Actual Result:** The response contained:

- `id`: 1
- `isDeleted`: true
- `deletedOn`: a deletion timestamp

## Screenshot Evidence

> 📷 **Screenshot placeholder:** successful POST request in Postman.

<!-- Add your image, then uncomment the line below and delete the placeholder above.
![Successful POST request to add a new product using Postman](images/post-request.png)
-->

**Figure 1:** Successful POST request to add a new product using Postman.

## Anomaly Observation

After successful PUT and DELETE responses for product ID 1, a subsequent GET request still returned the original product with its old title. This shows that the changes did not persist, which is expected because DummyJSON only simulates update and delete operations. On a real API, the same result would be treated as a data persistence defect unless the documentation specified otherwise.

**Final GET Status:** HTTP 200 OK

**Observation:** Expected limitation of the DummyJSON practice API, not a confirmed bug.

## Conclusion

Through this assignment, I learned how to perform GET, POST, PUT and DELETE requests using Postman. I also learned how to analyse JSON response structures, verify expected results and identify data persistence limitations. Claude AI helped me understand API behaviour and interpret the responses during testing.
