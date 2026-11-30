
# Supplier API Integration

### Live Supplier API Connection | Automated Data Processing | Shopify Inventory Integration

A practical e-commerce integration project connecting an external supplier API to Shopify through a working API integration workflow.

The project demonstrates how supplier product data can be retrieved from a live API, extracted, processed, mapped to Shopify product variants and automatically transferred into Shopify inventory through the Shopify GraphQL Admin API.

The integration was developed and tested using Postman, JSON, PowerShell and Shopify's Admin API.

---

## Project Overview

The objective was to establish a working connection between an external supplier's API and Shopify and implement a workflow for processing supplier product data and updating Shopify inventory.

The project involved:

- Establishing an authenticated connection to a supplier API.
- Retrieving live supplier product feed data.
- Extracting a selected product from a large JSON catalogue.
- Processing product information, images, colours, sizes and stock records.
- Understanding the supplier's stock structure and business rules.
- Mapping supplier data to Shopify product variants.
- Retrieving Shopify inventory item identifiers.
- Implementing automated inventory update processing.
- Submitting bulk inventory updates through Shopify's GraphQL Admin API.
- Validating API responses and verifying the inventory changes inside Shopify.

**The integration successfully retrieved supplier data, processed and mapped the relevant records, automatically submitted inventory updates for 114 Shopify variants and verified the resulting inventory changes inside Shopify.**

## Integration Architecture

```text
EXTERNAL SUPPLIER API
        |
        | Authentication
        |
        v
LIVE SUPPLIER PRODUCT FEED
        |
        | REST API / JSON
        |
        v
DATA EXTRACTION & PROCESSING
        |
        | Selected product data
        | Product information
        | Images
        | Colour and size data
        | Supplier stock records
        |
        v
DATA MAPPING & VALIDATION
        |
        | Identify unique variants
        | Account for supplier data structure
        | Match Shopify variants
        | Retrieve inventory item IDs
        |
        v
AUTOMATED INVENTORY UPDATE WORKFLOW
        |
        | Process mapped data
        | Prepare inventory quantities
        | Submit bulk update
        |
        v
SHOPIFY GRAPHQL ADMIN API
        |
        | inventorySetQuantities
        |
        v
SHOPIFY INVENTORY
        |
        | 114 variants updated
        |
        v
VALIDATION & VERIFICATION
        |
        | API response validation
        | Shopify Admin verification
```

## Project Objectives

- Connect an external supplier API to Shopify.
- Authenticate securely with the supplier API.
- Retrieve live supplier product data.
- Extract relevant product data from a large catalogue.
- Process JSON data for integration.
- Identify unique product variants.
- Understand supplier-specific stock conventions.
- Map supplier product data to Shopify variants.
- Automate inventory update processing.
- Bulk-update Shopify inventory through an API.
- Validate the integration results.
- Confirm that the changes were successfully applied inside Shopify.

## Technologies & Tools

| Technology / Tool | Application |
|---|---|
| Supplier REST API | Live supplier data retrieval |
| JSON | Data exchange and product feed processing |
| Postman | API authentication, requests, workflow execution, testing and validation |
| Postman scripting | Automated data processing and inventory update execution |
| PowerShell | Data extraction, processing and JSON handling |
| Shopify Admin API | Shopify integration |
| GraphQL | Shopify data retrieval and inventory mutation |
| Shopify Development Store | Integration testing and verification |

---

# 1. Supplier API Connection & Authentication

The first stage involved establishing an authenticated connection to the supplier API.

A customer login endpoint was used to obtain the authentication credentials required for subsequent supplier API requests.

### Authentication endpoint

`POST /api/customer/login`

The authentication request was configured and tested through Postman.

Following successful authentication, the returned credentials were used to access the supplier's product feed.

**Authentication status: Successful.**

Sensitive authentication information, including passwords and access tokens, is excluded from this repository.

---

# 2. Live Supplier Product Feed

Following authentication, the supplier product feed was retrieved through a live API request.

### Product feed endpoint

`GET /api/product/feed`

The supplier returned product information in JSON format.

The original response contained a large catalogue, approximately 49 MB in size. Processing the entire catalogue repeatedly during development was unnecessary for establishing and testing the integration.

A selected product was therefore extracted from the original feed into a smaller JSON dataset.

This allowed the integration workflow to be developed and validated using actual supplier API data while avoiding repeated processing of the full catalogue.

**Live supplier data retrieval: Successful.**

---

# 3. Product Data Extraction & Processing

