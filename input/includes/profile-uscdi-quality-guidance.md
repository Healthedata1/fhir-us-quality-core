{% comment %}
Parameters:
  profile: profile id, e.g. "us-quality-core-allergyintolerance"
  qplus:   optional; when "true", renders the generated
           input/includes/<profile>-qplus-table.html (from .claude/scripts/gen_qplus_tables.py)
           in place of the USCDI+ Quality Elements table
{% endcomment %}
{% assign profile_notes = site.data.generated.profile_notes[include.profile] %}

{% if include.qplus == "true" %}
### USCDI+ Data Quality Elements

The table below serves two audiences:

- **Measure developers** use US Quality Core profiles as the data model for quality measures, and use the USCDI+ Quality v2 mappings to specify data consistently.
- **Data exchange partners** use the profiles to define the data exchanged for quality measures.

**Legend:**

- **FHIR Element**: the profile element.
- **Definition**: the element definition.
- **USCDI+Q Data Element(s)**: the USCDI+ Quality v2 data elements the element maps to. These are the elements US Quality Core flags as "(USCDI+ Quality)". The mappings and US Quality Core flags are informative.
- **Add'l USCDI+Q** (shaded rows): flagged elements not already required by US Core. Systems support these elements when the measures they implement use them.
- **US Core**: whether US Core requires the element (Mandatory, Must Support, or Additional USCDI). These elements are already exchanged by systems certified to ONC (g)(10).

See [Must Support](must-support.html) and the formal profile definition below for conformance details.

{% include {{ include.profile }}-qplus-table.html %}
{% elsif profile_notes %}
### USCDI+ Quality Element Support Expectations

Systems are expected to support this profile as part of implementing USCDI+ Quality V2 in FHIR and meeting the conformance requirements of this guide.

The following elements are specifically relevant to USCDI+ Quality V2 data classes and elements. Systems are expected to support these elements as applicable to their role in US Quality Core data exchange. See the [Must Support](must-support.html) section of this guide for more information. These elements are flagged as (USCDI+ Quality) in the formal profile views.

**USCDI+ Quality Elements:**

{: .table-bordered .usqc-generated-table .usqc-profile-uscdi-quality-elements}
| Profile element | Description | USCDI+ Quality Data Element(s) |
|---|---|---|
{% for element in profile_notes.uscdiQualityElements -%}
{%- assign element_path = element.path | replace: "|", "&#124;" -%}
{%- assign element_short = element.short | replace: "|", "&#124;" -%}
{%- capture data_elements -%}{%- for item in element.dataElements -%}{%- assign data_class = item.class | replace: "|", "&#124;" -%}{%- assign data_name = item.name | replace: "|", "&#124;" -%}[{{ data_class }}: {{ data_name }}]({{ item.path }}){%- unless forloop.last %}, {% endunless -%}{%- endfor -%}{%- endcapture -%}
| `{{ element_path }}` | {{ element_short }} | {{ data_elements | strip }} |
{% endfor %}
{% endif %}
