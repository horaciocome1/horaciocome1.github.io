# Portfolio content notes

Content revised on 11 December 2026 using the supplied `Horacio_Come_Senior_Android_Engineer_CV.docx` and the existing portfolio.

## Resume facts

- Name: Horácio Flávio Comé Júnior; professional display name: Horácio Comé.
- Senior Android Engineer, based in Portugal; production application experience since 2018.
- Johnson Controls / Sensormatic: Senior Software Engineer, January 2024–present.
- Native Android technical ownership for the Xamarin-to-Kotlin migration of TrueVUE Cloud Analytics.
- Independently redesigned the multi-database persistence and synchronization layer; unblocked end-to-end testing and fixed a long-standing resource leak.
- About 90 of 100 legacy-to-native functionality changes delivered in FY25. This is a migration delivery figure, not a performance percentage or a claim that the entire migration is complete.
- Lifecycle, custom events, background processing, MVVM refactoring, release validation, Cycle Count/device fixes, and mentoring are supported by the CV.
- WIT Software: Software Engineer, August 2021–December 2023, Coimbra.
- M-Pesa products serving over 2 million users during that period; feature work included eKYC, device management, and loan applications.
- Earlier roles, education, and technology lists follow the CV.

The M-Pesa summary and case study use the CV's dated 2M+ product-reach figure. The identity-check diagram illustrates the customer-to-app handoff at a conceptual level. The previous portfolio's approximate 5 million figure has been removed. The TrueVUE case study does not interpret the CV's “after about 12 months” wording as a project-duration or time-saved metric.

## Existing portfolio and product context

- The five M-Pesa markets come from the existing portfolio: Mozambique, Lesotho, Tanzania, DRC, and Ghana. The reach figure describes the products, not users attributable to one engineer's features.
- TrueVUE retail/device and RAIN RFID context comes from the existing portfolio and [Sensormatic's public product page](https://www.sensormatic.com/landing/truevue-incloud).
- Kumbase and Markado remain secondary work summaries. Their existing descriptions are consistent with [Kumbase](https://kumbase.com) and [Markado](https://www.markado.pt/), with local project READMEs used to confirm the product scope. No implementation code or internal architecture is reproduced.
- No start dates, customer counts, availability promises, testimonials, performance improvements, or engagement preferences have been invented for the independent products.

## Assets and CV

The TrueVUE diagram compares the transaction failures with the testing outcome after the redesign. The M-Pesa diagram illustrates a single eKYC request. They are explanatory illustrations, not screenshots or proprietary system specifications. Social PNGs are rendered from these SVGs. The downloadable CV is the supplied `Horacio_Come_Senior_Android_Engineer_CV.pdf`, published unchanged at `assets/horacio-come-cv.pdf`. The online CV is maintained as HTML; asset exports do not regenerate the PDF. The original DOCX is not published. Current location on the website and in structured data is limited to Portugal.

## Updating content

Edit the static HTML directly. Update dates, scope, and figures consistently across the homepage, relevant case study, online CV, diagrams, and social artwork. Replace the downloadable PDF when a revised copy is supplied. Refresh `sitemap.xml` last-modified dates when page content changes. After changing SVG artwork, run `npm run build:assets`; validate changes with `npm test`.
