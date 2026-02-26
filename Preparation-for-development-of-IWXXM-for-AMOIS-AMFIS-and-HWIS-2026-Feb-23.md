## Details
2026-Feb-23, 14:15-15:15 UTC, Webex

## Agenda
1. Recent developments
   * Discussions in MET3SG TT on Service Architecture
      * **MET3SG/8-1 - IWXXM Version Change Process for European Stakeholders:**
         * Mentioned *investigate options and process... taking into account the existing WMO change control process and guidance from ICAO*.
         * Choy's response would be *unless it is a bug fix, the change control process should start from ICAO's preparation of respective requirements to be included in amendments to Annex 3 and PANS-MET* as these are the main triggers to changes in IWXXM.  Compared with the change control procedures in AIXM and FIXM CCBs the early disclosure of such requirements and changes to IWXXM would be the key factors.
      * **AMQP subscription and OGC-EDR request/reply functionalities:**
         * Need to integrate IWXXM metadata supporting information exchange/transaction with MQ and API operations? (e.g. iwxxm:permissibleUsage (describing message status), iwxxm:boundingPeriod and iwxxm:boundingVolume (describing temporal and spatial extent of content), may be also attributes describing policies on use and distribution too?)  This is going to affect functionality (e.g. filtering) and behaviour (e.g. treatment of messages with TEST/EXERCISE status).
         * If so shall we need to document the above in the **Guidance for MET-SWIM Implementation** to facilitate developers to implement their MQs and APIs (e.g. To clarify how to handle IWXXM messages with TEST/EXERCISE status as mentioned by Boris)?
         * Do we need a set of such attributes which could be applied beyond IWXXM (c.f. [NetCDF Climate and Forecast (CF) Metadata Conventions](https://cfconventions.org/cf-conventions/cf-conventions.html))?  Note that such vocabularies in IWXXM are being controlled by WMO.
2. Development of IWXXM packages for AMOIS and AMFIS (as well as HWIS)
   * Final version of the AMOIS and AMFIS requirements spreadsheets, as agreed during MRAD/5:
      * AMOIS [Mandatory](https://github.com/user-attachments/files/25468420/AMOIS.Requirements.-.Mandatory.Reqs_Rev1_20251210.xlsx) and [Optional](https://github.com/user-attachments/files/25468421/AMOIS.Requirements.-.Optional.Reqs_Rev1_20251210.xlsx) requirements, as well as AMFIS [Mandatory](https://github.com/user-attachments/files/25468422/AMFIS.Requirements.-.Mandatory.Reqs_Rev1_20251210.xlsx) and [Optional](https://github.com/user-attachments/files/25468423/AMFIS.Requirements.-.Optional.Reqs_Rev1_20251210.xlsx) requirements
      * As mentioned in Study Note [MIE13 SN103 - New IWXXM Design: WXXM Schema for AMOIS and AMFIS](https://github.com/user-attachments/files/25468480/MIE13-SN103_New.IWXXM.Design.Rev1.pdf), a refactoring of the requirements is required to reveal the anticipated description of the properties of a phenomenon.  For example:
         * How to bring out the idea that a site observation is representative of an extended area/volume
         * Essential properties to be included in an observation/forecast (Measurement, Unit of Measurement, Measurement Procedure, and other metadata to support evaluation, interpretation and use of the measurement)
         * Necessity to put certain phenomena in a collection to form collated information
   * Preparation for releasing a trial version of IWXXM
      * Individual namespaces and abreviations for the packages and location of schemas (e.g. http://icao.int/iwxxm/amois/1.0, amois and http://schemas.wmo.int/iwxxm/amois/1.0.0/amois.xsd)
      * External packages to be imported or assimilated

## Notes (Draft)
* It was noticed that system owners as well as developers won't work on IWXXM Release Candidates; they will wait until the new version of IWXXM has been formally published.  So even though TT-AvData has taken steps to advance IWXXM development work, the actual publishing date of the new schema is still very close to the Annex 3/PANS-MET amendment applicable date which is barely enough for the implementation-trial-operation workflow.  Comparing the whole ICAO-WMO workflow with the change control workflow of AIXM/FIXM CCB, inputs regarding the amount of changes to IWXXM required, the time required for preparing new schemas and the necessary time to implement will need to be considered in the ICAO-WMO workflow.  The discussions in previous MET3SG meetings may need to bring up once again via WG-MIE for METP's consideration.
* At this moment there is no document giving the necessary details on implementation of MET-SWIM.  It is hoped that changes to *Guidelines for MET-SWIM Implementation* with the introduction of AMOIS and AMFIS currently being prepared by WG-MRAD can improve the situation.  Though not entirely relevant, Choy was of the view that the guidelines should have [this level of details](https://www.icao.int/sites/default/files/APAC/Documents/edocs/APX-E-AFTNAMHS-based-ICD-for-ATFM-Ver.2.pdf) to be useful.
* In fact, even though documented in ICAO Doc 10003, no one knows the presence of iwxxm:permissibleUsage in all IWXXM messages, not to say how to properly implement relevant functionality and behaviour in MQs, APIs, and client software.
* Further development of IWXXM metadata supporting information exchange/transaction require inputs from developers, as well as ICAO who should have a view on the functioning of MET-SWIM.
* Regarding interpretation of the AMOIS requirements:
<img src="https://github.com/user-attachments/assets/06830a63-1f42-4408-8475-3fe1c40a90e2" />

   1. Location of the sensor = Supplementary Observation Instrument Coordinates
   2. Coverage used when the sensor data is being used to represent the aerodrome = Coordinates + Minimum Horizontal Extent
   3. Coverage used when the sensor data is being used to represent the runway section = Runway Identifier + Runway Section (Textual reference only, no coordinates involved)

   * There is only one geometry involved in a WxObject.  Which of the above should we use as the primary, or do we need to create a new geometry to separately describe the coverage of the observation and the coverage it is representing?  If one take the WxObject as a resource in a database, then most likely the geometry one would like to it be indexed (or as key) would be the aerodrome with the runway section being the sub-key.  Personally, the location of the sensor has the lowest need to be referenced, may be in the multiple sensor case to discriminate multiple report values?
   * A potential solution is as follow:
```
   <iwxxm:MeteorologicalFeature ...>
      ...
      <iwxxm:phenomenonGeometry>
         <iwxxm:AMOIS_AMFIS_Geometry>
            <iwxxm:primary>
               ... Descriptions on aerodrome coverage (ARP location + radius or polygon)
            </iwxxm:primary>
            <iwxxm:secondary>
               ... Descriptions on runway direction and section
            </iwxxm:secondary>
         </iwxxm:AMOIS_AMFIS_Geometry>
      </iwxxm:phenomenonGeometry>
      <iwxxm:phenomenonProperty>
         <iwxxm:primary>
            ... Descriptions on sensor measurements
            <iwxxm:sensorLocation>
               ... Descriptions on sensor location
            </iwxxm:sensorLocation>
         </iwxxm:primary>
         <iwxxm:secondary>
            ... Additional phenomenonProperty for other supplementary sensors in a multiple sensor report
         </iwxxm:secondary>
         ...
      </iwxxm:phenomenonProperty>
   </iwxxm:MeteorologicalFeature ...>
```
* There is also a potential need to put parameters (WxObjects) together in a collection to form collated information.  For example METAR or LRR as well as TAF.
* To summarize, the structure of the resulting XML document should support efficient functioning of the MQs and APIs (i.e. optimized for performance in first place).

## Actions (Draft)
* Dirk will prepare a study note for WG-MIE/14 on the time (between IWXXM publication date and Annex 3/PANS-MET applicable date) required for implementation.  Choy would be pleased to give a helping hand.
* A small group meeting will be held at around mid-March to collect feedback on MQ and API design to facilitate the design of new IWXXM schema (especially on IWXXM metadata supporting information exchange/transaction and IWXXM representations that will facilitate the functioning of MQs and APIs (e.g. filtering).  The collected information will be used in IWXXM for AMOIS and AMFIS for further discussion in WG-MIE/14.
* [Post meeting note] Choy has invited Christy in his organisation to seek views from WG-MRAD on the need of metadata to describe specifications of a measurement (e.g. wind direction in steps of 10 degrees).  Currently reference is made to Annex 3/PANS-MET which is not machine readable.  A balance between the size of an IWXXM instance and how such metadata is specified (e.g. using blank/an xlink for commonly known specifications and in details for aerodrome specific specifications) should be addressed.

## Next Meetings
N/A


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | :-:
Boon-leung CHOY | Hong Kong, China | X
Dirk ZINKHAN | Germany | X
Joonas Eklund | Finland | X