# OneRx — All your prescriptions. One place.

**HL7 Break the Code | Fall 2026 credential | Frederick Frimpong**

OneRx is a patient-facing SMART on FHIR R4 educational prototype for reviewing prescriptions, screening and simulating a pharmacy-to-pharmacy transfer, and sharing a limited synthetic medication snapshot via SMART Health Links (SHL).

**Training only:** use synthetic sandbox records. No actual pharmacy is contacted, no prescription is transferred or dispensed, and OneRx does not write to the FHIR server.

## Launch instructions for reviewers

1. Open **[OneRx](https://frimasam.github.io/FHIR13/)**. The expected initial screen is the OneRx heading and a **Sign in** link. A [health check](https://frimasam.github.io/FHIR13/health.html) checks static hosting only.
2. Click **Sign in** (or open [launch.html](https://frimasam.github.io/FHIR13/launch.html)). This uses the SMART Health IT R4 patient-standalone simulation sandbox. The default sandbox issuer is configured by the app; no separate EHR launcher, manual client registration, client secret, or configuration entry is needed for this default demo.
3. Follow the sandbox's synthetic patient selection/sign-in and authorization prompts. Authorize the requested read access if prompted. The browser returns to **https://frimasam.github.io/FHIR13/index.html**. A successful launch displays Patient Information, prescription counts, allergy information, and expandable prescription cards. Counts depend on the selected sandbox record.
4. Search for a medicine or filter by status and controlled classification. Expand a prescription to see dose, directions, quantity, authorized refills, prescription status/date, prescriber, pharmacy, and safety-screening details where recorded.
5. For the fictional transfer, select **Active** and **No — noncontrolled**; open a prescription with an enabled demo request button. Choose two distinct fictional pharmacies; create the demo request, simulate receipt, acknowledge all three fictional review checks, simulate acceptance, processing, and completion. Expand the FHIR R4 Task example and session history. No real pharmacy is contacted.
6. For the optional patient-sharing feature, go to **SMART Health Link**. Select up to 10 reviewed product/status pairs (or use the active noncontrolled selection control), inspect the preview, acknowledge synthetic-data-only sharing, and click **Create demo health link**. Open the demo viewer and verify the selected products and statuses under the fictional subject. Do not post the generated QR code/complete URL, use the viewer's **Save to FHIR** option, or share real data.
7. Sign out. Local demo requests and the displayed link are cleared on sign-out; this does not revoke a previously shared link.

If no enabled transfer candidate is displayed, launch with another synthetic patient or select a different active reviewed noncontrolled prescription. If sign-in or the external viewer is unavailable, retry the sandbox or demo service; do not use an unauthenticated FHIR endpoint as a substitute.

**Public configuration:** patient standalone; SMART R4 issuer constructed as `https://launch.smarthealthit.org/v/r4/sim/<base64url launchOptions>/fhir`; client ID `my_web_app`; redirect `index.html` (the absolute GitHub Pages URL above). See actual [launch.html lines 17–48](https://github.com/frimasam/FHIR13/blob/onerx-development/launch.html#L17-L48).

**Source:** [onerx-development branch](https://github.com/frimasam/FHIR13/tree/onerx-development). The deployed and recorded versions should match this source. The project is static HTML/JavaScript; no local package installation is required for the hosted demo.

## Requirement 1 — Working app and clear purpose

OneRx is intended for patients who need an organized view of their prescriptions and a way to understand a potential pharmacy transfer. The starter app displayed a general clinical summary. OneRx extends that foundation with prescription cards, status counts and search, prescriber and pharmacy detail resolution, controlled-medication screening, a guarded fictional transfer workflow, and selective synthetic medication sharing. The transfer simulation tracks states through a local FHIR R4 Task proposal; it never sends a pharmacy transaction.

## Requirement 2 — FHIR data retrieval and use

The SMART Health IT R4 sandbox provides authorized patient-context data. In [index.html, lines 1147–1206](https://github.com/frimasam/FHIR13/blob/onerx-development/index.html#L1147-L1206), `loadSummary(client)` obtains `client.patient.id` and uses `client.patient.read()` for Patient. The `search(client, type, patientId)` helper executes a resource search of the form:

```text
GET MedicationRequest?patient=<authorized-patient-id>&_count=100
GET AllergyIntolerance?patient=<authorized-patient-id>&_count=100
GET Condition?patient=<authorized-patient-id>&_count=100
GET Immunization?patient=<authorized-patient-id>&_count=100
GET Observation?patient=<authorized-patient-id>&_count=100
```

The FHIR client uses the authorized context; `pageLimit: 0` and `flat: true` ask the client to follow pages and return resource arrays. The code verifies resource types and handles search failures rather than treating failures as empty data.

| Resource | Information and use |
|---|---|
| Patient | Name, gender, birth date, age, phone, address; authorized patient context. |
| MedicationRequest | medication[x], status, intent, dosageInstruction, dispenseRequest, requester, authoredOn; medication cards, dashboard counts and initial transfer screening. |
| Practitioner / PractitionerRole | Prescriber reference, name and supported reference resolution. |
| Organization | Designated pharmacy via dispenseRequest.performer; name, contact and address when resolvable. |
| AllergyIntolerance | Returned allergy records; absent results are not confirmation of no allergies. |
| Condition, Immunization, Observation | Secondary patient clinical sections. |
| Task | Illustrative browser-local proposal referencing the prescription and patient (not retrieved or written to FHIR). |
| Bundle, Composition, Patient, Organization, MedicationRequest | Newly constructed fictional FHIR document for SHL, not the original source record or a complete IPS. |

See [contact resolution](https://github.com/frimasam/FHIR13/blob/onerx-development/index.html#L998-L1146), [prescription rendering](https://github.com/frimasam/FHIR13/blob/onerx-development/index.html#L1247), and [classification](https://github.com/frimasam/FHIR13/blob/onerx-development/index.html#L562-L610). Supported relative contacts are read only if available and permitted; missing or denied references remain unavailable. No added Medication.read scope or external Medication reference fetch is used.

## Requirement 3 — SMART workflow and settings

**SDK:** fhirclient 3.0.1, loaded by launch.html and index.html. This is a browser-based patient-standalone public client, not an EHR launch.

| Mandatory component | Actual OneRx configuration and explanation |
|---|---|
| Launch type | Patient standalone. The patient opens the hosted app and clicks Sign in; launchOptions starts with 3 and AUTO in the sandbox configuration. The sandbox prompts for a synthetic patient; no EHR-provided launch ID is required. |
| FHIR server base URL (iss) | `sandboxIss` is built from `https://launch.smarthealthit.org/v/r4/sim/` + URL-safe base64-encoded launchOptions + `/fhir`. The SDK uses SMART discovery at the FHIR base's `/.well-known/smart-configuration` to locate authorization and token endpoints (SDK-managed; these endpoints are not hard-coded in OneRx). |
| Client ID | `my_web_app`, a public sandbox client identifier; it identifies this application and is neither a client secret nor an access token. |
| Scopes | See the scope table below. All application data scopes are patient read scopes; no writes requested. Requested permissions are not necessarily granted permissions; the sandbox/authorization server determines what the token allows. |
| Redirect URI | `index.html` resolves to `https://frimasam.github.io/FHIR13/index.html`. It is the callback to which the authorization server returns the browser and must match the allowed redirect configuration for the client. |
| Starting authorization | `FHIR.oauth2.authorize({clientId, scope, redirectUri, iss})` in launch.html, lines 35–45, initiates the SDK-managed OAuth authorization-code flow and redirects to the authorization server. |
| Completing authorization | `FHIR.oauth2.ready().then(loadSummary).then(showSummary)` in index.html, lines 922–927, processes the return and SDK-managed code/token exchange, then provides an authorized client to the app. The SDK attaches the access token to FHIR requests. |

### Exact requested scopes

| Scope | Reason |
|---|---|
| `launch/patient` | Requests patient context from the standalone sandbox. |
| `openid` | Requests OpenID Connect identity functionality. |
| `fhirUser` | Requests the FHIR user identity reference when supported/granted; identity is not the patient context. |
| `patient/Patient.read` | Read the authorized patient demographics. |
| `patient/AllergyIntolerance.read` | Read patient allergy information. |
| `patient/Condition.read` | Read patient conditions. |
| `patient/MedicationRequest.read` | Read patient prescriptions, the core workflow input. |
| `patient/Immunization.read` | Read immunization records. |
| `patient/Observation.read` | Read observation results. |

The authorization server redirects the browser back with an authorization code. The SDK completes the token request, provides the access token and patient context, and handles authorized HTTP requests. The code is a short-lived exchange credential, not the token or the patient ID. The token authorizes calls within the scopes granted; `client.patient.id` identifies the patient whose records are requested. OneRx delegates protocol details to the SDK, rather than manually exposing tokens or implementing an OAuth exchange. No client secret is committed. The source does not independently demonstrate PKCE metadata or token scopes; those details depend on the SDK/server exchange and should not be claimed as separately verified.

Show actual [launch.html lines 17–48](https://github.com/frimasam/FHIR13/blob/onerx-development/launch.html#L17-L48), [index.html lines 922–927](https://github.com/frimasam/FHIR13/blob/onerx-development/index.html#L922-L927), and [index.html lines 1147–1206](https://github.com/frimasam/FHIR13/blob/onerx-development/index.html#L1147-L1206) during the recorded demonstration. Never display authorization codes, access/ID tokens, passwords or browser session storage.

## Requirement 4 — Accurate and understandable information

Prescription cards distinguish active/completed/other statuses and show medicine name, dosage instructions, quantities, authorized refills and linked details as recorded. Missing values are identified as not recorded or unavailable; an empty allergy result is not equivalent to no known allergies. Authorized refills are not remaining refills. A listed strength does not establish a dose.

The local reviewed RxNorm lookup is a limited 25-product U.S. demo map. OneRx displays **Yes**, **No** or **Unknown** for controlled classification; the RxNorm product code is not itself a controlled-substance flag. All controlled (CII–CV) and unverified products are blocked under OneRx's design policy. Non-active, invalid or duplicate requests are also restricted. This is preliminary screening, not verification of a real prescription's validity, dispensing rights, applicable law or pharmacy eligibility.

## Requirement 5 — Responsible development

- Synthetic SMART R4 sandbox patients only. OneRx is a training prototype, not a clinical or production application.
- Authorization uses the SDK and read-only requested scopes. The source contains public configuration values, not a client secret or real access token; session data are not included in the repository or submission. Sign-out clears browser session storage and local demo state. Do not show credentials, tokens or full URLs containing secrets in recording or screenshots.
- A public SHL service receives ciphertext for newly generated synthetic snapshots, not SMART credentials or original FHIR records. A full link or QR code contains a decryption key, so it must be obscured in public video and never published.
- The reviewed map is limited and requires ongoing terminology review; live source counts and available details may vary. No real pharmacy communication, actual transfer, FHIR write, durable workflow state, verified remaining refills, production access controls or formal validation is implemented.
- A 15-minute SHL viewer expiration hint is not independently verified server-side expiration. Clearing the local link display does not revoke earlier copies.

## Requirement 6 — Kill the Clipboard (applicable)

OneRx is patient-facing and supports a SMART Health Link workflow, so demonstrate this requirement in the same recording as Requirements 1–5.

The user selects reviewed products/statuses and previews a new synthetic FHIR document. A fictional subject and author are created with fresh IDs, with selected medication product codes and recorded statuses only. Original patient identifiers, dates, notes, dosage instructions, prescriber and pharmacy details are not copied. The linked data are not a complete IPS or an executable prescription.

The browser uses a fresh random 256-bit key and AES-GCM to encrypt the FHIR document as compact JWE; the public demonstration service hosts ciphertext. The SHL URL/QR carries retrieval location and decryption key, allowing the receiving viewer to retrieve and decrypt the document. Show the recipient's actual medication rows while protecting the link and QR. Sharing structured information can reduce repetitive transcription or medication-list re-entry; this prototype demonstrates the pathway, not measured real-world reduction or automatic EHR import. Future improvements include consent governance, complete validated data, secure production hosting, verified expiry/revocation, and integration into recipient workflows.

## Testing and version

As of 25 December 2026, the retrieved development-branch index.html (Git blob `52b48f2010fa498af6a87106c612ddb6004545c4`) passed **60 local regression test groups** using a mocked DOM, SMART and SHL API with independent encryption/decryption testing. User-provided browser evidence shows successful SMART sandbox login, dashboard and filtering, transfer simulation completion, encrypted demo link creation and successful receiving-viewer display of three synthetic medication products. These tests are not a formal FHIR or security certification.

The supplied standalone harness can be stored alongside the app and run with Node.js 20+:

```bash
node OneRx_regression_tests.cjs index.html
```

The observed total prescription count across sandbox sessions changed from 51 to 48 and active from 16 to 13; cause was not established. Eight records remained unknown after map expansion. Do not attribute changing counts to simulated transfer or equate missing source fields with absence.

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/STU2/app-launch.html)
- [HL7 FHIR R4 MedicationRequest](https://hl7.org/fhir/R4/medicationrequest.html)
- [HL7 FHIR R4 Task](https://hl7.org/fhir/R4/task.html)
- [HL7 FHIR R4 Bundle](https://hl7.org/fhir/R4/bundle.html)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [DailyMed](https://dailymed.nlm.nih.gov/dailymed/) (product-specific labels linked from the reviewed map)
