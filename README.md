# Open Charge Map – API Functional Tests

## Overview

This Postman collection was created as part of a QA assignment to validate the Open Charge Map v3 API, with a focus on POI search functionality and the `AddressInfo` response object. The collection uses native Postman JavaScript assertions without external libraries.

## Setup and execution

1. Import `Open Charge Map functional tests collection.postman_collection.json` into Postman.
2. Configure the following collection variables:

   | Variable | Value |
   | --- | --- |
   | `baseUrl` | `https://api.openchargemap.io/v3` |
   | `apiKey` | Your Open Charge Map API key. It generates inside Open Charge Map code base with each build, has to be hardcoded|

3. Run the entire collection using Postman's Collection Runner in the default request order, and review the test results.

The API key is passed via the `X-API-Key` request header. Keep your key out of version control.

## Test coverage

| Endpoint | Validations |
| --- | --- |
| `GET /referencedata` | HTTP 200, response time below 1,000 ms, valid JSON. Builds a country ISO-code-to-ID mapping for future use. |
| `GET /poi` | HTTP 200, response time below 1,000 ms, non-empty response array, maximum result count, and targeted `AddressInfo` validation. |

For each returned POI, the collection validates the `AddressInfo` object, coordinate data types and ranges, numeric distance below the requested threshold, and numeric `CountryID`.

## Test data and scope

The POI pre-request script defines the search coordinates (`-33.9258`, `18.4232`), distance (`30`), and maximum results (`100`). These values can be adjusted directly in the script. Next iteration will include dynamic resolution of input parameters

The suite uses a deterministic positive search scenario. Country ID matching is currently skipped pending a dataset of known city coordinates and expected country IDs. The reference-data mapping is prepared but not yet consumed by an active assertion. Full response schema validation, negative scenarios, and performance/load testing are outside the current scope; the response-time assertion is a basic threshold check.
