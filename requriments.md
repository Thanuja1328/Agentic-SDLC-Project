# Software Requirements Specification

**Source:** Jira User Story `EPMCDMETST-75334`  
**Document Status:** Final draft for approval  
**Scope:** Accommodation search filters and preferred-currency price display

## Project Overview

The accommodation search results page shall allow an authenticated traveler to filter accommodations by amenities and property type and to view accommodation prices in a preferred currency.

The supported amenities shall be:

- Free Wi-Fi
- Breakfast included

The supported property types shall be:

- Hotel
- Villa

The supported preferred currencies shall be:

| Currency Name | ISO Code | Numeric Identifier |
|---|---|---|
| United States dollar | USD | 840 |
| Euro | EUR | 978 |
| Pound sterling | GBP | 826 |

## Business Objective

| ID | Objective | Traceability |
|---|---|---|
| BO-001 | Reduce the time required to find relevant accommodations by enabling targeted filtering by amenities and property type. | Jira Business Requirement / Value |
| BO-002 | Improve booking confidence by displaying accommodation prices with the preferred currency code, numeric identifier, and currency name. | Jira Business Requirement / Value |
| BO-003 | Allow travelers to understand accommodation prices in a familiar preferred currency. | Jira General Description |
| BO-004 | Support traveler identification of relevant accommodations through individually and simultaneously applied filters. | Jira Acceptance Criteria 3-5 |

## Functional Requirements

### Authentication and Access

| ID | Requirement | Traceability |
|---|---|---|
| FR-001 | The system shall require a traveler to be logged in before allowing access to accommodation search results. | Clarification 10 |
| FR-002 | The system shall require a traveler to be logged in before allowing access to preferred-currency profile settings. | Clarification 10 |
| FR-003 | The system shall deny accommodation search access to an unauthenticated traveler and shall require authentication. | Clarification 10 |

### Amenity Filters

| ID | Requirement | Traceability |
|---|---|---|
| FR-004 | The accommodation search results page shall provide an amenities filter. | Jira Acceptance Criterion 1 |
| FR-005 | The amenities filter shall provide exactly the options "Free Wi-Fi" and "Breakfast included". | Jira Acceptance Criterion 1 |
| FR-006 | When the traveler applies the "Free Wi-Fi" filter, the system shall display only accommodations that have Free Wi-Fi. | Jira Scenario 1 |
| FR-007 | When the traveler applies the "Breakfast included" filter, the system shall display only accommodations that include Breakfast included. | Jira Scenario 2 |
| FR-008 | The system shall show an applied amenity filter as active. | Jira Scenarios 1-2 |
| FR-009 | The system shall allow only one amenities option to be selected at a time. | Clarification 7 |
| FR-010 | The traveler shall be able to remove an active amenities filter using a Clear control. | Clarification 8 |

### Property-Type Filters

| ID | Requirement | Traceability |
|---|---|---|
| FR-011 | The accommodation search results page shall provide a property-type filter. | Jira Acceptance Criterion 2 |
| FR-012 | The property-type filter shall provide exactly the options "Hotel" and "Villa". | Jira Acceptance Criterion 2 |
| FR-013 | When the traveler applies the "Hotel" filter, the system shall display only accommodations with property type Hotel. | Jira Scenario 3 |
| FR-014 | When the traveler applies the "Villa" filter, the system shall display only accommodations with property type Villa. | Jira Scenario 4 |
| FR-015 | The system shall show an applied property-type filter as active. | Jira Scenarios 3-4 |
| FR-016 | The system shall allow only one property-type option to be selected at a time. | Clarification 7 |
| FR-017 | The traveler shall be able to remove an active property-type filter using a Clear control. | Clarification 8 |

### Combined Filters and No-Results State

| ID | Requirement | Traceability |
|---|---|---|
| FR-018 | The traveler shall be able to apply an amenities filter and a property-type filter simultaneously. | Jira Acceptance Criterion 3; Scenario 5 |
| FR-019 | The system shall display only accommodations that match both the active amenities filter and the active property-type filter. | Jira Acceptance Criterion 4; Scenario 5 |
| FR-020 | If active filters match no accommodations, the system shall display a clear No results state. | Jira Acceptance Criterion 5; Scenario 6 |
| FR-021 | The system shall display no accommodation entries in the results list when the No results state is displayed. | Jira Scenario 6 |
| FR-022 | The system shall recalculate and update search results after a filter is applied or cleared. | Jira Acceptance Criteria 3-5 |

### Preferred-Currency Profile

