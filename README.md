# Online Book Store - QA Requirement Analysis

**Author:** Bilal Shabbir

## Primary Submission
- **Word Deliverable:** [docs/Online_BookStore_Requirement_Analysis.docx](docs/Online_BookStore_Requirement_Analysis.docx)

## Requirement Coverage (S1-S6)
| Section | Deliverable Coverage | Where Covered |
| :--- | :--- | :--- |
| **S1** | Business goal, user personas, and 5 core workflows | Word document (`S1`) |
| **S2** | Functional Requirements (`FR-01` to `FR-09`, MoSCoW priorities) | Word document (`S2`) + `features/*.feature` |
| **S3** | Non-Functional Requirements (`NFR-01` to `NFR-05`, metrics & validation) | Word document (`S3`) + `features/non_functional_checks.feature` |
| **S4** | Agile User Stories (`US-01` to `US-08`) mapped to FRs & story points | Word document (`S4`) |
| **S5** | 21 Gherkin Acceptance Criteria scenarios (happy paths, negative cases, NFR checks) | Word document (`S5`) + `features/*.feature` |
| **S6** | Product backlog (`BL-01` to `BL-10`), Sprint 1 & Sprint 2 plans, Definition of Done | Word document (`S6`) |

## Feature Files (`features/`)
The `.feature` files provide BDD acceptance specifications mirroring Section S5 of the Word document (covering `FR-01` to `FR-09` and `NFR-01` to `NFR-05`). Because this repository covers the QA requirement analysis phase without an application codebase under test, these files serve as executable-ready Gherkin specifications to be bound to step definitions (e.g., Cucumber, Behave, or Playwright-BDD) and CI once the target web application is implemented.

- `features/authentication.feature` - Registration, valid/invalid login, 5-attempt lockout, password reset (`FR-01`, `FR-02`)
- `features/catalog_search.feature` - Category browsing/sorting/pagination, title search, no-results handling, book details (`FR-03`, `FR-04`, `FR-05`)
- `features/cart_checkout.feature` - Add to cart, quantity update, out-of-stock check, remove item, valid checkout, declined payment (`FR-06`, `FR-07`, `FR-08`)
- `features/account_management.feature` - Shipping profile updates and order history (`FR-08`, `FR-09`)
- `features/non_functional_checks.feature` - Performance, security, availability/scalability, and WCAG 2.1 AA accessibility checks (`NFR-01` to `NFR-05`)
