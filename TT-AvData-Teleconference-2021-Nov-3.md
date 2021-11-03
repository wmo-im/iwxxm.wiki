## Details
2021-November-3, 12:00-13:00 UTC, Microsoft Teams

## Agenda
1. Review the outcome of FT 2021-2 and preparation for the publication of IWXXM 2021-2
2. Discuss post IWXXM 2021-2 actions 
   * XSD locations for IWXXM packages ([#271](https://github.com/wmo-im/iwxxm/issues/271))
3. Discuss feedback on the revised workflow and follow up actions
4. Review the progress of IWXXM development for Amendment 81
5. (Time permits) Review the progress of other activities:
   * Creation of a team's webpage on WMO Community Website (Choy and Anna) ([#268](https://github.com/wmo-im/iwxxm/issues/268))
   * (When mature) Extensions to codelists and enumerations ([#245](https://github.com/wmo-im/iwxxm/issues/245) and [#256](https://github.com/wmo-im/iwxxm/issues/245))

##  Minutes
### Publication of IWXXM 2021-2
1. IWXXM 2021-2 had been approved.  Anna will announce the decision through newsletter soon. 
2. Remaining works include:
   * Choy will remove "RC2" in both the model and schemas and submit to the FT2021-2 branch for final checking.  If everything goes fine Anna will merge this into the master branch and create a tag for the version.
   * Choy will work on a CI script to convert the CSV files of the code lists into either TTL or RDF files for posting onto the test registry before moving to the operational one.  He will confirm with Mark Hedley on the best output format of the script, taking into account other teams are creating TTLs while we need RDFs for publication of release candidates for testing. RDF files contain the structure of the registry. Determined that we will generate the TTL files and then download the RDF files from the codes registry. 
   * The above has to be completed well before 15 Nov 2021.
   * Volunteer(s) are sought to update the examples under wmo-im/iwxxm-translation. Note, that this is not necessary for publication by 15 Nov. Mark, Jan and Dmitry can work on some examples. AirMet, SIGMET and some of the other recent changes are needed, including nil examples. Choy noted that any TAC examples can be posted to the GitHub repository /wmo-im/iwxxm-translation. Jan noted that they are really useful from a developer's perspective. At a minimum, this is a useful source for test data. Reach out to Greg and Stephanie to find contributors for SIGMET and AIRMET examples. 

### Post IWXXM 2021-2 publication actions
1. Volunteer(s) are sought to make possible separate management of IWXXM and packages.  It is targeted to make the solution available before implementation for changes associated with Amendment 81 by Mar 2022.
* https://github.com/wmo-im/iwxxm/issues/271
* Also see comments in this closed PR: https://github.com/wmo-im/iwxxm/pull/273
* Jan Korosi will work on this. 

### Modified workflow for the development of IWXXM
1. The advanced development of IWXXM based on consensus of proposed changes to Annex 3 in METP was welcomed by both ICAO (METP and WG-MIE) and WMO (SC-AVI).  The following is a general picture of IWXXM development.  (The possibility to delay applicability of Annex 3 so that there is ample time for operators to implement changes has yet to be discussed within ICAO.  This is, however, beyond the scope of TT-AvData):
![image](https://user-images.githubusercontent.com/30064374/139798069-9b228ed0-5652-4d72-a7c1-0704ef2a5d06.png)
2. Secretariat and the team will document the workflow, together with sub-workflows like preparation for submission for approval, in due course to improve transparency of the development process. 

### Latest development of IWXXM for Amendment 81
1. ICAO WG-MOG/WG-MISD is having a joint meeting (1-4 Nov 2021) and would be looking further into the QVA service after the discussion in METP/5.  An initial view of the service can be found [here](https://github.com/blchoy/iwxxm-testbedOne/files/7464832/METP.WG.MOG.16.IAVW.and.WG.MISD.VASD.8.PPT04.-.QVA.METP5.Annex.3.summary.pdf).
2. Mark is leveraging what Choy has done for SIGWeather for QVA advisory. Volc. Ash needs a new vocabulary. Figuring out the best approach for representing "Ash cloud", it is not in the codes registry 49-2/MeteorologicalFeature, can it be added...? 

## Next Meeting
8 December, 2021 12 UTC

## Attendees  
* BL Choy
* Mark Oberfield
* Dirk Zinkhan
* Ján Körösi
* Yann Génin
* Dmitry Moryakov
* Anna Milan