A selected product was extracted from the supplier's product feed.

The extracted dataset included:

- Product code.
- Product description.
- Product information.
- Product images.
- Colour options.
- Size options.
- Variant-related records.
- Supplier stock records.
- Pricing quantity information.

The extracted JSON file was approximately 334 KB, substantially smaller than the original supplier feed.

### Selected product data

| Field | Value |
|---|---|
| Product | Kiddies Crew Neck T-shirt, Fitted Long Sleeve |
| Product code | +27KCNFLSBPR |
| Images | 19 |
| Supplier stock records | 228 |
| Unique colour-size combinations | 114 |
| Colours | 19 |
| Sizes | 6 |

The extraction process allowed the selected product to be processed separately without repeatedly retrieving or processing the complete supplier catalogue.

---

# 4. Supplier Stock Structure & Business Logic

An important part of the integration was understanding how the supplier structured its stock information.

The extracted product contained 228 stock records, but these did not represent 228 separate colour-size combinations.

Each colour-size combination appeared twice because the supplier included two material variations:

- 140g Birdseye
- 140g Reverse Birdseye

This resulted in:

**228 supplier stock records representing 114 unique colour-size combinations.**

The Shopify product was structured around the 114 unique colour-size combinations.

Understanding the source data was necessary to avoid incorrectly treating duplicate material records as separate Shopify product variants.

## Supplier Stock Quantity Interpretation

During the integration, the supplier's quantity value of `99999` initially required investigation because it appeared across the relevant stock records.

Following clarification with the supplier, it was established that this quantity convention is used for custom, on-demand products.

The value therefore represents the supplier's designated quantity/availability convention for these products rather than a literal count of physical units held in a warehouse.

This clarification was important in understanding the supplier's business logic and how the data should be interpreted when transferring it into Shopify.

The integration used the quantity value returned by the supplier feed.

The supplier's stock conventions should be understood before applying automated inventory updates across other product categories, as different product types may have different stock behaviours.

---

# 5. Product Colour & Size Data

The selected product contained 19 colour options and 6 size options.

### Colours

- White
- Royal Blue
- Yellow
- Hi-Viz Yellow
- Maroon
- Lime
- Emerald Green
- Brown
- Charcoal
- Red
- Black
- Sky Blue
- Hi-Viz Lime
- Hi-Viz Orange
- Grey
- Bottle Green
- Gold
- Orange
- Navy

### Sizes

- 3–4
- 5–6
- 7–8
- 9–10
- 11–12
- 13–14

These options resulted in 114 unique colour-size combinations.

---

# 6. Shopify Product Preparation

The selected product was prepared in a Shopify development store.

The Shopify product configuration included:

- 19 colour options.
- 6 size options.
- 114 product variants.
- Product images.
- Inventory tracking.
- Inventory associated with the selected Shopify location.

The product was retained as a Draft during the integration testing process.

Publishing the product was not required to establish the API connection or demonstrate the inventory integration.

Retail pricing and storefront publication were outside the scope of the inventory update demonstrated in this project.

---

# 7. Supplier-to-Shopify Data Mapping

The integration required mapping the supplier's data structure to Shopify's product and inventory structure.

The supplier provided product and stock information using its own identifiers and data structure.

Shopify uses its own product, variant and inventory item identifiers.

The mapping process involved:

1. Identifying the selected product in the supplier feed.
2. Extracting the relevant product information.
3. Identifying the unique colour-size combinations.
4. Accounting for duplicate material stock records.
5. Retrieving the corresponding Shopify variants.
6. Obtaining Shopify inventory item IDs.
7. Associating the inventory items with the correct Shopify location.
8. Preparing the supplier-derived inventory update dataset.

The resulting update dataset contained 114 unique Shopify variants.

Understanding the relationship between the supplier's stock records and Shopify's variant structure was essential to ensure that the correct inventory items were targeted.

---

# 8. Automated Inventory Update Workflow

An automated inventory update workflow was implemented using the integration process developed in Postman.

The workflow processed the relevant supplier-derived data, mapped it to the Shopify inventory items and prepared the bulk inventory update.

Instead of manually entering stock quantities for individual Shopify variants, the integration workflow processed the mapped records and submitted the inventory changes through the Shopify GraphQL Admin API.

### Workflow execution

1. Retrieve the relevant supplier data.
2. Process the selected product and stock records.
3. Identify the unique colour-size combinations.
4. Match the data to Shopify variants.
5. Retrieve and use the relevant inventory item IDs.
6. Prepare the bulk inventory update.
7. Submit the inventory mutation to Shopify.
8. Validate the API response.
9. Verify the inventory changes inside Shopify.

