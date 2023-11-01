## Details

2023-Nov-2, 02-03 UTC, Webex

## Agenda
1.  Welcome
1.  Review agenda
1.  Review of the designs of IWXXM VONA and QVACI
    - IWXXM VONA:
        - Representation of a volcano:
            ```
            <iwxxm:MeteorologicalFeature .../>
                <gml:identifier .../>
                <iwxxm:issueTime .../>
                <iwxxm:originatingCentre>
                    <aixm:Unit .../>
                </iwxxm:originatingCentre>
                <iwxxm:phenomenonCategory>volcanicObservations</iwxxm:phenomenonCategory>
                <iwxxm:phenomenonTime .../>
                <iwxxm:phenomenon xlink:href="https://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANO"/>
                <iwxxm:phenomenonGeometry>
                    <gml:Point .../>
                </iwxxm:phenomenonGeometry>
                <iwxxm:phenomenonProperty>
                    <iwxxm:Volcano>
                        <iwxxm:name .../>
                        <iwxxm:IAVCEINumber .../>
                        <iwxxm:sourceElevation .../>
                        <iwxxm:activityStatus .../>
                        <iwxxm:lastVolcanicAshEmission .../>
                        <iwxxm:onsetTime .../>
                    </iwxxm:Volcano>
                </iwxxm:phenomenonProperty>
            </iwxxm:MeteorologicalFeature>
            ```
        - Representation of re-suspended volcanic ash:
            ```
            <iwxxm:MeteorologicalFeature .../>
                <gml:identifier .../>
                <iwxxm:issueTime .../>
                <iwxxm:originatingCentre>
                    <aixm:Unit .../>
                </iwxxm:originatingCentre>
                <iwxxm:phenomenonCategory>volcanicObservations</iwxxm:phenomenonCategory>
                <iwxxm:phenomenonTime .../>
                <iwxxm:phenomenon xlink:href="https://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANIC_ASH"/>
                <iwxxm:phenomenonGeometry>
                    <gml:LinearRing .../>
                </iwxxm:phenomenonGeometry>
                <iwxxm:phenomenonProperty>
                    <iwxxm:ResuspendedVolcanicAsh>
                        <iwxxm:height .../>
                    </iwxxm:ResuspendedVolcanicAsh>
                </iwxxm:phenomenonProperty>
            </iwxxm:MeteorologicalFeature>
            ```
        - Representation of a volcanic ash cloud:
            ```
            <iwxxm:MeteorologicalFeature .../>
                <gml:identifier .../>
                <iwxxm:issueTime .../>
                <iwxxm:originatingCentre>
                    <aixm:Unit .../>
                </iwxxm:originatingCentre>
                <iwxxm:phenomenonCategory>volcanicObservations</iwxxm:phenomenonCategory>
                <iwxxm:phenomenonTime .../>
                <iwxxm:phenomenon xlink:href="https://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANIC_ASH"/>
                <iwxxm:phenomenonGeometry>
                    <iwxxm:ElevatedLevel .../>
                </iwxxm:phenomenonGeometry>
                <iwxxm:phenomenonProperty>
                    <iwxxm:VolcanicAshCloudVerticalExtent>
                        <iwxxm:heightSource .../>
                        <iwxxm:movement .../>
                    </iwxxm:VolcanicAshCloudVerticalExtent>
                </iwxxm:phenomenonProperty>
            </iwxxm:MeteorologicalFeature>
            ```
        - Representation of the VONA collection:
            ```
            <iwxxm:VolcanoObservatoryNoticeForAviation ...>
                <gml:identifier .../>
                <iwxxm:boundingPeriod .../>
                <iwxxm:boundingVolume .../>
                <iwxxm:phenomenaList xlink:href="http://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANO"/>
                <iwxxm:phenomenaList xlink:href="http://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANIC_ASH"/>
                <iwxxm:issueTime .../>
                <iwxxm:originatingCentre>
                    <aixm:Unit .../>
                </iwxxm:originatingCentre>
                <iwxxm:phenomenonCategory>volcanicObservations</iwxxm:phenomenonCategory>
                <iwxxm:phenomenonTime .../>
                <iwxxm:feature>
                    <!-- Representation of a volcano or re-suspended volcanic ash -->
                </iwxxm:feature>
                <iwxxm:feature>
                    <!-- Representation of a volcanic ash cloud -->
                </iwxxm:feature>
                <iwxxm:starteOrRegion .../>
                <iwxxm:noticeNumber .../>
                <iwxxm:currentColourCode .../>
                <iwxxm:previousColourCode .../>
                <iwxxm:contacts .../>
                <iwxxm:remarks .../>
                <iwxxm:nextNotice .../>
            </iwxxm:VolcanoObservatoryNoticeForAviation>
            ```
    - IWXXM QVACI:
        - Representation of a volcano (same as IWXXM VONA), with iwxxm:IAVCEINumber, iwxxm:sourceElevation, iwxxm:activityStatus, iwxxm:lastVolcanicAshEmission and iwxxm:onsetTime as optional items
        - Representation of a volcanic ash cloud:
            ```
            <iwxxm:MeteorologicalFeature .../>
                <gml:identifier .../>
                <iwxxm:issueTime .../>
                <iwxxm:originatingCentre>
                    <aixm:Unit .../>
                </iwxxm:originatingCentre>
                <iwxxm:phenomenonCategory>volcanicForecasts</iwxxm:phenomenonCategory>
                <iwxxm:phenomenonTime .../>
                <iwxxm:phenomenon xlink:href="https://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANIC_ASH"/>
                <iwxxm:phenomenonGeometry>
                    <iwxxm:ElevatedVolume .../>
                </iwxxm:phenomenonGeometry>
                <iwxxm:phenomenonProperty>
                    <iwxxm:VolcanicAshCloudConcentration>
                        <iwxxm:ashDensityCategory .../>
                        <iwxxm:ashDensityEqualsOrExceeds .../>
                    </iwxxm:VolcanicAshCloudConcentration>
                </iwxxm:phenomenonProperty>
            </iwxxm:MeteorologicalFeature>
            ```
        - Representation of the QVACI collection:
            ```
            <iwxxm:QuantitativeVolcanicAshConcentrationInformation ...>
                <gml:identifier .../>
                <iwxxm:boundingPeriod .../>
                <iwxxm:boundingVolume .../>
                <iwxxm:phenomenaList xlink:href="http://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANO"/>
                <iwxxm:phenomenaList xlink:href="http://codes.wmo.int/49-2/MeteorologicalFeature/VOLCANIC_ASH"/>
                <iwxxm:issueTime .../>
                <iwxxm:originatingCentre>
                    <aixm:Unit .../>
                </iwxxm:originatingCentre>
                <iwxxm:phenomenonCategory>volcanicObservations</iwxxm:phenomenonCategory>
                <iwxxm:phenomenonTime .../>
                <iwxxm:feature>
                    <!-- Representation of a volcano (position, name, and may be IAVCEI Number too) -->
                </iwxxm:feature>
                <iwxxm:feature>
                    <!-- Representation of a volcanic ash cloud -->
                </iwxxm:feature>
                <iwxxm:feature>
                    <!-- More volcanic ash clouds -->
                </iwxxm:feature>
                <iwxxm:dispersionModelInitialisationTime .../>
                <iwxxm:dispersionModelSourceElevation .../>
                <iwxxm:dispersionModelAshCloudHeight .../>
            </iwxxm:QuantitativeVolcanicAshConcentrationInformation>
            ```
