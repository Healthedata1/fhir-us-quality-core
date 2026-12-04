{% comment %}
Parameters:
  profile: profile id, e.g. "us-quality-core-allergyintolerance"
  qplus:   optional; when "true", renders the exploratory "Searches Relevant to USCDI+ Quality
           Data Access" table (search, US Core expectation, rationale) in place of the
           numbered list of mandatory searches. Data: site.data.generated.profile_notes[profile].search
{% endcomment %}
{% assign profile_notes = site.data.generated.profile_notes[include.profile] %}
{% assign search = profile_notes.search %}
{% assign required_searches = search.requiredSearches %}

{% if include.qplus == "true" %}
{% if required_searches.size > 0 %}
### Searches Relevant to USCDI+ Quality Data Access

US Quality Core adds search requirements when retrieval support is needed for quality workflows. This includes searches for resources without a corresponding US Core profile, such as filters needed to retrieve or distinguish negated or status-sensitive records such as status or do-not-perform, and code-oriented filters such as code or type when they support quality retrieval pattern. The table below lists FHIR RESTful API searches identified by US Quality Core as directly relevant to USCDI+ Quality data access. See the [US Core FHIR RESTful Search API Requirements]({{ site.data.fhir.ver.uscore }}/general-requirements.html#fhir-restful-search-api-requirements) for detailed information on requirements by search parameter type.

**Legend:**

- **Search**: the search parameter, or the combination of search parameters joined by "+".
- **US Core**: the conformance expectation (SHALL or SHOULD) the [US Core Server CapabilityStatement]({{ site.data.fhir.ver.uscore }}/CapabilityStatement-us-core-server.html#Server_{{ search.resource | escape }}) sets for the same search. A dash (-) means US Core does not define the search.
- **Rationale for Inclusion**: why US Quality Core identifies the search as relevant to USCDI+ Quality data access.

<table class="grid qplus-search">
  <caption class="assistive-text">{{ profile_notes.title | escape }}: searches relevant to USCDI+ Quality data access</caption>
  <thead>
    <tr>
      <th scope="col">Search</th>
      <th scope="col">US Core</th>
      <th scope="col">Rationale for Inclusion</th>
    </tr>
  </thead>
  <tbody>
{%- for requirement in required_searches %}
    <tr>
      {%- comment %} Parameter names from the request query string, e.g. "patient", "patient + category" {% endcomment %}
      {%- assign query_pairs = requirement.request | split: "?" | last | split: "&" %}
      <th scope="row">{% for pair in query_pairs %}<code>{{ pair | split: "=" | first | escape }}</code>{% unless forloop.last %} + {% endunless %}{% endfor %}</th>
      <td>{% if requirement.usCoreExpectation %}{{ requirement.usCoreExpectation }}{% else %}<span aria-hidden="true">-</span><span class="assistive-text">Not defined in US Core</span>{% endif %}</td>
      <td>{{ requirement.rationale | escape }}</td>
    </tr>
{%- endfor %}
  </tbody>
</table>

{% endif %}
{% elsif search %}
{% if required_searches.size > 0 %}
#### Mandatory US Quality Core Server Search Parameters

The searches below are the focused set identified by US Quality Core as needed to retrieve USCDI+ Quality data for quality measurement and reporting. See the [US Core FHIR RESTful Search API Requirements]({{ site.data.fhir.ver.uscore }}/general-requirements.html#fhir-restful-search-api-requirements) for detailed information on requirements by search parameter type.

{% if profile_notes.usCore %}
Because this profile derives directly or indirectly from US Core, servers **SHALL** also support all mandatory searches described in the [US Core Server CapabilityStatement requirements for `{{ search.resource }}`]({{ site.data.fhir.ver.uscore }}/CapabilityStatement-us-core-server.html#Server_{{ search.resource | escape }}). When possible, this guide reuses mandatory searches from US Core and notes them with the **EXISTING US CORE REQUIREMENT** flag. While US Quality Core may restate US Core requirements to highlight searches directly relevant to USCDI+ Quality data access, US Core requirements not restated here remain applicable.

{% endif %}

See the [US Quality Core Server CapabilityStatement](CapabilityStatement-us-quality-core-server.html#{{ search.capabilityStatementAnchor }}) for complete requirements for the underlying `{{ search.resource }}` resource and [Search Requirement Selection](us-quality-core-general-requirements.html#search-requirement-selection) for how this focused set was selected.

Servers supporting this profile **SHALL** support the following search parameters and search parameter combinations:

{% for requirement in required_searches %}
1. **SHALL** support {{ requirement.statement }}.{% if requirement.usCoreExpectation == "SHALL" %} **EXISTING US CORE REQUIREMENT**{% endif %}

{% for additional_requirement in requirement.additionalRequirements %}
    - {{ additional_requirement.text }}.
{% endfor %}

    `{{ requirement.request }}`

    **Example:**

    > `{{ requirement.example }}`

    **Implementation Notes:** Fetches a bundle of {{ profile_notes.title }} resources matching the specified search criteria. {{ requirement.searchGuidance }}

    **Rationale for inclusion:** {{ requirement.rationale }}

{% endfor %}

{% endif %}
{% endif %}