| ID | Requirement | Traceability |
|---|---|---|
| FR-023 | The system shall provide the preferred-currency setting in the authenticated traveler profile. | Clarification 1 |
| FR-024 | The profile setting shall allow selection of USD, EUR, or GBP. | Jira Acceptance Criterion 7 |
| FR-025 | The system shall save one supported currency as the traveler preferred currency. | Clarification 18 |
| FR-026 | The saved preferred currency shall persist across sessions. | Clarification 18 |
| FR-027 | After Save, the system shall update existing accommodation search results immediately using the saved currency. | Clarification 18 |
| FR-028 | If no preferred currency is set, the system shall use the traveler locale to determine the default currency. | Clarification 11 |
| FR-029 | If locale-based detection identifies a supported currency, the system shall use that currency as the default. | Clarification 11 |
| FR-030 | If locale-based detection identifies an unsupported currency, the system shall use USD as the fallback currency. | Clarification 12 |
| FR-031 | The system shall prevent the traveler from applying an unsupported preferred currency. | Jira Acceptance Criterion 11 |
| FR-032 | When an unsupported currency is selected, the system shall display a validation message that lists USD, EUR, and GBP as supported currencies. | Jira Scenario 10 |
| FR-033 | The system shall not apply or persist an unsupported preferred currency. | Jira Acceptance Criterion 11; Scenario 10 |

### Currency Conversion and Display

| ID | Requirement | Traceability |
|---|---|---|
| FR-034 | The system shall convert accommodation prices to the traveler preferred currency using an internal exchange-rate service. | Clarifications 2 and 4 |
| FR-035 | The system shall retrieve currency name, ISO code, and numeric identifier from the configured currency data source before displaying currency information. | Jira Acceptance Criterion 8 |
| FR-036 | The system shall recognize and use the following verified currency metadata: United States dollar — USD — 840; Euro — EUR — 978; Pound sterling — GBP — 826. | Jira Acceptance Criterion 7 |
| FR-037 | The system shall display each accommodation price together with the currency code, numeric identifier, and currency name. | Jira Acceptance Criterion 9 |
| FR-038 | The system shall display currency details in the format `<CODE> <NUM> - <Currency Name>`. | Jira Acceptance Criterion 10 |
| FR-039 | The system shall display USD prices using "USD 840 - United States dollar". | Jira Scenario 7 |
| FR-040 | The system shall display EUR prices using "EUR 978 - Euro". | Jira Scenario 8 |
| FR-041 | The system shall display GBP prices using "GBP 826 - Pound sterling". | Jira Scenario 9 |
| FR-042 | The system shall use the English currency name supplied by the configured currency data source. | Clarification 17 |
| FR-043 | The system shall fix exchange rates for the duration of the current search session. | Clarification 5 |
| FR-044 | The system shall not apply application-side rounding to converted price values. | Clarification 6 |
| FR-045 | The system shall hide decimal places only when the returned converted value is a whole number. | Clarification 6 |

### Failure and Negative Scenarios

| ID | Requirement | Traceability |
|---|---|---|
| FR-046 | If the currency data source cannot retrieve the currency name, ISO code, or numeric identifier, the system shall display an error indicating that currency information is temporarily unavailable. | Jira Acceptance Criterion 12; Scenario 11 |
| FR-047 | If the currency data source is unavailable, the system shall not display incorrect or partial currency metadata. | Jira Acceptance Criterion 12 |
| FR-048 | If the internal exchange-rate service is unavailable, the system shall display an error and retain the original accommodation price. | Clarification 9 |
| FR-049 | If exchange-rate conversion is unavailable, the system shall not use an assumed exchange rate to change the original price. | Clarification 9 |

## Non-Functional Requirements

| ID | Requirement | Acceptance Measure | Traceability |
|---|---|---|---|
| NFR-001 | Accommodation search and filter requests shall meet the approved response-time target. | 95% of measured requests shall complete within 2 seconds. | Clarification 13 |
| NFR-002 | The accommodation search filters and currency controls shall conform to WCAG 2.2 Level AA. | Automated and manual accessibility testing shall verify applicable WCAG 2.2 Level AA criteria. | Clarification 14 |
| NFR-003 | The search filters and currency display shall be supported in Chrome. | Positive and negative scenarios shall pass in Chrome. | Clarification 15 |

## Business Rules

