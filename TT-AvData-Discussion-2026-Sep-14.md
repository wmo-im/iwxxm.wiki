# TT-AvData Meeting — 14 September 2026

## Details
14 September 2026, 13:00–14:42 UTC, Microsoft Teams

## Summary
The team agreed a new abbreviated heading (LQ) for exchanging quantitative volcanic ash concentration information over AFS, and reviewed two schematron bug fixes (nil-reason checks and a variable-wind-direction attribute typo) that are ready to publish as a new schematron version once Jan Korosi confirms them against IBL's validator — no schema or code table changes are required. The team also looked at the proposed Amendment 83 changes to the space weather advisory template and agreed to only take note for now, since the amendment hasn't been approved by ICAO's Air Navigation Commission. On follow-up from ICAO WG-MIE/14, Choy raised three items: per-package namespaces to reduce unnecessary version churn (still pending a technical solution/testing), a proposal to decouple the ICAO Annex 3 applicability date from IWXXM schema publication so implementers get a full year's lead time (going to the Meteorological Panel in 2027), and additional metadata that AMQP-based SWIM exchange may need for message filtering. Most of the meeting was spent on the early-stage, not-yet-official development of new AMOIS/AMFIS IWXXM packages, which will eventually supersede METAR/SPECI/TAF/TREND with higher-fidelity aerodrome information; the team is rethinking how "representativeness" of sensor data is expressed, and invited attendees to join the biweekly design discussions (next: Wednesday, 1300 UTC).

