# API Test Report: Automation Exercise (`/api_list`)

- **API Documentation:** `https://automationexercise.com/api_list`
- **Tool:** Postman Desktop (`12.34.0`)
- **Collection:** [automation-exercise.postman_collection.json](./automation-exercise.postman_collection.json)
- **Environment:** [automation-exercise.postman_environment.json](./automation-exercise.postman_environment.json) (`email`, `password` variables; values kept empty in Git for security)

## 1. How I Tested It

- Created all 14 documented requests (`API 1` to `API 14`) in Postman and ran the account lifecycle in order (`API 11 Create -> API 7..10 Login checks -> API 14 Get -> API 13 Update -> API 12 Delete`).
- Used `multipart/form-data` (`Body -> form-data`) for `POST`, `PUT`, and `DELETE` endpoints with parameters, and query parameters for `GET /api/getUserDetailByEmail`.
- Added JavaScript assertions (`Scripts -> After response`) on every request to check both the JSON `responseCode` / payload and the actual HTTP transport status code.

## 2. Results by Endpoint

| ID | Method & Endpoint | Expected Code | Actual HTTP | JSON `responseCode` | Assertions | Result |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **API 1** | `GET /api/productsList` | 200 | `200 OK` | `200` | 2/2 passed | Pass |
| **API 2** | `POST /api/productsList` | 405 | `200 OK` | `405` | 1/2 passed (HTTP status failed) | Fail (Contract) |
| **API 3** | `GET /api/brandsList` | 200 | `200 OK` | `200` | 2/2 passed | Pass |
| **API 4** | `PUT /api/brandsList` | 405 | `200 OK` | `405` | 1/2 passed (HTTP status failed) | Fail (Contract) |
| **API 5** | `POST /api/searchProduct` (`top`) | 200 | `200 OK` | `200` | 2/2 passed | Pass |
| **API 6** | `POST /api/searchProduct` (no param) | 400 | `200 OK` | `400` | 1/2 passed (HTTP status failed) | Fail (Contract) |
| **API 11** | `POST /api/createAccount` | 201 | `200 OK` | `201` | 1/2 passed (HTTP status failed) | Fail (Contract) |
| **API 7** | `POST /api/verifyLogin` (valid) | 200 | `200 OK` | `200` | 2/2 passed | Pass |
| **API 8** | `POST /api/verifyLogin` (no email) | 400 | `200 OK` (after initial `503`) | `400` | 1/2 passed (HTTP status failed) | Fail (Contract) |
| **API 9** | `DELETE /api/verifyLogin` | 405 | `200 OK` | `405` | 1/2 passed (HTTP status failed) | Fail (Contract) |
| **API 10** | `POST /api/verifyLogin` (invalid) | 404 | `200 OK` | `404` | 1/2 passed (HTTP status failed) | Fail (Contract) |
| **API 14** | `GET /api/getUserDetailByEmail` | 200 | `200 OK` | `200` | 2/2 passed | Pass |
| **API 13** | `PUT /api/updateAccount` | 200 | `200 OK` | `200` | 2/2 passed | Pass |
| **API 12** | `DELETE /api/deleteAccount` | 200 | `200 OK` | `200` | 2/2 passed | Pass |

**Summary:** 7 of 14 endpoints passed completely (`200 OK` matching JSON `responseCode`). The other 7 returned the expected JSON message and `responseCode`, but failed the HTTP status code check.

## 3. Main Findings

1. **HTTP `200 OK` returned for all error and `201 Created` responses (7/14 endpoints):**
   - `API 2, 4, 6, 8, 9, 10, 11` all returned HTTP `200 OK` at the transport layer while putting `201`, `400`, `404`, or `405` only inside the JSON body (`responseCode`).
   - In real REST APIs, clients and monitoring tools rely on the actual HTTP status code (`400`, `404`, `405`, `201`) rather than parsing `200 OK` error envelopes.

2. **Responses sent as `text/html` instead of `application/json`:**
   - Postman detected all API responses as `HTML` by default instead of `JSON`, showing that the server omits or misconfigures the `Content-Type: application/json` response header.

3. **Transient `503 Service Unavailable` under server load (`API 8`):**
   - On the first execution of `API 8`, the server returned `503 Service Unavailable` with an HTML page (`"This website is under heavy load (queue full)"`). Re-running the same request returned the standard `200 OK` JSON envelope.

4. **Missing validation on `PUT /api/updateAccount` (`API 13`):**
   - Sending `PUT /api/updateAccount` with empty profile fields (`title`, `firstname`, `lastname`, `address1`, `city`, etc.) still returned `200 OK` and `"User updated!"`.

## 4. Postman Evidence Screenshots

- **`API 2`: HTTP `200 OK` vs. expected `405` assertion failure:**

![API 2 failing HTTP 405 status check](./screenshots/api-02-http-200-vs-405.jpg)

- **`API 5`: `form-data` search request (`search_product=top`):**

![API 5 searchProduct with form-data](./screenshots/api-05-search-form-data.jpg)

- **`API 8`: Transient `503 Service Unavailable` (`queue full`) response:**

![API 8 returning 503 Service Unavailable](./screenshots/api-08-503-heavy-load.jpg)

- **`API 11`: Account creation returning HTTP `200 OK` instead of `201`:**

![API 11 returning HTTP 200 instead of 201](./screenshots/api-11-http-200-vs-201.jpg)

- **`API 14`: `GET /api/getUserDetailByEmail` with `{{email}}` environment variable:**

![API 14 GET user detail by email](./screenshots/api-14-get-user-detail.jpg)