| ID | Rule | Traceability |
|---|---|---|
| BR-001 | Only one amenities filter option may be active at a time. | Clarification 7 |
| BR-002 | Only one property-type filter option may be active at a time. | Clarification 7 |
| BR-003 | The active amenities filter and active property-type filter shall both match for an accommodation to be included. | Jira Acceptance Criterion 4; Scenario 5 |
| BR-004 | A Clear control shall remove the corresponding active filter. | Clarification 8 |
| BR-005 | Supported preferred currencies shall be USD, EUR, and GBP. | Jira Acceptance Criterion 7 |
| BR-006 | A traveler shall save one supported preferred currency in the profile and shall remain logged in to use the profile currency setting and accommodation search. | Clarifications 10 and 18 |
| BR-007 | If no preferred currency is stored, the locale determines the default currency. | Clarification 11 |
| BR-008 | If the locale currency is unsupported, USD is the fallback currency. | Clarification 12 |
| BR-009 | The internal exchange-rate service shall provide exchange rates for preferred-currency conversion. | Clarifications 2 and 4 |
| BR-010 | Exchange rates shall remain fixed for the entire search session. | Clarification 5 |
| BR-011 | Currency names shall remain in English even when the traveler is using another language setting. | Clarification 17 |
| BR-012 | Converted values shall not be rounded by the application. | Clarification 6 |
| BR-013 | Decimal places shall be hidden only for whole-number converted values. | Clarification 6 |

## Assumptions

| ID | Assumption | Status |
|---|---|---|
| AS-001 | "Search session" means the duration of the current accommodation search session, as agreed by the product and architecture teams. | Approved duration only; session boundary details are unresolved |
| AS-002 | "Clear control" removes the corresponding active amenities or property-type filter. | Approved behavior |
| AS-003 | The configured currency data source provides USD, EUR, and GBP metadata. | Jira Precondition |
| AS-004 | Accommodation search results include amenity metadata and property-type metadata. | Jira Precondition |
| AS-005 | The exact source, endpoint, and response contract of the internal exchange-rate service are to be supplied outside this user story. | Approved source type only |

## Dependencies

| ID | Dependency | Traceability |
|---|---|---|
| DEP-001 | Accommodation records shall include the Free Wi-Fi and Breakfast included amenity flags. | Jira Precondition |
| DEP-002 | Accommodation records shall include Hotel or Villa property-type classification. | Jira Precondition |
| DEP-003 | A configured currency data source shall provide Currency Name, ISO currency code, and numeric identifier. | Jira Precondition |
| DEP-004 | An internal exchange-rate service shall provide exchange rates for currency conversion. | Clarifications 2 and 4 |
| DEP-005 | Traveler profile functionality shall support persistent preferred-currency storage. | Clarification 18 |
| DEP-006 | Authentication functionality shall identify logged-in travelers and prevent anonymous search and profile access. | Clarification 10 |
| DEP-007 | Locale information shall be available to determine the default currency for a traveler without a saved preference. | Clarifications 11 and 12 |
| DEP-008 | UX/content approval shall be required for exact interface and error-message wording. | Clarification 16 |

## Constraints

| ID | Constraint | Traceability |
|---|---|---|
| CON-001 | The solution shall support only USD, EUR, and GBP as approved preferred currencies. | Jira Acceptance Criterion 7 |
| CON-002 | Authentication shall be required for accommodation search and profile currency settings. | Clarification 10 |
| CON-003 | Exchange rates shall be obtained from an internal service. | Clarification 4 |
| CON-004 | Exchange rates shall remain fixed for the duration of the search session. | Clarification 5 |
| CON-005 | Converted values shall not be rounded by the application. | Clarification 6 |
| CON-006 | Whole-number converted values shall not display decimal places. | Clarification 6 |
| CON-007 | Currency names shall use English text supplied by the currency data source. | Clarification 17 |
| CON-008 | The solution shall meet WCAG 2.2 Level AA. | Clarification 14 |
| CON-009 | The solution shall support Chrome. | Clarification 15 |
| CON-010 | 95% of measured accommodation search and filter requests shall complete within 2 seconds. | Clarification 13 |

## Acceptance Criteria

### Positive Scenarios