This automated processing enabled inventory data for 114 variants to be submitted through a single integration workflow rather than requiring individual stock entries.

**Automated bulk inventory update: Successfully implemented and tested.**

---

# 9. Live Shopify API Integration

The integration was connected to Shopify through the Shopify Admin API.

The Shopify GraphQL endpoint was used to retrieve the required product and inventory information and submit the inventory update.

### Shopify API

| Field | Value |
|---|---|
| API | Shopify Admin API |
| API type | GraphQL |
| API version | 2026-10 |
| Inventory mutation | `inventorySetQuantities` |
| Store | Shopify development store |

The inventory mutation submitted the supplier-derived quantity data for the mapped Shopify inventory items.

### Inventory update parameters

| Parameter | Value |
|---|---|
| Quantity name | `available` |
| Adjustment reason | `correction` |
| Quantity source | Supplier product feed |
| Variants submitted | 114 |
| Inventory location | Selected Shopify location |
| Quantity value from feed | 99999 |

The inventory update was executed through the integration workflow and submitted to Shopify through a live API request.

The request returned a successful response, and the resulting inventory changes were visible inside Shopify Admin.

---

# 10. API Response & Validation

The final Shopify inventory mutation returned a successful API response.

### Integration results

| Validation | Result |
|---|---:|
| HTTP status | 200 |
| Variants submitted | 114 |
| Supplier quantity value | 99999 |
| GraphQL errors | 0 |
| Shopify user errors | 0 |
| Inventory adjustment entries returned | 228 |

The response returned 228 inventory adjustment entries.

These consisted of:

- 114 `available` quantity changes.
- 114 `on_hand` quantity changes.

These entries represented inventory changes across 114 variants, not 228 separate product variants.

### Independent verification

Following the successful API response, the inventory update was checked inside Shopify Admin.

The inventory changes were visible in Shopify, confirming that the submitted supplier-derived data had successfully been applied.

This provided verification beyond the API response itself.

---

# 11. Integration Results

The project successfully demonstrated the following:

- [x] Supplier API authentication.
- [x] Live supplier product feed request.
- [x] Successful retrieval of supplier JSON data.
- [x] Extraction of a selected product.
- [x] Product data processing.
- [x] Product image data extraction.
- [x] Identification of 228 supplier stock records.
- [x] Identification of 114 unique colour-size combinations.
- [x] Understanding of supplier material record duplication.
- [x] Clarification of supplier custom/on-demand quantity convention.
- [x] Shopify product preparation.
- [x] Shopify variant mapping.
- [x] Retrieval of Shopify inventory item identifiers.
- [x] Automated inventory update workflow implemented.
- [x] Bulk inventory update processing.
- [x] Live Shopify GraphQL inventory mutation.
- [x] Successful submission of inventory updates for 114 variants.
- [x] HTTP 200 response.
- [x] Zero GraphQL errors.
- [x] Zero Shopify user errors.
- [x] Inventory changes verified inside Shopify Admin.

---

# 12. Challenges & Solutions

## Large supplier catalogue

The original supplier product feed was approximately 49 MB.

Repeatedly retrieving and processing the entire catalogue during development was unnecessary.

**Solution:** A selected product was extracted into a smaller JSON dataset for focused processing and testing.

## Supplier stock records versus Shopify variants

The supplier returned 228 stock records, while the Shopify product required 114 unique colour-size combinations.

**Solution:** The supplier data structure was examined to identify duplicate material records and determine the correct variant mapping.

## Supplier-specific stock conventions

The quantity `99999` initially required investigation.

Supplier clarification established that this convention is used for custom, on-demand products.

**Solution:** The supplier's business logic was incorporated into the interpretation of the feed, rather than treating the value as a literal physical warehouse stock count.

## Shopify inventory identifiers

Shopify inventory updates require the relevant inventory item identifiers and location identifiers.

**Solution:** Shopify data was retrieved through GraphQL and mapped to the supplier-derived variant data before the mutation was submitted.

## Inventory update automation

The integration needed to process multiple variants without requiring individual inventory quantities to be entered manually.

**Solution:** An automated workflow was implemented to process the mapped data and submit the inventory update in bulk.

## API response validation

An HTTP success response alone does not necessarily confirm that all GraphQL operations were successful.

**Solution:** The response was checked for GraphQL errors and Shopify user errors, followed by verification of the resulting inventory inside Shopify Admin.

