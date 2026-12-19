# Software Testing & API Testing with Postman

A practice/portfolio QA project by **Naveen Kurapati** covering manual test design, API testing with Postman, and a computer system validation (CSV) checklist sample.

> Note: This is a learning/portfolio project. The example application and data are generic/synthetic practice scenarios. It does not describe testing performed for any employer, client, or regulated system.

## Skills demonstrated

- Manual / functional test case design
- Positive, negative, and boundary-value testing
- API testing with Postman (methods, status codes, headers, JSON bodies)
- Defect reporting and test evidence
- CSV / validation documentation concepts

## Project structure

```text
software-testing-api-postman/
├── docs/
│   ├── api_testing_checklist.md
│   └── csv_validation_checklist.md
└── README.md
```

## Manual test cases (sample: appointment booking form)

| ID | Scenario | Test steps | Expected result | Priority |
|---|---|---|---|---|
| TC-01 | Book appointment with valid details | Enter valid patient, department, date, and time; submit | Confirmation message with appointment ID is displayed | High |
| TC-02 | Submit with required field missing | Leave appointment date blank; submit | Validation error; appointment is not created | High |
| TC-03 | Book in the past | Select a past date; submit | Error: appointment date must be in the future | High |
| TC-04 | Duplicate booking | Submit the same patient/department/date/time twice | Duplicate warning or rejection on second submit | Medium |
| TC-05 | Cancel appointment | Open a booked appointment; choose Cancel; confirm | Status changes to Cancelled and slot is released | High |
| TC-06 | Search by patient ID | Enter an existing patient ID in search | Matching appointments are listed | Medium |
| TC-07 | Invalid patient ID format | Enter special characters in patient ID; search | Clear validation message; no crash | Medium |
| TC-08 | Boundary: maximum notes length | Enter notes at and above the character limit | At limit: accepted. Above limit: validation error | Low |

## API testing with Postman

See [`docs/api_testing_checklist.md`](docs/api_testing_checklist.md) for the full checklist. In summary, for each endpoint I verify:

- Correct method and URL, with environment variables for base URL and tokens
- Status codes: `200` success, `201` created, `400` bad request, `401` unauthorized, `404` not found
- Response JSON structure, required fields, and data types
- Error messages are clear and do not expose sensitive information
- Headers such as `Content-Type: application/json`
- Negative cases: missing fields, invalid IDs, unauthorized access
- Response time is within an acceptable range

Example practice requests (generic):

```text
GET    {{baseUrl}}/appointments
GET    {{baseUrl}}/appointments/{{appointmentId}}
POST   {{baseUrl}}/appointments
PUT    {{baseUrl}}/appointments/{{appointmentId}}
DELETE {{baseUrl}}/appointments/{{appointmentId}}
```

## CSV validation checklist (sample)

See [`docs/csv_validation_checklist.md`](docs/csv_validation_checklist.md) for a sample checklist covering user requirements, risk assessment, IQ/OQ/PQ-style test evidence, traceability, and change control concepts.

## What I practiced

Writing test cases with clear expected results, separating positive and negative scenarios, and documenting evidence so another tester can reproduce the result.

## Connect

- GitHub: https://github.com/naveen-kurapati-healthit
- LinkedIn: https://www.linkedin.com/in/naveen-kurapati-healthit/