| ID | Scenario | Acceptance Test |
|---|---|---|
| AC-001 | Filter by Free Wi-Fi | Given a logged-in traveler viewing results, when "Free Wi-Fi" is applied, then only accommodations with Free Wi-Fi are displayed and the filter is shown active. |
| AC-002 | Filter by Breakfast included | Given a logged-in traveler viewing results, when "Breakfast included" is applied, then only accommodations with Breakfast included are displayed and the filter is shown active. |
| AC-003 | Filter by Hotel | Given a logged-in traveler viewing results, when "Hotel" is applied, then only Hotel accommodations are displayed and the filter is shown active. |
| AC-004 | Filter by Villa | Given a logged-in traveler viewing results, when "Villa" is applied, then only Villa accommodations are displayed and the filter is shown active. |
| AC-005 | Combine filters | Given a logged-in traveler viewing results, when Free Wi-Fi and Hotel are applied, then only accommodations that have Free Wi-Fi and are Hotels are displayed. |
| AC-006 | Save and apply USD | Given a logged-in traveler, when USD is saved in the profile, then USD persists across sessions and existing search results update immediately. |
| AC-007 | Save and apply EUR | Given a logged-in traveler, when EUR is saved in the profile, then EUR persists across sessions and existing search results update immediately. |
| AC-008 | Save and apply GBP | Given a logged-in traveler, when GBP is saved in the profile, then GBP persists across sessions and existing search results update immediately. |
| AC-009 | Display USD metadata | Given a preferred currency of USD, then the price includes "USD 840 - United States dollar". |
| AC-010 | Display EUR metadata | Given a preferred currency of EUR, then the price includes "EUR 978 - Euro". |
| AC-011 | Display GBP metadata | Given a preferred currency of GBP, then the price includes "GBP 826 - Pound sterling". |
| AC-012 | Locale fallback to supported currency | Given no saved preferred currency and a locale currency of USD, EUR, or GBP, then the corresponding supported currency is used. |
| AC-013 | Locale fallback to USD | Given no saved preferred currency and a locale currency outside USD, EUR, and GBP, then USD is used. |
| AC-014 | Clear an active filter | Given an active amenities or property-type filter, when Clear is used, then the corresponding filter is removed and results are recalculated. |

### Negative Scenarios

| ID | Scenario | Acceptance Test |
|---|---|---|
| AC-015 | No matching accommodations | Given active filters that match no accommodations, then a clear No results state is displayed and no accommodation entries are listed. |
| AC-016 | Unsupported currency | Given a traveler submits an unsupported preferred currency, then a validation message lists USD, EUR, and GBP and the unsupported currency is not applied or saved. |
| AC-017 | Currency data source unavailable | Given the currency data source is unavailable, then a temporary-unavailable error is displayed and no incorrect or partial currency metadata is displayed. |
| AC-018 | Exchange-rate service unavailable | Given the internal exchange-rate service is unavailable, then an error is displayed and the original accommodation price is retained. |
| AC-019 | Unauthenticated search access | Given an unauthenticated traveler, when accommodation search is accessed, then access is denied until authentication is completed. |
| AC-020 | Unauthenticated profile access | Given an unauthenticated traveler, when preferred-currency profile settings are accessed, then access is denied until authentication is completed. |
| AC-021 | Whole-number conversion | Given a converted value that is a whole number, then decimal places are hidden. |
| AC-022 | Non-whole conversion | Given a converted value with decimals, then the value is displayed as returned without application-side rounding. |
| AC-023 | Search response time | Given 100 representative search and filter requests, at least 95 requests shall complete within 2 seconds. |
| AC-024 | Chrome compatibility | The positive and negative scenarios shall pass in Chrome. |
| AC-025 | WCAG 2.2 AA | Automated and manual WCAG 2.2 Level AA testing shall verify the applicable interface controls and states. |

## Unresolved Questions

| ID | Question | Current Impact | Required Resolution |
|---|---|---|---|
| UQ-001 | What is the exact internal exchange-rate service, endpoint, and integration contract? | Blocks implementation details for FR-034 and FR-048. | Internal service owner/team shall provide service details. |
| UQ-002 | What is the original/base currency of accommodation prices? | Blocks verification of source-to-preferred-currency conversion. | Product, finance, or architecture shall confirm source currency. |
| UQ-003 | What are the exchange-rate request fields, response fields, and conversion formula? | Blocks deterministic implementation and testing of currency conversion. | Internal service owner/team shall provide the API contract. |
| UQ-004 | What exact event or boundary ends a search session for exchange-rate caching? | Blocks precise verification of FR-043. | Product and architecture shall define the search-session boundary. |
| UQ-005 | What exact profile-control label, layout, and Save interaction shall be used? | Blocks final UI acceptance-test details. | UX and product teams shall approve the design. |
| UQ-006 | Which Chrome versions are supported? | Blocks an exact browser compatibility test matrix. | QA or infrastructure shall identify approved Chrome versions. |
| UQ-007 | Which devices and operating systems, in addition to Chrome, are required for testing and support? | Blocks the full compatibility matrix. | Product and UX shall confirm supported platforms. |
| UQ-008 | What exact wording is approved for No results, unsupported-currency, currency-source-unavailable, and exchange-rate-unavailable messages? | Blocks final UI copy approval. | UX/content team shall approve the copy. |
| UQ-009 | What decimal separator and grouping format shall be used when displaying converted values? | Blocks exact visual acceptance-test formatting. | Product or finance shall confirm display formatting. |
| UQ-010 | What exact locale-to-currency mapping method shall be used? | Blocks deterministic implementation of BR-007. | Product or architecture shall provide the mapping rule. |

