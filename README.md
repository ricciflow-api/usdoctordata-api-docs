# US Doctor Data API documentation

Mintlify documentation for the US Doctor Data v3 API.

The v3 application and SQL migration are deployed. Growth and Pro accounts can use the direct-contact endpoints.

Run `npm run validate` to validate OpenAPI, all configured MDX pages and assets. Generate schemas, endpoint pages and the OpenAPI specification from the application repository with `bun scripts/generate-api-v3-docs.mjs`.

The v3 quickstart returns contacts directly. Guides document credit caps, idempotent recovery, account/IP/concurrency rate limits, suppression, snapshot cursors, asynchronous exports and search recovery.

Name-based doctor lookup and name filters are defined in the generated v3.1 contract. The docs include a preview-first workflow for selecting IDs and exporting available business addresses.
