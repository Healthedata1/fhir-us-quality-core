{:toc}

{: #us-quality-core-implementation-guide}

{% include disclaimer.md %}

### Summary
{: #summary}

The US Quality Core Implementation Guide defines FHIR profiles for implementing [United States Core Data for Interoperability Plus Quality (USCDI+ Quality)](https://uscdiplus.healthit.gov/uscdiplus?id=uscdi_record&table=x_g_sshh_uscdi_domain&sys_id=7ddf78228745b95098e5edb90cbb3525&view=sp). The profiles derive from [US Core](https://hl7.org/fhir/us/core/STU9/) profiles or, where no US Core profile exists, from the base [FHIR version R4](http://hl7.org/fhir/R4/index.html) resources. They create common, consistent data models for quality improvement and related use cases in the US Realm, and enable interoperable representation and exchange of data used for quality measurement, quality reporting, and clinical decision support (CDS), including digital quality measures (dQMs), electronic clinical quality measures (eCQMs), and CDS artifacts.

US Quality Core also defines search capabilities for retrieval of patient-level quality data. This patient-level retrieval complements the population-level data exchange defined in the [FHIR Bulk Data Access](https://hl7.org/fhir/uv/bulkdata/) Implementation Guide and the data and measure report exchange defined in the [Data Exchange for Quality Measures (DEQM)](https://hl7.org/fhir/us/davinci-deqm/) Implementation Guide. Together they provide the foundation for exchanging data to support digital quality measurement and reporting.

### Background

This guide reflects a coordinated federal effort to enable standardized FHIR-based exchange of data for digital quality measurement and reporting. [The Office of the National Coordinator for Health Information Technology (ONC)](http://www.healthit.gov/newsroom/about-onc) has established the [USCDI+ Quality data element list](https://uscdiplus.healthit.gov/uscdiplus?id=uscdi_record&table=x_g_sshh_uscdi_domain&sys_id=7ddf78228745b95098e5edb90cbb3525&view=sp) as a common, reusable foundation that can support quality measurement across programs and settings over time, with a transparent process for proposing and considering additional data elements in future versions. This guide specifies how to represent and exchange the USCDI+ Quality data elements as needed to support digital quality measurement and reporting programs, including [electronic clinical quality measures (eCQMs)](https://ecqi.healthit.gov/glossary/electronic-clinical-quality-measure-ecqm) used in certain CMS quality reporting programs, as well as providing guidance on additional data elements used in other quality reporting programs. For more detail on USCDI+ Quality and its scope, see the [USCDI+ Quality](uscdiquality.html) page in this guide.

This guide is part of the larger FHIR-based quality improvement ecosystem and quality measurement standards landscape described in the Background section of the [Quality Measure Implementation Guide](https://hl7.org/fhir/us/cqfmeasures/). The following diagram shows where US Quality Core fits in that landscape.

{% include img-landscape.html img="QM-standards-landscape.png" caption="US Quality Core provides the data model in the quality measurement standards landscape, building on US Core, USCDI, and USCDI+ Quality." %}

US Quality Core descends from [Quality Improvement Core (QI-Core)](https://hl7.org/fhir/us/qicore/) and is aligned to [US Core](https://hl7.org/fhir/us/core/). For more information, see [Relationship with US Core and QI-Core](relationship-with-uscore-qicore.html).

### Scope

<span class="bg-success" markdown="1">The US Quality Core IG defines FHIR data models for the data used in quality measurement, quality reporting, and CDS, including dQMs, eCQMs, and CDS artifacts.</span> The scope of the data described in this guide is defined by the [USCDI+ Quality Data Element List](https://uscdiplus.healthit.gov/uscdiplus?id=uscdi_record&table=x_g_sshh_uscdi_domain&sys_id=7ddf78228745b95098e5edb90cbb3525&view=sp), which establishes a consistent baseline of harmonized data elements for a wide range of quality measurement use cases. The scope of this implementation guide is limited to the representation and exchange of data described in the USCDI+ Quality Data Element List and includes only those FHIR profiles, extensions, and constraints needed to represent and exchange data relevant to USCDI+ Quality.

<div class="bg-success" markdown="1">
This guide also defines search capabilities for retrieval of patient-level quality data using the FHIR RESTful Search API. Although most quality measurement workflows calculate measures at the population level using the transactions defined in the Bulk Data Access and DEQM Implementation Guides, the FHIR RESTful Search API provides a flexible and widely-adopted method for accessing patient-level quality-related data, such as for point-of-care CDS.
</div>

The following topics are outside the scope of this guide:
* How consumers of the quality data described in this guide calculate quality measures
* How to reference data elements in this guide within quality measures, including those represented using standards such as Clinical Quality Language (CQL)
* How to represent and exchange quality measurement reports using FHIR
* <span class="bg-success" markdown="1">How CDS artifacts reference or evaluate the data described in this guide</span>
* Specifics of quality program policy, such as who reports, when, and the "form and manner" of submission

### How to read this Guide
{: #contents}

This guide is divided into several pages, which are listed in the menu bar at the top of each page:

* [Home](index.html): Overview of US Quality Core, including background and scope
* [Conformance](conformance.html): Requirements for claiming conformance to this IG
    * [General Requirements](us-quality-core-general-requirements.html): Requirements common to all profiles used in this guide
    * [Must Support](must-support.html): Expectations for elements flagged as “Must Support” and “USCDI+ Quality”
    * [Security](security.html): General security requirements
* [Guidance](guidance.html): Implementation guidance for using US Quality Core profiles
    * [USCDI+ Quality](uscdiquality.html): Description of the relationship between USCDI+ Quality and US Quality Core, including profile mappings and conformance scope
    * [Relationship with US Core and QI-Core](relationship-with-uscore-qicore.html): Relationship of US Quality Core to US Core and QI-Core
    * [US Quality Core Negation](negation.html): Guidance on using US Quality Core negation profiles
    * [Provenance](provenance.html): Description of the use of Provenance in US Quality Core
* [FHIR Artifacts](fhir-artifacts.html): Computable artifacts and examples
    * [Capability Statements](capability-statements.html): Expected FHIR capabilities of the US Quality Core Servers and Clients
    * [Profiles](profiles.html): Profiles defined in or used by US Quality Core
    * [Extensions](extensions.html): Extensions defined as part of US Quality Core
    * [Terminology](terminology.html): US Quality Core ValueSets and Code Systems defined for the profiles
    * [Examples](examples.html): Examples used in this guide
* [Downloads](downloads.html): Downloadable artifacts
* [Change Log](changes.html): List of changes to this guide across versions

---

Primary Authors: Eric Haas, Yan Heras, Adam Holmes, Rob Scanlon, Eryn Yuasa
