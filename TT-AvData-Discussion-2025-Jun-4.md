## Details
2025-Jun-4, 12:00-14:00 UTC, Microsoft Teams


## Agenda
1. IWXXM 2025-2:
   * Review consolidation of wmo-im/iwxxm and wmo-im/iwxxm-codelists GitHub repositories (Choy and Anna)
   * Demonstrate schematron validation using code lists RDF files with individual entity having applicable IWXXM version(s) (Choy)
      * Decide whether we need gradual or direct transition to consolidate code lists 
   * Review on changes made in IWXXM 2025-2RC2 (Choy)
      * Decide who to conduct further tests on adequacy of the schemas and schematrons in terms of representation and validation
1. Draft technical guidance on encoding with IWXXM (Sunny)
1. Updates to the discussion on authorization of changes to abbreviated headings (Anna)
1. Preparation for development of IWXXM to support AMOIS, AMFIS and HWIS (Dirk and Choy)


## Notes
- Choy opened the meeting with greetings to all
- Choy described the work done so far on the 
   - consolidation of the iwxxm codelists - see [issue 355](https://github.com/wmo-im/iwxxm/issues/355)
   - code schematrons and versioning [issue 354](https://github.com/wmo-im/iwxxm/issues/354)
- Boris explained the proposal on geometry for space weather and the team discussed options - see [issue 351](https://github.com/wmo-im/iwxxm/issues/351)
- Boris talked about how Mercator lines will be replaced by geodesic lines and showed some options in GML and noted that this would change how polygons are encoded - the team discussed the challenges and solutions; the team decided to add examples for 2025-2 with geodesic encoding and to check schematron rules
- Jan brought up how an organization cannot create valid METAR because for trend forecast..(?) (please updates notes as needed)
- Choy will finalize the schemas and send out email when ready for review
- Sunny demoed his GitHub repository of guidance developed with ascii docs, with the goal of making it available on schemas.wmo.int or community
- Dirk talked about how Europe needs a release candidate of IWXXM for future SWIM services before 2027
- The team scheduled the next two meetings
- Paul noted that TSML is working on a 2.0 release with CSV and JSON representations

## Actions
-  [X] Boris open issue on Geodesic (https://github.com/wmo-im/iwxxm/issues/356)

## Next Meetings
* 13 June 
* 25 June

## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | --
Boon-leung CHOY (Chair) | Hong Kong, China |X  
Wilberforce KIKWASI (Member) | Tanzania |  
Jan KOROSI (Member) | HMEI/IBL |  X
Mark OBERFIELD (Member) | USA |  (Retired)
Raquel SALAZAR (Member) | Costa Rica |  
Boonchai TEPYOSE (Member) | Thailand |  
Dirk ZINKHAN (Member) | Germany |  X
Albert MOLOTO (Member) | South Africa |  
Shan CAO (Member) | China |X
Sunny CHAN (Guest) | Hong Kong, China |X
Paul HERSHBERG (Guest) | USA |  X
Anna MILAN (Secretariat) | WMO | X 
Martin Michalek (Guest) | HMEI/IBL | X 
Boris BURGER (Guest)  | HMEI/IBL | X 