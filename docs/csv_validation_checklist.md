# CSV Validation Checklist (Sample)

Practice/portfolio sample by Naveen Kurapati, based on computer system validation (CSV) concepts. This is a learning template, not a validation record for any real or regulated system.

## 1. Planning

- [ ] Validation plan defines scope, system description, and responsibilities
- [ ] User Requirement Specification (URS) is approved
- [ ] Risk assessment identifies GxP / patient-safety / data-integrity impact
- [ ] Validation strategy is risk-based (test more where risk is higher)

## 2. Requirements & traceability

- [ ] Functional requirements traced to URS items
- [ ] Each requirement has at least one test case
- [ ] Requirements Traceability Matrix (RTM) is maintained

## 3. Installation Qualification (IQ) — sample checks

- [ ] Correct software version installed in the test environment
- [ ] User roles and access levels configured as specified
- [ ] Audit trail enabled
- [ ] Backup and restore procedure verified

## 4. Operational Qualification (OQ) — sample checks

- [ ] Login with valid credentials succeeds; invalid credentials are rejected
- [ ] Role-based access: unauthorized functions are hidden/blocked
- [ ] Required-field and format validations work as specified
- [ ] Audit trail records who changed what, and when
- [ ] Electronic signatures (if applicable) require re-authentication

## 5. Performance Qualification (PQ) — sample checks

- [ ] End-to-end business process completed with realistic test data
- [ ] Reports/exports match source data
- [ ] System performs acceptably under expected user load

## 6. Documentation & evidence

- [ ] Test scripts include steps, expected results, actual results, pass/fail
- [ ] Screenshots/evidence attached and dated
- [ ] Deviations documented, investigated, and closed
- [ ] Validation summary report approved before go-live

## 7. Change control & periodic review

- [ ] Changes assessed for validation impact before implementation
- [ ] Re-testing/regression scope defined for each change
- [ ] Periodic review scheduled to confirm the system remains in a validated state
