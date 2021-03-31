## Details
2020-March-31, 12:30-14:00 UTC, Microsoft Teams

## Agenda (draft)  
1. Review previous actions  
1. IWXXM 3.1-dev  
1. Update on IWXXM code list repository organization
1. Finalize version table for MoC vI.3   
1. Schedule next meeting  
1. AOB

##  Minutes (draft)   
### Review previous actions 
* DONE: Jan: complete the CSVs for IWXXMCodeLists repo, available for review in github //jkorosi/IWXXMCodelists in a branch
** organized into two dirs CSV and TTL, normalized tables (e.g. added description column), Dmitry said this looks easier than using RDF files, next move into main repository
* All: Review requirements for Weather Objects and WAFS SIGWX Forecast at https://github.com/blchoy/iwxxm-testbedOne/wiki/DN-2019_01-P2
###  Status of IWXXM 3.1-dev draft
* Choy is continuing to update the Validation page and has made the change in most of the schemas, but they are not available on GitHub yet. Choy is still working on AirMET and SIGMET, but everything else is done. Deliverables: RC1 (of schemas) to "users" and wait for 4 weeks for comments and then RC2 is sent out to NFPs as part of FT-2021-2. 

* Discussion on improving the GitHub workflow, such that different individuals can work on different packages... 

* Choy went through summary on https://github.com/wmo-im/iwxxm/wiki/Validation:-IWXXM-2021_2RC1.  Choy will add details about backward compatibility of the change (to help assess if the revisions will be considered major or minor). Choy provided a deeper dive into the details of the new package for WAFS SIGWX

**timeline of deliverables**: 
1. 22 of April: send out RC1 to users for comment
1. 25 May: create RC2 based on user comments
1. 24 June: finalize all RC2 changes to IWXXM 
1. 15 July: sent out to NFPs for FT-2021-2
   
### Update on IWXXM code list repository organization 
- (see review of actions)

### Finalize version table for MoC I.3
|IWXXM Version|METAR/SPECI|TAF|SIGMET|AIRMET|Tropical Cyclone Advisory|Volcanic Ash Advisory|Space Weather Advisory|WAFS SIGWX Forecast|IWXXM Code Tables|
|-|-|-|-|-|-|-|-|-|-|
|1.1|1.1|1.1|1.1|n/a|n/a|n/a|n/a|n/a|?|
|2.1|2.1|2.1|2.1|2.1|2.1|2.1|n/a|n/a|?|
|3.0|3.0|3.0|3.0|3.0|3.0|3.0|3.0|n/a|?|
|2021-2|3.1|3.0.1|-|-|-|-|-|1.0|2021-2|


* Discussion on whether to include code tables in the version table. Codes registry cannot tag versions with domain specific version ids. 
* DECISION: don't include IWXXM Code tables in version table 

### AOB

### Decisions   
 

### Actions  
 

## Attendees  
* BL Choy
* Mark Oberfield
* Dirk Zinkhan
* Ján Körösi
* Yann Genin
--
* Anna Milan
* Xiaoxia Chen
* Enrico Fucile
