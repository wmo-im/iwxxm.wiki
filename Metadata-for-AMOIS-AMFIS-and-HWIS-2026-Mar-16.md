## Details
2026-Mar-16, 14:30-15:30 UTC, Webex

## Agenda
1. While this discussion is on the new IWXXM AMOIS, AFMIS and HWIS packages, it is hoped to also provide some insights on what we could do with existing (legacy) IWXXM messages exchanging over SWIM.
2. Metadata needs for these packages:
   * [Previous discussion](https://github.com/wmo-im/iwxxm/wiki/Preparation-for-development-of-IWXXM-for-AMOIS-AMFIS-and-HWIS-2026-Feb-23) suggested that a review of the metadata needs is required to better support their provision over SWIM.
   * The needs may fall into the following categories:
      1. Metadata to support message/object exchange/transaction over SWIM, especially through MQs and APIs (e.g. iwxxm:permissibleUsage, etc.).
      1. Metadata and data representation to support more effective/efficient MQ and API operations (e.g. filtering).
      1. Metadata to improve the description of data in an object (e.g. data specifications, like "measurement accuracy of 0.1 degrees Celcius" or "reporting in steps of 10 degrees angle").
   * This discussion will focus on (a) and (b), as it requires a better understanding of the concepts of operation as well as use cases involving MQs and APIs.
   * For (c), separate discussions is being made within ICAO WG-MRAD.
3. The following consolidates some initial findings/thoughts for discussion:
   1. Permissible usage information (iwxxm:permissibleUage, etc.):
      * Introduced in IWXXM 2.1 in 2017 to indicate the operational status of an IWXXM message.
      * The idea had been back ported to TAC SIGMET, AIRMET, Volcanic Ash Advisory, Tropical Cyclone Advisory and Space Weather Advisory messages in Amendment 78 to ICAO Annex 3 in 2018.
      * Documented in Appendix D of the Manual on the ICAO IWXXM (Doc 10003).  There was no documentation on how the metadata affects exchange/transaction as well as downstream processing.
   1. TAC-to-IWXXM translation outcome (iwxxm:translatedBulletinID, etc.):
      * Introduced in IWXXM 2.1 in 2017 to indicate the outcome of translation from respective TAC messages if applicable.
      * Documented in Appendix E of the Manual on the ICAO IWXXM (Doc 10003).  There was no documentation on how the metadata affects exchange/transaction as well as downstream processing.
   1. (TBI)
4. The best place to include the implementation details (may be supporting use cases too), like *Guidelines for MET-SWIM Implementation*, CONOPS, ICD, Doc. 10003, etc.

## Notes
1. Regarding MET3SG TT Service Architecture's view on:
   * Agreed AMQP (and EDR too) application properties and properties for already apparent or future use cases
      * (TBI)
   * How to handle existing IWXXM operational metadata like `iwxxm:permissibleUsage` and use of xlink to reference online resources
      * (TBI)
2. Need for other operational metadata, as well as structure of IWXXM instances, to support AMQP and EDR operation (e.g. indication of data policy, filtering)
   * (TBI)

## Actions
* (TBI)

## Next Meetings
N/A


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | :-:
Boon-leung CHOY | Hong Kong, China | 
Dirk ZINKHAN | Germany | 
Joonas EKLUND | Finland | 
Boris BURGER | IBL | 
Dario DI CRESCENZO | EUROCONTROL | 
Michael PICHLER | SESAR | 