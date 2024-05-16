The purpose of this fork of the CDS Hooks Sandbox is to provide a staging environment for testing and enhancement.

The deployment of this sandbox is available at the following URL: https://cdshooks-sandbox.org

The current roadmap entails the following updates/enhancements:

* Add support for the order-sign hook (DONE)
* Add recommendation 10 from the [2022 CDC Clinical Practice Guideline for Prescribing Opioids Implementation Guide](https://build.fhir.org/ig/cqframework/opioid-cds-r4/) (DONE)
* Enhance UI components and UX 
  * Include patient selector (DONE)
  * Provide pre-built scenarios for users to play with (DONE)
    * Provide a query selector for service selection (IN-PROGRESS)
  * Provide a more seamless user experience by removing the tabs and having each enabled hook run during the corresponding event (IN-PROGRESS)
  * Add additional CDS services into the default CDS Hooks server (IN-PROGRESS)
* Transition current services (patient-greeting and cos-price-check) into FHIR (using CQL as logic and FHIR resources)
  * There is a rough version of each currently available, but additional enhancements are needed

Future Roadmap

* Add additional recommendations from the 2022 CDC Clinical Practice Guideline for Prescribing Opioids Implementation Guide
  * Next up are recommendations 7, 11, and 12
* Better enable users to construct custom scenarios
  * Enable users to easily create and load FHIR resources to a FHIR endpoint
* Update the UI components to use Bootstrap
  * Current Terra components have limitations
* Update the dependencies and address security vulnerabilities 
  * Current audit is in progress



