## Details
2026-Feb-23, 14:15-15:15 UTC, Webex

## Agenda
1. Recent developments
   * Outcome of WG-MIE/13
   * Outcome of WG-MRAD/13
   * Discussions in MET3SG TT on Service Architecture
      * **MET3SG/8-1 - IWXXM Version Change Process for European Stakeholders:**
         * Mentioned *investigate options and process... taking into account the existing WMO change control process and guidance from ICAO*.
         * Choy's response would be *unless it is a bug fix, the change control process should start from ICAO's preparation of respective requirements to be included in amendments to Annex 3 and PANS-MET* as these are the main triggers to changes in IWXXM.  Compared with the change control procedures in AIXM and FIXM CCBs the early disclosure of such requirements and changes to IWXXM would be the key factors.
      * **AMQP subscription and OGC-EDR request/reply functionalities:**
         * Need to integrate IWXXM metadata supporting information exchange/transaction (e.g. iwxxm:permissibleUsage (describing message status), iwxxm:boundingPeriod and iwxxm:boundingVolume (describing temporal and spatial extent of content), may be also attributes describing policies on use and distribution too?) with MQ and API operations?
         * If so shall we need to document the above in the *Guidance for MET-SWIM implementation* to facilitate developers to implement their MQs and APIs (e.g. To clarify how to handle IWXXM messages with TEST/EXERCISE status as mentioned by Boris)?
         * Do we need a set of such attributes which could be applied beyond IWXXM (c.f. [NetCDF Climate and Forecast (CF) Metadata Conventions](https://cfconventions.org/cf-conventions/cf-conventions.html))?  Note that such vocabularies in IWXXM is being controlled by WMO.
2. Development of IWXXM packages for AMOIS and AMFIS (as well as HWIS)
3. Preparation for the next release of IWXXM
   * Creation of namespaces for individual package
      * An opportunity to have standalone packages for AMOIS, AMFIS and HWIS (as well as other message types)
      * Initial thoughts:
         * Namespace for IWXXM releases: http://icao.int/iwxxm/[Release_ID].  For example: http://icao.int/iwxxm/2030-2.  It will be linked, through schemaLocation, to the respective schema like http://schemas.wmo.int/iwxxm/2030-2/iwxxm.xsd.  This iwxxm.xsd will be the top level schema that includes schema of all packages released at the same time.
         * Namespace for IWXXM packages: http://icao.int/iwxxm/[Abbreviated_name_of_package]/[Version_major_and_minor_numbers].  For example: http://icao.int/iwxxm/amois/1.0.  It will be linked, through schemaLocation, to the respective schema like http://schemas.wmo.int/iwxxm/amois/1.0.0/amois.xsd.
         * Each package will have its own namespace abbreviation.  For common packages (e.g. common and meteorologicalFeature), they will continue to be sub-packages of IWXXM with the same namespace and abbreviation as IWXXM (e.g. http://icao.int/iwxxm/2030-2).
   * Creation of **Guidance to IWXXM Encoding** (aka TAC-to-XML-Guidance.txt)

## Notes
(TBI)

## Actions
(TBI)

## Next Meetings
N/A


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | :-:
Boon-leung CHOY | Hong Kong, China | 
Dirk ZINKHAN | Germany | 
Joonas Eklund | Finland | 