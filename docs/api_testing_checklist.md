# API Testing Checklist with Postman

Practice/portfolio checklist by Naveen Kurapati. Use with a generic or public practice API; do not test systems you are not authorized to access.

## Setup

- [ ] Create a Postman collection for the API under test
- [ ] Use environment variables for `{{baseUrl}}` and any tokens — never hard-code secrets
- [ ] Confirm test data is synthetic and safe to create, update, and delete

## For each endpoint

### Request
- [ ] Correct HTTP method (GET, POST, PUT/PATCH, DELETE)
- [ ] Correct URL and path/query parameters
- [ ] Required headers set (for example `Content-Type: application/json`)
- [ ] Authorization header/token included where required
- [ ] Request body matches the API specification

### Response — positive cases
- [ ] Status code is correct (`200` OK, `201` Created)
- [ ] Response JSON has the expected structure and required fields
- [ ] Field data types are correct (string, number, boolean, date)
- [ ] Created/updated values match what was sent
- [ ] Response time is acceptable

### Response — negative cases
- [ ] Missing required field returns `400` with a clear error message
- [ ] Invalid ID returns `404`
- [ ] Missing/invalid token returns `401` or `403`
- [ ] Invalid data type or format is rejected
- [ ] Error responses do not expose stack traces or sensitive data

### Data checks
- [ ] GET after POST returns the newly created record
- [ ] GET after DELETE returns `404`
- [ ] Pagination, filtering, and sorting behave as specified

## Evidence to record

- [ ] Request and response screenshots or exported collection run
- [ ] Status codes and response bodies for pass/fail cases
- [ ] Defects logged with steps to reproduce, expected vs. actual result, and severity