## Agenda
1. Follow-up items
   * Proposed changes to IWXXM 2025-2 ([PR #388](https://github.com/wmo-im/iwxxm/pull/388))
   * Proposed changes in Amendment 83 to ICAO Annex 3 / Amendment 1 to PANS-MET ([RA 2026_01](https://github.com/wmo-im/iwxxm/wiki/RA-2026_01))
2. Outcome of ICAO WG-MIE/14
3. Development of IWXXM packages for AMOIS and AMFIS

## Notes

### 1. Follow-up items

**IWXXM 2025-2 post-publication feedback ([PR #388](https://github.com/wmo-im/iwxxm/pull/388))**
- **New abbreviated heading for QVA over AFS ([#387](https://github.com/wmo-im/iwxxm/issues/387)):** Agreed to introduce a new abbreviated heading, **LQ**, for exchange of quantitative volcanic ash (QVA) concentration information over AFS, following a request that came out of the ICAO Met Panel WG-MIE meeting in May 2026. Choy noted this is somewhat inconsistent with the original intent that QVA be exchanged over SWIM/APIs rather than AFS, but raised no objection. Anna to review the PR in detail; conceptually agreed by all present.
- **Schematron rules not firing ([#385](https://github.com/wmo-im/iwxxm/issues/385)):** `IWXXM.nilReasonCheckLegacy` and `IWXXM.nilReasonCheck` were not firing due to an incorrect XPath test; Choy has corrected this and tested it.
- **Schematron rules referencing a non-existent attribute ([#384](https://github.com/wmo-im/iwxxm/issues/384)):** `METAR_SPECI.AerodromeSurfaceWind-2` and `Common.AerodromeSurfaceWindForecast-1` referenced `variableWindDirection` under an incorrect name (`variableDirection`), so the checks never ran. Choy corrected the attribute name and tested the fix.
- No underlying code tables need to change for any of these three fixes — they are schematron-only corrections, so once Jan Korosi (IBL) confirms them against IBL's online validator, Anna proposed publishing a new schematron file (keeping the existing filename so callers aren't affected, but incrementing the internal version number) without going through the full WMO approval procedure, since nothing in the schema itself is changing. A notice will go out on the AvData mailing list once published.

**Bhutan's abbreviated-heading request**
- Anna raised a letter received from Bhutan asking about setting up their abbreviated heading line (TTAAII). Discussion concluded the "TT" designator (UA, for AIREP-type messages) already exists; the "AAII" portion is a regional (ICAO APAC) allocation matter, not something WMO/TT-AvData needs to change. Choy will raise it with the vice-chair of APAC's Meteorological Information Exchange group to help Bhutan get an allocation.

**Variable wind in TREND — regulatory gap**
- Jan Korosi raised that ICAO Annex 3 doesn't allow variable wind direction to be reported in the TREND (2-hour trend forecast) section, but several NMHS's want to report it (e.g., coastal airports with strong but variable winds in thunderstorms). The IWXXM schema does technically allow it in the trend part (inconsistent with the METAR/SPECI trend table), which may itself be a documentation gap/typo rather than an intentional allowance.
- Discussion concluded that [WMO Doc 782](https://library.wmo.int/idurl/4/30224) — guidance material, not a regulatory document — cannot override ICAO Annex 3 SARPs. Action items:
  - Anna to raise the tech-template inconsistency with Annex 3 to Stéphanie Wigniolle (WMO Services Department.
  - Jan Korosi to raise the underlying request (allowing variable wind in TREND) with ICAO/WG-MIE as a possible future specification change.
  - Choy to bring the topic to the ICAO Met Panel/WG-MIE face-to-face meeting in November 2026.

**Amendment 83 to ICAO Annex 3 / Amendment 1 to PANS-MET ([RA 2026_01](https://github.com/wmo-im/iwxxm/wiki/RA-2026_01))**
- Choy's analysis of the proposed space weather advisory (SWXA) template changes found only one substantive element affected: "space weather effect" moves from allowing multiple values per advisory (multiplicity 0..*) to exactly one value per advisory (0..1), since ICAO now wants one advisory issued per effect. The current IWXXM schema (0..*) still validates such messages without error even though it isn't as precise a constraint as it could be. Other proposed changes (elements 7, 8, 9–12) require no schema changes.
- **Decision:** take note only for now — Amendment 83 has not yet been approved by ICAO's Air Navigation Commission (ANC). No IWXXM schema change is planned until (a) the amendment is approved and (b) the next scheduled IWXXM version, expected to align with the next Annex 3 amendment cycle around 2030.

### 2. Outcome of ICAO WG-MIE/14

- **Namespaces for individual packages:** Users have been frustrated that the single IWXXM namespace changes with every schema version even when the packages they actually use haven't changed. TT-AvData previously proposed exploring individual namespaces per package; Choy had committed to testing this but missed that commitment before this meeting, and will ask Jan Korosi to test it instead. Still pending a technical solution from TT-AvData.
- **Change control / applicability timing:** Choy revisited a proposal originally raised in TT-AvData discussions in 2023: currently, WMO's fast-track schema approval can only start once the associated ICAO Annex 3 requirement is approved, but the requirement becomes applicable the same November — leaving implementers with almost no lead time once the schema is finally published (schema approval alone takes ~5–6 months, and software updates take longer still). The proposal is to delay the *applicability* of new Annex 3 requirements by one year relative to their approval, so the published schema is available a full year before implementers must comply. This will be discussed at the ICAO Meteorological Panel meeting in 2027.
- **AMQP / SWIM operational metadata:** Discussion of what metadata AMQP-based SWIM message exchange needs beyond the IWXXM message content itself. Dirk explained two categories: transport-level metadata (e.g. message time-to-live) and application-level metadata (e.g. which airport/observation an item relates to, observation time) that lets consumers filter messages without parsing the full message body — building on earlier work under the EUROCONTROL/EUMETNET cooperation, which was also supported by IBL. Choy noted the current IWXXM schema design already anticipates some of this to help enable AMQP-side filtering.

### 3. Development of IWXXM packages for AMOIS and AMFIS

- AMOIS (Aerodrome Meteorological Observation Information Service) and AMFIS (Aerodrome Meteorological Forecast Information Service) are being developed to eventually supersede METAR/SPECI and TAF/TREND, providing higher-fidelity, more flexible aerodrome meteorological information.
- Unlike past IWXXM work (which follows an approved Annex 3 requirement), this is being developed from scratch alongside the relevant ICAO Met Panel groups, documented as a new (currently unofficial) IWXXM package used as a "playground" (referred to as "Team SX" in the meeting; no public repository link available yet). Not in the main WMO repository — Anna offered to set up a dedicated repository once the design is more mature.
- A biweekly design discussion has been running for some time; the team is currently working through how to represent the **relationship between "information representative of a certain coverage" and the contributing observations it's inferred from** — introducing OGC TSML and OGC OMS concepts. Traditionally, IWXXM/Annex 3 report weather representative of a defined area (e.g. an aerodrome or touchdown zone), even though the underlying measurement is taken elsewhere and inferred to that area. The new AMOIS approach is moving toward reporting sensor information at the sensor's actual measurement location/volume, leaving interpretation of representativeness to the end user or downstream system.
- Dirk noted a related, separate discussion within a smaller ICAO Met Panel/WG-MIE expert group about instead explicitly labelling which "area of interest" (e.g. touchdown zone) a sensor's reading is intended to represent, rather than leaving that inference entirely to the data consumer.
- Confirmed with Anna: these AMOIS/AMFIS information service descriptions will eventually feed into the WMO Manual on Codes (WMO No. 306), Vol. I.3, once formalized — targeted for around 2030, alongside the next major IWXXM version.
- In response to a chat question from JJ Biel-Goebel (Wisk): wind/temperature-aloft information could be supported (there is already a related request from Australia for remote-point data); gridded/raster data (e.g. radar) generally stays outside IWXXM's scope and continues to be handled by formats like NetCDF/GRIB on a regular grid, though IWXXM could act as a container for irregular data (e.g. along a flight path/guide path); one-minute real-time sensor data (e.g. ASOS-type) is expected to be supportable in the upcoming IWXXM version, whether as single readings or short time series.
- Choy invited interested attendees (JJ, Paul, Jan/Boris, Doug) to join the biweekly AMOIS/AMFIS design discussion; next session Wednesday 1300 UTC (recurring every two weeks).

## Action Items
- [ ] Anna Milan — finish reviewing PR #388 (LQ heading addition)
- [ ] Jan Korosi (IBL) — validate the two schematron fixes (issues #385, #384) using IBL's online validator and comment on PR #388
- [ ] Anna Milan — once confirmed, publish new schematron version (same filename, new internal version number) and notify the AvData mailing list
- [ ] Anna Milan — once confirmed, update the community page with LQ and notify the AvData mailing list
- [ ] Choy — contact APAC MIE group vice-chair regarding Bhutan's abbreviated heading allocation
- [ ] Anna Milan — raise the TREND/variable-wind tech-template inconsistency with Stéphanie Wigniolle
- [ ] Jan Korosi — raise variable-wind-in-TREND requirement with ICAO/WG-MIE
- [ ] Choy — bring variable-wind-in-TREND topic to the November 2026 ICAO Met Panel/WG-MIE face-to-face meeting
- [ ] Jan Korosi — test individual namespaces-per-package proposal
- [ ] Choy — send calendar invitations for the biweekly AMOIS/AMFIS design meetings to interested attendees

## Next Meetings
Not until necessary — the group agreed no further TT-AvData meeting is needed until new requirements or review items arise. A possible face-to-face meeting alongside the ICAO Met Panel meeting in Hong Kong, March 2027, was discussed but is unconfirmed (Anna to check with her WMO supervisor).

## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | :-:
Boon-leung CHOY (Chair) | Hong Kong, China | ✓
Wilberforce KIKWASI (Member) | Tanzania | ✗
Jan KOROSI (Member) | HMEI/IBL | ✓
Mark OBERFIELD (Member) | USA | ✗ (Retired)
Raquel SALAZAR (Member) | Costa Rica | ✗
Boonchai TEPYOSE (Member) | Thailand | ✗
Dirk ZINKHAN (Member) | Germany | ✓
Albert MOLOTO (Member) | South Africa | ✗
Shan CAO (Member) | China | ✓
Quinton (Quentin) JACOBS (Member) | South Africa | ✓ (new)
Sunny CHAN (Guest) | Hong Kong, China | ✓
Paul HERSHBERG (Guest) | USA | ✓
JJ Biel-Goebel (Guest) | Wisk, USA | ✓
Anna MILAN (Secretariat) | WMO | ✓