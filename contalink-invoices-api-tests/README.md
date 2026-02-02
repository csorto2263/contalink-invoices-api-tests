# Contalink Invoices API - Postman Tests

API functional tests for Invoices module using Postman.

## Tech Stack
- Postman
- REST API
- JavaScript (Postman Tests)

## Covered Scenarios

01 - Create Invoice (201)  
02 - Get Invoice by ID (200)  
03 - Patch Invoice (200/204)  
04 - Put Invoice (200/204)  
05 - Delete Invoice (200/204)  
06 - Get After Delete (404)  
07 - Validation - Negative Total (422)  
08 - Unauthorized - Missing Token (401)

## Setup

1. Import collection:
   - postman/Contalink-Invoices-Collection.json

2. Import environment:
   - postman/Contalink-Environment.json

3. Open environment and set:

baseUrl = https://candidates-api.contalink.com

auth_token = 


4. Select environment in Postman.

5. Run collection.

## Notes
- Tests include assertions for status codes and basic response validation.
- Variables are reused across requests.
