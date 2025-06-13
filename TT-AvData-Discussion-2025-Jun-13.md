## Details
2025-Jun-13, 12:00-13:30 UTC, Microsoft Teams


## Agenda
1. IWXXM 2025-2:
   * Review on changes made in IWXXM 2025-2RC2 (Choy)
      * A PR for the schemas [#357](https://github.com/wmo-im/iwxxm/pull/357) and a PR for the model [#30](https://github.com/wmo-im/iwxxm-modelling/pull/30) have been made.  
      * References to WMO No.49-2 have been removed from the notes in the model.  I have also tried my best to align the text with those in Amendment 82 to ICAO Annex 3 as well as PANS-MET.  Please confirm whether the text in the schemas are correct (Whole team)
      * Issue [#351](https://github.com/wmo-im/iwxxm/issues/351#issuecomment-2961761900) (Whole team):
         * Schema spaceWxAdvisory.xsd have been updated, spacewx-A7-3.xml has been replaced and TAC-to-XML-Guidance.txt has been updated
      * Issue [#350](https://github.com/wmo-im/iwxxm/issues/350#issuecomment-2963587121) (Whole team):
         * Examples spacewx-A7-3.xml, spacewx-A7-4.xml and spacewx-A7-5.xml have been updated
      * Issue [#347](https://github.com/wmo-im/iwxxm/issues/347#issue-2929113369) and Issue [#27](https://github.com/wmo-im/iwxxm-modelling/issues/27) in the iwxxm-modelling repository (Whole team):
         * Schematron rule "MeteorologicalFeature.MeteorologicalFeature-2" has been updated
      * Issue [#345](https://github.com/wmo-im/iwxxm/issues/345) - No action is proposed
      * Issue [#343](https://github.com/wmo-im/iwxxm/issues/343#issuecomment-2965375120) (Whole team):
         * A new codelist using 1, 2, 3 and 4 to represent the thresholds is made.  The notes in schema qvaci.xsd has been updated.  The CSV, TTL and RDF/XML files have also been changed
      * Issue [#342](https://github.com/wmo-im/iwxxm/issues/343) (Whole team):
         * Schema qvaci.xad has been modified.  Example qvaci-Example.xml has be revised.
      * Issue [#331](https://github.com/wmo-im/iwxxm/issues/343) (Whole team):
         * Schema WAFSSigWxFC.xsd has been modified with the new note.
      * Issue [#29](https://github.com/wmo-im/iwxxm-modelling/issues/29) in iwxxm-modelling repository (Whole team):
         * Schema VolcanicAshAdvisory.xsd has been modified.  Example va-advisory-A7-2.xml has been revised.
      * Yet to be resolved:
         * Issue [#351](https://github.com/wmo-im/iwxxm/issues/351#issuecomment-2961761900): spacewx-A7-4.xml also revealed that "longitude band W180-E180" cannot be represented with iwxxm:locationIndicator
         * Issue [#340](https://github.com/wmo-im/iwxxm/issues/340): common.xsd doesn't pass validation
         * Issue [#339](https://github.com/wmo-im/iwxxm/issues/339): sigmet-multi-location-VA.xml needs updating
         * Issue [#323](https://github.com/wmo-im/iwxxm/issues/323): Schematron rules expect validPeriod for Non-operational and cancel reports
   * Review consolidation of wmo-im/iwxxm and wmo-im/iwxxm-codelists GitHub repositories (Choy and Anna)
      * A PR for the codelists [#20](https://github.com/wmo-im/iwxxm-codelists/pull/20)
      * Please check the content of the CSV files
         * Note that the columns of CSV files controlling the code list (those files ended with _container.csv) and those describing the entities within each code list (those files ended with _entity.csv) have been aligned separately.  Please confirm if the columns as well as the cell contents are adequate both for description (See Issue [#355](https://github.com/wmo-im/iwxxm/issues/355#issuecomment-2942984642)) (Whole team) and for updating the WMO Codes Registry (See Issue [#354](https://github.com/wmo-im/iwxxm/issues/354#issuecomment-2951497604)) (Anna)
         * Please confirm the TTL files generated can be used to update the WMO Codes Registry (Anna)
         * Please confirm the RDF files generated can be used with the schematron rules (Whole team)
      * As a consensus in the previous meeting, migration from existing legacy codelists (49-2, 306, common, bufr4) to iwxxm will be take an incremental approach; that new packages will only use codelists under iwxxm.  In that case, shall we also duplicate common/nil as iwxxm/nil as the QVACI and VONA packages also need to use nilReason codelist?
      * As one may aware, the codelist observation-type (https://codes.wmo.int/common/observation-type) has not been used since IWXXM 3.0 with the abandoning of the use of O&M.  It was just noticed, however, that in METAR/SPECI, TAF and AIRMET, a codelist quantity-kind (https://codes.wmo.int/common/quantity-kind) is still being used to describe information.  We have not use this codelist in any other packages.  What should we do with this codelist?
         ```
            <element name="cloudBase" type="gml:LengthType" minOccurs="0" maxOccurs="1">
               <annotation>
                  <documentation>The cloud base of reported clouds.  Only used with an AIRMET reporting cloud phenomenon.  Height of cloud base shall be given in either "m" (metres) or "[ft_i]" (feet).  Cloud base and top may differ from but should be within the AIRMET base and top which are reported in airspace upper and lower limits.</documentation>
                  <appinfo>
                     <quantity>http://codes.wmo.int/common/quantity-kind/heightOfBaseOfCloud</quantity>
                  </appinfo>
               </annotation>
            </element>
         ```
1. Updates to the discussion on authorization of changes to abbreviated headings (See Issue [#353](https://github.com/wmo-im/iwxxm/issues/353)) (Anna)

## Notes
- Choy opened the meeting with a welcome to all
- Choy provided an overview of the changes worked on for the 2025-2 RC (see note in issues above)
- Choy talked about the approach so far with iwxxm-codelists


## Actions
- [ ] Draft technical guidance on encoding with IWXXM (Sunny)
   * Representing geodesic lines (Issue [#356](https://github.com/wmo-im/iwxxm/issues/356))
   * Use of gml:identifier in WxObjects (Issue [#346](https://github.com/wmo-im/iwxxm/issues/346))
- [ ] @tt-avdata review FT2025-2 PRs [#357](https://github.com/wmo-im/iwxxm/pull/357) and [#30](https://github.com/wmo-im/iwxxm-modelling/pull/30)

## Next Meetings
25 Jun 2025


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | --
Boon-leung CHOY (Chair) | Hong Kong, China |  X
Wilberforce KIKWASI (Member) | Tanzania |  
Jan KOROSI (Member) | HMEI/IBL |  X
Mark OBERFIELD (Member) | USA |  (Retired)
Raquel SALAZAR (Member) | Costa Rica |  
Boonchai TEPYOSE (Member) | Thailand |  
Dirk ZINKHAN (Member) | Germany |  
Albert MOLOTO (Member) | South Africa |  
Shan CAO (Member) | China |X
Sunny CHAN (Guest) | Hong Kong, China |X
Paul HERSHBERG (Guest) | USA |  
Anna MILAN (Secretariat) | WMO |  X
Martin Michalek (Guest) | HMEI/IBL |X  
Boris BURGER (Guest)  | HMEI/IBL | 