- Real life examples are available ([vona-A7-1.xml](https://github.com/wmo-im/iwxxm/blob/999f525cea173ecdf48023d9a4a6163be19f70de/IWXXM/examples/vona-A7-1.xml) and [qvaci-Example.xml](https://github.com/wmo-im/iwxxm/blob/999f525cea173ecdf48023d9a4a6163be19f70de/IWXXM/examples/qvaci-Example.xml)).
- It is interesting to see the description of an area of re-suspended ash source only involves an average height of the ash field but not the lower and upper boundaries.  It might be worth to have at least the upper boundary as an optional reporting item in case the vertical extend of this source is significant?
- Note that the geometry of a volcanic ash cloud in VONA (which only contains vertical extent) is different from that in a QVA (which is a 2.5D volume).  Ditto the associated properties (iwxxm:heightSource + iwxxm:movement Vs iwxxm:ashDensityCategory + iwxxm:ashDensityEqualsOrExceeds).  It would be interesting to see if the two can be generalized into a single representation without violating the VONA TAC template.
- Another point is that gml:identifier uniquely identifies a VONA message, QVACI message, as well as the volcano, re-suspended volcanic ash and volcanic ash cloud.  Theoretically, online systems can be set up to provide messages or WxObjects using a URL with the gml:identifier as the filtering parameter.  WG-MOG may want to determine how gml:identifier is created for the messages and WxObjects.  Initial thoughts on definitions of codeSpace include:
    - VONA:
        - http://vona/centre/[name_of_observatory]  <-- for use with the VONA collective
        - http://vona/volcano  <-- for use with the volcano object
        - http://vona/volcanic_ash_cloud  <-- for use with re-suspended ash cloud and observed ash cloud object
    - QVACI:
        - http://qvaci/centre/[name_of_VAAC]  <-- for use with the QVACI collective
        - http://qvaci/volcano  <-- for use with the volcano object
        - http://qvaci/volcanic_ash_cloud  <-- for use with the forecast ash cloud object

## Discussions and actions


## Attendees
*   BL Choy
*   Paula Acethorp