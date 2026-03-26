## Details
2026-Mar-26, 13:00-14:30 UTC, Microsoft Teams

## Agenda
1. Follow up items
   * FT2025-2: [Comment received 1](https://github.com/user-attachments/files/23372174/Comment_IWXXM_2025-2.pdf) ([Attachment](https://github.com/user-attachments/files/23372133/IWXXM_Amendment_Proposal_JafarOmidiGargari_v2.pdf)), [#379](https://github.com/wmo-im/iwxxm/issues/379), [#380](https://github.com/wmo-im/iwxxm/issues/380), [#381](https://github.com/wmo-im/iwxxm/issues/381)
   * Development of **Guidance to IWXXM Encoding** (aka TAC-to-XML-Guidance.txt)
      * To formalise the documentation on encoding IWXXM.  To move away from providing information on translation from TAC to IWXXM with the emergence of IWXXM only reports.
      * Base on [OGC Use of GML for Aviation Data](https://portal.ogc.org/files/?artifact_id=62852).
      * Incorporate [TAC-to-XML-Guidance.txt](https://schemas.wmo.int/iwxxm/2025-2/examples/TAC-to-XML-Guidance.txt) of IWXXM 2025-2, as well as [tutorials made for previous version(s) of IWXXM](https://old.wmo.int/wiswiki/tiki-index.php%3Fpage=IWXXM-3.0-Tutorial&structure=WIS+up.html).
      * Sunny is taking the lead.
      * Draft document: (TBI)
      * Initial draft to be presented in WG-MIE/14 (May 2026).
2. Outcome of ICAO WG-MIE/13
   * Creation of namespaces for individual package.
      * An opportunity to have standalone packages for AMOIS, AMFIS and HWIS (as well as other message types)
      * Initial thoughts:
         * Namespace for IWXXM releases: http://icao.int/iwxxm/[Release_ID].  For example: http://icao.int/iwxxm/2030-2.  It will be linked, through schemaLocation, to the respective schema like http://schemas.wmo.int/iwxxm/2030-2/iwxxm.xsd.  This iwxxm.xsd will be the top level schema that includes schema of all packages released at the same time.
         * Namespace for IWXXM packages: http://icao.int/iwxxm/[Abbreviated_name_of_package]/[Version_major_and_minor_numbers].  For example: http://icao.int/iwxxm/amois/1.0.  It will be linked, through schemaLocation, to the respective schema like http://schemas.wmo.int/iwxxm/amois/1.0.0/amois.xsd.
         * Each package will have its own namespace abbreviation.  For common packages (e.g. common and meteorologicalFeature), they will continue to be sub-packages of IWXXM with the same namespace and abbreviation as IWXXM (e.g. http://icao.int/iwxxm/2030-2).
      * Trial implementation: (TBI)
      * Technical solution to be presented in WG-MIE/14.
3. Development of IWXXM packages for AMOIS and AMFIS
   * Conversion of the requirements Excel tables.
   * Coverage to be used for individual WxObject of AMOIS and AMFIS, and its variations for WxObject related but located out of the well known places within or outside an aerodrome.
   * Treatment of phenomenon with multiple measurements/values, like multiple sensors (e.g. priority or mean) or forecasts (e.g. ensemble forecast), which are considered to be at single spatial and temporal point, or distributed.
   * Sample implementation: (TBI)
   * Technical solution to be presented in WG-MIE/14.
4. Preparation for the next release of IWXXM
   * Subject to the need to update Space Weather Advisory, there may be a need to publish a new version of IWXXM in 2027.

## Notes
(TBI)

## Actions
(TBI)

## Next Meetings
(TBI)


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | :-:
Boon-leung CHOY (Chair) | Hong Kong, China | X
Wilberforce KIKWASI (Member) | Tanzania |  
Jan KOROSI (Member) | HMEI/IBL | X
Mark OBERFIELD (Member) | USA |  (Retired)
Raquel SALAZAR (Member) | Costa Rica |  
Boonchai TEPYOSE (Member) | Thailand |  
Dirk ZINKHAN (Member) | Germany | X 
Albert MOLOTO (Member) | South Africa |  
Shan CAO (Member) | China | 
Sunny CHAN (Guest) | Hong Kong, China | X
Paul HERSHBERG (Guest) | USA | 
Anna MILAN (Secretariat) | WMO | X