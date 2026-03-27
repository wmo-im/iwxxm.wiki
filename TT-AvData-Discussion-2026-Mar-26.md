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

## Notes (DRAFT)

### 1. Opening and Preliminary Matters
The Chair opened the meeting and noted that one team member who had taken up a new senior position may no longer be able to contribute to the team. The Chair would confirm the member's intention.

### 2. Comments Received on IWXXM 2025-2
Following the publication of IWXXM 2025-2, several comments were received. The Chair outlined three main issues for discussion.

****2.1 Request for New Metadata Field (Public Consultation Comment)****
 * A commenter requested the inclusion of a new metadata field in the schema.
 * The Chair's view was that this specific field was probably not appropriate in isolation, but that the broader question of metadata review should be deferred until a later development cycle.
 * Anna confirmed no issue had yet been opened to track this comment. It was agreed an issue should be created in the repository, referencing the original e-mail.

****2.2 GML Geometry for SIGMET/AIRMET – Point Representation****
 * A comment received in February raised the question of whether a ‘point’ geometry could be used in SIGMET/AIRMET encoding (e.g. to represent the initial location of a volcanic ash cloud or a thunderstorm centroid).
 * Jan clarified that GML does not have a dedicated ‘Point’ type as such; the recognised workaround is to represent a point as a circle with a zero radius. This approach is already in use in IWXXM for turbulence and for initial volcanic ash eruptions.
 * The Chair agreed that the schema does not limit geometry to Polygon only – any GML geometry type within the GML context is valid – but that this should be documented clearly.
 * Dirk suggested that guidance on geodesics vs. straight-line representation should also be included in the encoding guidance document (see Item 3).
 * Action: Chair to issue a clarification response to the commenter pointing to the circle-with-zero-radius workaround.

****2.3 Package Compatibility Map and Namespace Restructuring****
 * Feedback indicated frustration with the current monolithic namespace (e.g. icao/iwxxm/2025-2) shared across all packages.
 * The Chair proposed moving towards individual namespaces per package in future releases, analogous to the way a Linux distribution bundles independently versioned packages. The overall IWXXM version number would then simply denote a collection of package versions.
 * Jan agreed this was the right direction and suggested introducing a shared ‘common’ package that would be referenced by all message-type packages.
 * The Chair noted that implications for UML / Enterprise Architect model management need to be tested before a firm decision is made.
 * Action: Chair to perform test with simple schemas and share results with Jan in April. Jan to check and involve Boris (IBL) as needed.

### 3. IWXXM Encoding Guidance Document
The Chair had invited Sunny to take an initial attempt to develop an IWXXM encoding guidance document covering how to correctly encode meteorological information in IWXXM.
 * Anna confirmed that a formal WMO publication would require a lengthy approval process, including Congress endorsement, translation into all WMO languages, and budget allocation. This was considered impractical for a working document of this nature.
 * It was agreed that the guidance should be produced as an informal document (not a WMO Regulation or Technical Regulation), and potentially hosted on GitHub, the community pages and the potential iwxxm.aero website being discussed in WG-MIE. Noting that, informal guidance cannot contain ‘shall’ language or requirements.
 * Anna mentioned that development of the document is within the ToR of TT-AvData and does not require additional authorisation beyond the SC-IMT Chair.
 * Target: initial draft to be available before MIE-14 (5–8 May) so it can be reported as an activity in the TT-AvData IP.
 * Dirk mentioned that the document would be the place to include guidance on straight-line vs. geodesic representations, but before it is available it would be included in the Guidance to IWXXM Implementation.
 * Action: Sunny Chan to continue drafting of the IWXXM encoding guidance document.

### 4. Outcomes of ICAO WG-MIE/13 Relevant to TT-AvData
The Chair summarised key ICAO WG-MIE/13 decisions with relevance to this team.

****4.1 Continual Development of AMOIS / AMFIS / HWIS****
 * WG-MIE/13 mandated the continual development of AMOIS, AMFIS, and HWIS schemas.
 * The Chair has begun preliminary GitHub discussions. Details to be progressed.

****4.2 IWXXM Version Lifecycle – Two-Version Rule****
 * Starting from IWXXM 2025-2, only the ‘latest’ and ‘second-latest’ versions are to be used for operational exchange (i.e., currently 2025-2 and 2023-1). Older versions should be phased out.

****4.3 JSON Representation of IWXXM****
 * A dual XML/JSON representation approach was discussed in depth.
 * XML remains the authoritative format with high confidence of message integrity (through schema and Schematron validations).  This should be the format of choice for users demanding minimum payload corruption (e.g. MET services, air traffic management, etc.).
 * JSON does not have the same set of tools to ensure message integrity, but its ease of use is more favourable to end-users devices (e.g., iPads, browser applications, etc.). Service providers were already providing on-the-fly last mile conversion for customers.
 * Anna noted that OGC publishes best-practice guidance on XML-to-JSON schema mapping; the team should reference this.
 * The Chair mentioned that it would be essential for the team to identify the mapping to be used and create the JSON schema ourselves to ensure a consistent information/content model across the formats.  Whether the JSON schema will become part of the IWXXM standard would be determined later.

****4.4 Operational Metadata for Transport (AMQP / APIs)****
 * When IWXXM messages are placed on an AMQP message queue, additional ‘operational metadata’ (analogous to the old WMO abbreviated header lines) is needed to support routing and transport.
 * Dirk and IBL have identified the specific properties required for AMQP. These can be derived from the XML message content.
 * The current schema design is considered sufficient for AMQP. The question remains whether other SWIM services like APIs will require similar additional metadata (e.g. to support filtering in API calls).
 * Dirk confirmed discussions are ongoing in a smaller group and indicated that for new data models, the need for operational metadata should be reconsidered.
 * It was agreed that operational metadata requirements could be included in Dirk’s paper on AMQP headers.

****4.5 Space Weather Advisory – 2027 Schema Update****
 * Tom mentioned in one WG-MIE monthly telecon that WG-MOG develop a space weather information service, but setting up an information services does not necessarily require a new schema.
 * Dirk had no specific input. Clarification to be sought from at MIE-14 in London.
 * If no new schema is needed for 2027, work can focus on development of AMOIS, AMFIS and HWIS schemas targeted for 2030.

### 5. Development of AMOIS and AMFIS Schemas
 * New schemas for AMOIS and AMFIS are being developed; target publication is 2030.
 * Dirk noted that some European met services wish to provide provisional/experimental implementations and need release candidate schemas made available as soon as possible – not necessarily a final version, but sufficient to guide implementation.
 * Anna confirmed there is no regulatory temporal barrier to making release candidate schemas publicly available for a long time before formal fast-track amendment procedures; this was done for IWXXM 2025-2 RC1/RC2 without a separate approval procedure.

## Actions
1. Choy to confirm if the mentioned team member will continue to contribute to the team or not.
2. Choy to follow up with the issues raised regarding IWXXM 2025-2.
3. Sunny to continue drafting the guidance on encoding IWXXM with relevant information to be put into Anna's TT-AvData activity IP for WG-MIE/14.
4. Choy to work with Dirk to incorporate the need of operational metadata into papers/workshop of WG-MIE/14.
5. Choy to provide an initial implementation of individual namespace for IWXXM packages for Jan's review in April.  Initial results will be provided in WG-MIE/14.
6. Choy to continue the development of schemas for AMOIS, AMFIS and HWIS and provide latest updates in WG-MIE/14.

## Next Meetings
Not until necessary.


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