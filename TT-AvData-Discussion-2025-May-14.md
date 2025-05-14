## Details
2025-May-14, 12:00-14:00 UTC, Microsoft Teams


## Agenda
1. IWXXM 2025-2:
   * Review the preparation of IWXXM 2025-2RC2:
      * IWXXM 2025-2RC2, proposed revision to the code lists and proposed amendments to WMO No.306 Vol. I.3
         * Model:
            * Inclusion of digital signature (see Issue [#348](https://github.com/wmo-im/iwxxm/issues/348))
         * Code lists:
            * Migration from 306, 49-2 and common to iwxxm (see Issue [#355](https://github.com/wmo-im/iwxxm/issues/355)).
            * Enhancement to the code lists (Issue [#354](https://github.com/wmo-im/iwxxm/issues/354)).
      * Proposed addition of new WMO Abbreviated Headings for exchange of VONA reports over ICAO AFS (Issue [#321](https://github.com/wmo-im/iwxxm/issues/321)) and hosting such information on WMO Community Website (Issue [#353](https://github.com/wmo-im/iwxxm/issues/353))
         * Draft text to be put onto the WMO Community Website - [AHL-pagev2.docx](https://github.com/user-attachments/files/20193468/AHL-pagev2.docx)
         * Jun raised at the WG-MIE telecon on 13 May 2025 that a discussion between the secretariats of WMO and ICAO is required to confirm the workflow to approve the proposals made by TT-AvData as this may touched on the WMO-ICAO working arrangement.
1. Ad hoc teams:
   * The removal of reference to WMO No. 49-II in all IWXXM documentation (Boonchai as lead).
   * The consolidation and management of code lists used by IWXXM (Dirk as lead).
1. AOB:
   * Guidance on coding (and decoding)
      * Use of gml:identifier in new report types (see Issue [#346](https://github.com/wmo-im/iwxxm/issues/346)).
      * The need to specify interpolation method in gml:PolygonPatch.
      * Shall we formalize TAC-to-XML-Guidance.txt and make it an online document?
   * Use of the WMO Codes Registry for operational preparation, exchange and consumption of IWXXM.  Invest or leave it behind?
   * Technical challenges on operational use of different versions of IWXXM.
   * Activities on development of IWXXM to support future MET information services on SWIM.

## Notes
- Choy opened the meeting with welcome to all and noted that Mark Oberfield has retired
- The team discussed the following:
  - digital signatures #348 
  - code lists #355 and #354
- Choy will make a RC available for team review as soon as possible 
- Anna presented the draft page of abbreviated headings
- Choy will undertake the lead on the work in the ad hoc teams (WMO-No. 49 references) and code lists
- The team discussed guidance: 
   - TAC-to-XML-Guidance.txt exists on the schemas director, but there is an increasing need for this -- should it be moved somewhere else? The team agrees that including it on a webpage next to the AHL page and at least a reference from the ICAO guidance, because it is very detailed; It shouldn't be tied to specific releases and therefore can be more agile and updated as needed; Choy noted that the content can be managed in GH in ascii docs and then posted to the community site when ready; 
- Choy asked about the use of the WMO Codes Registry; Jan said that they use the RDF files from the schemas directory but it's important to have the codes.wmo.int URLs available for validation of XML records; Choy noted that the schematron only validates the local schema RDF files; To be continued at the next meeting;
- Choy mentioned the effort on the development of IWXXM for MET info services on SWIM, noting that a RC will be available next year for play around; Albert asked about space weather advisories; Dirk noted that this is a really new schema work; 
- Dirk mentioned that European efforts for service schemas(?) and was wondering how to move on; 


## Actions
- [ ] All review RDF files on Choy's fork (see issue #355 and #354)
- [ ] Choy create a RC of IWXXM
- [ ] Choy post TAC to XML guidance in an asciidoc
- [ ] 

## Next Meeting
4 June 12 - 14 UTC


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
Albert MOLOTO (Member) | South Africa |  X
Shan CAO (Member) | China |X
Sunny CHAN (Guest) | Hong Kong, China |X    
Paul HERSHBERG (Guest) | USA |  X
Anna MILAN (Secretariat) | WMO |  X
Martin Michalek (Guest) | HMEI/IBL |  X