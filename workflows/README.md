# WardWatch — protected fictional workflow demonstration

**Simulation only, not for clinical use.** No real patient health or identifying data, clinical measurements, clinical risk inference, diagnosis, treatment, triage, or actual alerts. Scenario labels are fixed in code and fictional. The deterministic summary is not an LLM. Every notification is a draft marked SIMULATED_ONLY, with no outbound delivery node.

## Import/setup

- Import the two inactive n8n workflows. Configure a dedicated NEW isolated Google Sheets workbook. Never connect a real patient, production CRM, or EHR workbook.
- Create tab Cases with exactly these headers in row 1:

`caseId,observationId,ward,observedAt,scenarioLabel,labelSource,queueStatus,reviewed,notificationStatus,summary,summarySource,acknowledgedAt,reviewedAt,receivedAt,notificationDraft`

- Preallocate eight rows, one for each matching case ID SIM-001 … SIM-008 and observation ID OBS-001 … OBS-008. In each row set queueStatus to NOT_RECEIVED. Leave other fields empty.
- Create Audit with headers `eventId,caseId,action,at,detail`. Optionally create a read-only Outbox sheet with first-row headers `caseId,notificationStatus,notificationDraft`, and filter Cases columns A/I/O by queueStatus other than NOT_RECEIVED.
- Assign the Google Sheets OAuth credential on each Sheets node; use workbook ID from the newly created isolated sheet only.
- Create independent HTTP Header Auth credentials for protected owner POST (header X-WardWatch-Owner-Key) and dashboard GET (X-WardWatch-Dashboard-Key). Use strong independently generated secrets. Never place either key in public assets or URLs. Configure exact private dashboard origin.
- Only after verifying authentication and safe inputs, activate these two workflows to use protected production endpoints. Do not enable live notifications or clinical systems.

## Test interactions (fictional and sequential)

Protected POST path `wardwatch-simulation-intake` accepts exactly three fields:
`{"mode":"SIMULATION_ONLY","action":"intake","caseId":"SIM-001"}`.
Owner can acknowledge with action `acknowledge` and review with action `review`, after acknowledgement. Replaying intake is rejected, malformed and unknown inputs are rejected. No supplied raw extra data is persisted. Records have predefined keys, so repeat sequential intake never creates additional case rows. Audit records actions separately; Sheets is a demonstration datastore, not a transactional clinical system and this is not designed for simultaneous production updates.

Protected GET `wardwatch-simulation-dashboard` returns only fixed fictional case labels, administrative status and allowlisted audit records, with no sent messages, user credentials or clinical advice. The public portfolio must use disconnected fictional data only.

The existing isolated prototype was actually connected to Google Sheets and tested with protected HTTP requests. Test scripts remain private and are not in this package.

## Actual integration test results

Both protected endpoints rejected missing and wrong credentials (403), valid snapshot returned 200, private CORS preflight 204. Eight intakes returned 201; four invalid/duplicate/transition requests returned 400/409; three acknowledgements and one review returned 200. Independent Google Sheets read confirmed exactly 8 case rows, 16 audit events and 8 simulated-only draft rows. Final read-only snapshot verified 5 pending, 2 acknowledged, 1 reviewed, 2 incomplete scenarios, 4 rejected inputs. No outbound delivery took place.
