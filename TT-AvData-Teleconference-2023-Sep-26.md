## Details
2023-Sep-26, 12:00-13:30 UTC, Microsoft Teams

## Agenda
1.  Welcome 
1.  Review agenda
1.  Secretariat update
    - changes in WMO manuals related to WMO-No.49/ICAO Annex 3
1.  Updates since last meeting (Team)
1.  Discussion on the progress of schema development (Choy)
    - Removal of IWXXM representations involving TAC element "Supplementary information/State of the runway" ([#325](https://github.com/wmo-im/iwxxm/issues/325)).
        - Other decision: What are we going to do with examples [metar-EDDF-runwaystate.xml](https://schemas.wmo.int/iwxxm/2023-1/examples/metar-EDDF-runwaystate.xml) and [metar-LKKV.xml](https://schemas.wmo.int/iwxxm/2023-1/examples/metar-LKKV.xml).
    - Relaxation of TAC constraints on IWXXM ([#309](https://github.com/wmo-im/iwxxm/issues/309)).
    - Develop Volcano Observatory Notice for Aviation (VONA) by State Volcano Observatories (SVO) ([#305](https://github.com/wmo-im/iwxxm/issues/305))
        - Other decision: Proposed new entry to WMOCategoryCode - volcanoObservations
        - Other decision: Proposed new entry to code list - http://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANIC_ASH
    - Add information on Quantitative Volcanic Ash (QVA) clouds ([#306](https://github.com/wmo-im/iwxxm/issues/306)).
        - Other decision: Proposed new entry to WMOCategoryCode - volcanoForecasts
        - Other decision: Whether it is good to have both iwxxm:ashDensityCategory and iwxxm:ashDensityEqualsOrExceeds as they contain similar information.
    - Questions for WG-MOG on IWXXM VONA and QVACI
1.  Information on WG-MRAD's request to update Table 4678 in WMO No.306 Vol. I.1, and the subsequent need to update the code list and WMO Codes Registry. Do we want to take this opportunity to form a team to review code lists being used by IWXXM?

## Notes
- Anna talked about the impact of Resolution 12 (Cg-19) on IWXXM and recommends replacing all references to WMO-No. 49 in the 2024 release.  The team agrees that previous versions of IWXXM should not be updated.  Choy noted that the codes registry needs a full review.
- Choy presented some of the changes based on TAC relaxations (https://github.com/wmo-im/iwxxm/issues/309 and https://github.com/wmo-im/iwxxm/issues/325)
- Choy presented some options for updating the indicated IWXXM examples.  These examples were not coming from Annex 3 but were created to showcase selected representations in IWXXM back in version 1.  The team noted that even though these examples may have already served their purpose, it would be useful to keep them either in the examples directory or in the iwxxm-translation repository.  We may want to defer the decision until publication of the next version of IWXXM.
- Choy presented the refactored VONA using the weather object (WxObject) approach (https://github.com/wmo-im/iwxxm/issues/305)
  - (Mark) looks good prefers 'volcanicObservations' for WMOCategoryCode
  - all are invited to review and post questions in the comments of issue 305
  - (Choy) it seems similar to METCE but this approach is more flexible; 
- Choy presented the QVA approach (https://github.com/wmo-im/iwxxm/issues/306)
- Goal is to make schemas available by 9 October for team review with a team meeting at the end of October for discussion

## Actions
- [ ] All review updates in the https://github.com/wmo-im/iwxxm/issues within one week, especially in regards to the use of English wording; 

## Next Meeting
[2023-Oct-24](https://github.com/wmo-im/iwxxm/wiki/TT-AvData-Teleconference-2023-Oct-24) 12:00-13:30 UTC

## Attendees
* BL Choy
* Boonchai Tepyose
* Dirk Zinkhan
* Rodrigo Cortes
* Ján Körösi
* Mark Oberfield
* Anna Milan

### Apologies
* Raquel Viquez
* Youssef Darari
* Wilberforce Kikwasi
* Yann Génin
* Dmitry Moryakov
* Hyein Yu