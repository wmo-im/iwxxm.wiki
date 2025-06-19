## Details
2025-Jun-25, 12:00-13:30 UTC, Microsoft Teams

## Agenda
1. IWXXM 2025-2:
   * Review on the updates in the second commit on IWXXM schemas

   * Review on the updates in the second commit on code lists
      * Removal columns "publisher", "manager" and "owner" and rename column "modified" to "publishDate" in container CSV.  Modified makeIWXXMEntities.py to suppress inclusion of content in "publishDate" in TTL and RDF files ([by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2155944370))
      * Change http://www.wmo.int/pages/prog/www/WMOCodes/WMO306_vI1/VolumeI.1.html to https://library.wmo.int/idurl/4/35713 in 306_container.csv ([by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2155978559))
      * Change WMO No.49-2 to Annex 3 + PANS-MET and made relevant adjustments in 49-2_container.csv ([by Choy](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2156441193))
      * Empty cells in column "related" if it is the same as those in column "URI" in entity CSV ([by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2156001612))
      * Change 30\u00B0N to 30 degrees N ([by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2156004825))
      * Remove 49-2/VolcanicAshConcentrations and iwxxm/VolcanicAshConcentrations code lists as they are no longer required ([by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2156011841))
      * Remove 49-2/observation-type and 49-2/observation-property code lists ([by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2156044025) and [by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#discussion_r2148953766))
      * Change column id to URI and reorder the columns ([by Anna](https://github.com/wmo-im/iwxxm-codelists/pull/20#issuecomment-2974940938))
      * Create iwxxm/nil and iwxxm/MeteorologicalFeatures code lists to prepare for transition from common and 49-2
      * Update makeIWXXMEntities.py to suppress the generation of TTL files for common/nil and bufr/codeflag as they are not supposed to be under TT-AvData's purview
      * Create workflow build.yml to run makeIWXXMEntities.py after a PUSH to GitHub



## Notes
(TBI)


## Actions
(TBI)


## Next Meetings
(TBI)


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | --
Boon-leung CHOY (Chair) | Hong Kong, China |
Wilberforce KIKWASI (Member) | Tanzania |  
Jan KOROSI (Member) | HMEI/IBL | 
Mark OBERFIELD (Member) | USA |  (Retired)
Raquel SALAZAR (Member) | Costa Rica |  
Boonchai TEPYOSE (Member) | Thailand |  
Dirk ZINKHAN (Member) | Germany |  
Albert MOLOTO (Member) | South Africa |  
Shan CAO (Member) | China |
Sunny CHAN (Guest) | Hong Kong, China |
Paul HERSHBERG (Guest) | USA |  
Anna MILAN (Secretariat) | WMO | 
Martin Michalek (Guest) | HMEI/IBL |
Boris BURGER (Guest)  | HMEI/IBL | 