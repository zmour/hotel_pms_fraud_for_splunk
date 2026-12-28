Hotel PMS Fraud & PCI Audit for Splunk (hotel_pms_fraud_for_splunk) 1.0.0

**Download:** [hotel_pms_fraud_for_splunk-1.1.0.tgz](https://github.com/zmour/hotel_pms_fraud_for_splunk/releases/latest)
Author: Ali Zemour - support: ali.zemour@gmail.com - License: Apache License 2.0

Detects insider fraud on hotel PMS data, documents PCI DSS v4.0 requirement 10
log reviews and discovers hotel logs automatically. Includes the Hospitality
data model. Works with any PMS normalized by the Hotel PMS Add-on for Splunk:
Oracle OPERA Cloud and OPERA 5 today; Mews, Cloudbeds, apaleo, protel, Shiji,
Infor HMS, Agilysys, Stayntouch, RMS planned; custom PMS mapped by you.
Install on search heads.

AUTOMATIC MODE (nothing to configure after installation)
- Every index is scanned for hotel logs at startup and every 4 hours (tstats on
  metadata only). The macro hospitality_index automatically uses the indexes
  holding PMS data normalized by an add-on (index=* before the first scan).
- Each user's usual working hours (30 days) and each rate code's usual price
  (60 days) are learned daily and at startup; D4 and D3B use them when the
  shift roster or the authorized rate codes are not filled.
- The 10 detections are enabled: they record findings in the KV store and in
  Triggered Alerts. Add your own alert actions; disable any detection in
  Settings > Searches, reports and alerts.
- Optional overrides: pin indexes in hospitality_index, fill
  hosp_shift_roster.csv / hosp_authorized_rate_codes.csv (they win over the
  learned values), tune the hosp_* macros.

CHOOSE YOUR PMS
- Dashboards: every page has a PMS menu (All PMS by default).
- Alerts: macro hosp_pms_scope (default pms_vendor=*). The page "PMS Selection"
  lists the supported/planned PMS, the data found per PMS and suggests a value,
  e.g. pms_vendor IN ("oracle_opera_cloud","oracle_opera5").
- Catalog of PMS keys: lookups/hosp_pms_catalog.csv

HOSPITALITY DATA MODEL (included)
Data model "Hospitality": Reservation, Folio_Transaction, Rate_Code,
User_Account, Report, Payment_Card_Access, Key_Access, Interface_Health.
Root constraint: `hospitality_dm_index` tag=hospitality (index=* by default). Page "Data Model Coverage" shows
field fill rates per PMS.

REQUIREMENTS
- TA-hotel-pms-for-splunk (Hotel PMS Add-on for Splunk) or any source mapped to the
  Hospitality fields, including pms_vendor
- Fields used: property_code, reservation_id, user, workstation, hotel_action,
  object_category, sensitive, amount, payment_method, card_token_last4,
  rate_code, rate_amount, authorization_id, target_user, description

DETECTIONS (Settings > Searches, reports and alerts; enabled by default)
D1  Refund to a card different from the original payment (hourly, 7 days)
D2  Paid stay converted to points then refunded (hourly, 8 days)
D3  Rate code mostly used by its creator (daily, 30 days)
D3B Rate below the configured or learned floor without authorization (hourly)
D4  Sensitive PMS action outside the user's shift or usual hours (hourly)
D4B Same PMS user on several workstations at once (hourly)
D5  Abnormal comps / no-show cancellations / room moves / early departures (daily, 30-day peer baseline)
D6  Spike of payment card number views (daily, 30-day peer baseline)
D7  Mass export of PMS reports (hourly)
D8  PMS privilege change shortly after a password reset (hourly)
Each detection keeps pms_vendor, writes to the KV store collection
hosp_detections (used by the dashboards) and raises an alert suppressed for 7 days per finding. Add your
own alert actions (email, ServiceNow, Enterprise Security notable...).

TUNING
Thresholds are macros (hosp_d*_risk, hosp_d3_creator_share_pct, hosp_d5_z...).
Lookups to fill with your data:
- hosp_shift_roster.csv: user, property_code, shift_start, shift_end (HH:MM,
  search head timezone; overnight shifts supported) - used by D4
- hosp_authorized_rate_codes.csv: property_code, rate_code, floor_amount, owner - used by D3B
- hosp_properties.csv: hotel reference data

DASHBOARDS
Overview, PMS Selection, Data Sources, Night Audit Exception Review, PMS User
Risk Profile, Rate Code Governance, PCI DSS 10 - PMS Log Review Evidence, Data
Model Coverage (review evidence comes from _audit and
needs a role allowed to search _audit).

LIMITATIONS
Detection results depend on the event mapping of the PMS add-on. On OPERA
Cloud, card-number views, report exports and privilege changes are not
documented as OHIP business events: D6, D7 and D8 may stay empty.

AUTOMATIC DATA SOURCE DISCOVERY
The "Data Sources" page and the daily saved search "Hotel PMS - Data source
discovery" (enabled, 04:41) scan index metadata with tstats (no raw event
search) and match sourcetypes and sources against lookups/hosp_source_signatures.csv:
OPERA, OHIP, Fidelio, IFC8/FIAS, Simphony/MICROS, Mews, Cloudbeds, apaleo,
protel, Stayntouch, Infor HMS, RMS, SALTO, ASSA ABLOY Vostio/Visionline,
dormakaba/Saflok, Onity, SynXis, SiteMinder, Agilysys, Shift4, Nomadix.
Each source gets a status: Ready, "Add the index to the hospitality_index
macro", "Collect with <add-on> to normalize" or "Detected - no add-on yet".
The page also suggests a definition for the hospitality_index macro.
Add rows (wildcards allowed) to the signatures lookup for custom sourcetypes.
Snapshot stored in the KV store collection hosp_discovered_sources.

## License

Apache-2.0. Bundled libraries keep their own license.
