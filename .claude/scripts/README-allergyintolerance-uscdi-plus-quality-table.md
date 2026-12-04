<table class="grid">
  <thead>
    <tr>
      <th>FHIR Element</th>
      <th>US Core</th>
      <th>Add'l USCDI+Q</th>
      <th>Definition</th>
      <th>USCDI+Q Data Element(s)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>AllergyIntolerance.clinicalStatus</code></td>
      <td>Must Support</td>
      <td></td>
      <td>active | inactive | resolved</td>
      <td>Clinical Status</td>
    </tr>
    <tr>
      <td><code>AllergyIntolerance.verificationStatus</code></td>
      <td>Must Support</td>
      <td></td>
      <td>unconfirmed | confirmed | refuted | entered-in-error</td>
      <td>Verification Status</td>
    </tr>
    <tr style="background-color:#e8f1fb">
      <td><code>AllergyIntolerance.criticality</code></td>
      <td></td>
      <td>&#10003;</td>
      <td>Estimate of the potential clinical harm of a future reaction</td>
      <td>Criticality</td>
    </tr>
    <tr>
      <td><code>AllergyIntolerance.code</code></td>
      <td>Mandatory</td>
      <td></td>
      <td>Code identifying the allergy or intolerance</td>
      <td>Substance (Medication), Substance (Drug Class), Substance (Non-Medication)</td>
    </tr>
    <tr>
      <td><code>AllergyIntolerance.patient</code></td>
      <td>Mandatory</td>
      <td></td>
      <td>Who the sensitivity is for</td>
      <td></td>
    </tr>
    <tr style="background-color:#e8f1fb">
      <td><code>AllergyIntolerance.onset[x]</code></td>
      <td></td>
      <td>&#10003;</td>
      <td>When the allergy or intolerance was identified</td>
      <td>Onset Date</td>
    </tr>
    <tr style="background-color:#e8f1fb">
      <td><code>AllergyIntolerance.recordedDate</code></td>
      <td></td>
      <td>&#10003;</td>
      <td>Date first version of the record was created</td>
      <td></td>
    </tr>
    <tr>
      <td><code>AllergyIntolerance.reaction</code></td>
      <td>Must Support</td>
      <td></td>
      <td>Adverse reaction events linked to exposure to the substance</td>
      <td></td>
    </tr>
    <tr>
      <td><code>AllergyIntolerance.reaction.manifestation</code></td>
      <td>Must Support</td>
      <td></td>
      <td>Clinical symptoms or signs associated with the event</td>
      <td>Reaction</td>
    </tr>
    <tr style="background-color:#e8f1fb">
      <td><code>AllergyIntolerance.reaction.severity</code></td>
      <td></td>
      <td>&#10003;</td>
      <td>mild | moderate | severe (of the event as a whole)</td>
      <td>Reaction Severity</td>
    </tr>
  </tbody>
</table>