---

# 13. Current Integration Scope

### Successfully implemented and demonstrated

- Working authenticated supplier API connection.
- Live supplier product feed retrieval.
- Product data extraction and processing.
- Supplier-to-Shopify variant mapping.
- Automated inventory update workflow.
- Bulk inventory update processing.
- Live Shopify API inventory transfer.
- Successful update of 114 Shopify variants.
- API response validation.
- Inventory verification inside Shopify Admin.

### Further automation and production improvements

- Scheduled recurring execution.
- Background synchronisation without manually initiating the workflow.
- Full supplier catalogue synchronisation.
- Automated processing of additional products.
- Incremental updates instead of processing the entire catalogue.
- Production deployment.
- Automated monitoring and alerting.
- More comprehensive error recovery and retry infrastructure.

The automated inventory update workflow was implemented and successfully tested.

The current demonstration was initiated through Postman. Scheduled recurring execution and unattended production deployment have not yet been implemented.

This distinction separates the successful automated processing and inventory transfer from future deployment and scheduling work.

---

# 14. Future Development

Potential improvements to the integration include:

- Automated scheduled supplier feed retrieval.
- Processing multiple products in batches.
- Incremental updates instead of processing the entire catalogue.
- Automated product and variant matching.
- Inventory comparison before updates.
- Handling different supplier stock conventions.
- Logging successful and failed updates.
- Retry mechanisms for failed API requests.
- API rate-limit handling.
- Monitoring and reporting.
- Scheduled inventory synchronisation.
- Secure production credential management.
- Production deployment.

A production implementation would also require appropriate validation and safeguards to ensure supplier quantities are interpreted correctly across different product categories and stock models.

---

# 15. Security & Data Protection

This repository is intended to document the integration workflow without exposing private supplier or client information.

No private authentication credentials should be committed to the repository.

Sensitive information includes:

- Passwords.
- API tokens.
- Access credentials.
- Private supplier information.
- Customer data.
- Confidential product catalogue data.
- Store-specific secrets.

Credentials should be stored using secure environment variables or an appropriate secrets-management solution.

Supplier and client identities have been intentionally anonymised in this portfolio project.

---

# 16. Project Evidence

Screenshots can be added to the repository to demonstrate the integration and its results.

Recommended evidence:

1. Supplier authentication request and successful response.
2. Supplier product feed request and successful response.
3. Extracted product JSON dataset.
4. Supplier product and stock structure.
5. Shopify variant mapping.
6. Automated inventory update workflow.
7. Postman inventory mutation result.
8. API response showing 114 variants submitted and zero errors.
9. Shopify Admin showing the updated inventory.

### Suggested repository structure

```text
Supplier-API-Integration/
│
├── README.md
│
└── screenshots/
    ├── supplier-authentication.png
    ├── supplier-product-feed.png
    ├── product-data-extraction.png
    ├── supplier-data-mapping.png
    ├── shopify-variant-mapping.png
    ├── automated-inventory-workflow.png
    ├── inventory-update-result.png
    └── shopify-inventory-verification.png
```

Only screenshots that have actually been captured should be added.

Private credentials, tokens and confidential supplier information should be hidden before screenshots are uploaded.

---

# 17. Project Summary

This project demonstrates the establishment and successful execution of a supplier-to-Shopify API integration.

The work included supplier authentication, live product feed retrieval, JSON data extraction, product data processing, understanding supplier-specific stock conventions, variant mapping and automated inventory transfer through Shopify's GraphQL Admin API.

An automated workflow successfully processed the mapped data and submitted inventory updates for 114 Shopify variants.

The API response was validated, and the resulting inventory changes were independently verified inside Shopify Admin.

The project also demonstrated the importance of understanding the business meaning behind source data, particularly when supplier quantity values represent availability conventions for custom, on-demand products rather than literal physical stock counts.

### Final Status

| Component | Status |
|---|---|
| Supplier API connection | Successful |
| Authentication | Successful |
| Live supplier data retrieval | Successful |
| Data extraction and processing | Completed |
| Supplier data interpretation | Completed |
| Supplier-to-Shopify mapping | Completed for selected product |
| Automated inventory workflow | Implemented and tested |
| Bulk inventory processing | Successful |
| Live Shopify inventory transfer | Successful |
| Shopify inventory verification | Successful |
| Scheduled recurring sync | Future development |
| Production deployment | Future development |

---

Project concept, workflow planning, data extraction, data mapping, API testing, automated integration workflow, execution, validation and documentation.

