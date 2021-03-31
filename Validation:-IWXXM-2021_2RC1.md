--- Work in progress ---

# Reasons and requirements for having the new release

1. Known issues discovered since the publishing of IWXXM 3.0.0 (see the [Known Issues](https://github.com/wmo-im/iwxxm/wiki/Known-Issues) for details).
2. Amendments 79 and 80 to ICAO Annex 3 (see the [Impact Analysis](https://github.com/wmo-im/iwxxm/wiki/IA-2019_01) for details).

# Mind maps of the proposed changes

## METAR/SPECI

1. **Amendment 79:** TAC template elements "Surface wind", "Visibility", "Runway visual range", "Air and dew-point temperatures", "Pressure values", "Recent weather" and "Sea-surface temperature ad state of the sea or significant wave height" and _Note 12: When a meteorological element is temporarily missing, or its value considered temporarily as incorrect, it is replaced by "/" for each digit of the abbreviation of the text message and indicated as missing for its IWXXM version._  

   **Implementation:** All of the respective IWXXM elements are already capable to have nil values and nilReasons.  No change to the information model is required.

2. **Amendment 79 and 80:** TAC template element "State of the runway" removed in Amendment 79 but delayed to Nov 2021 in Amendment 80.

   **Implementation:** iwxxm:AerodromeRunwayState is optional so even though it has been delayed not to be reported until Nov 2021 there is no urgency to remove it by then; it is proposed to be removed in a subsequent IWXXM update after Nov 2021.

3. **Amendment 79:** TAC template element "Trend forecast" and _Note 17: Number of change indicators to be kept to a minimum in accordance with Appendix 4, 2.2.1, normally not exceeding three groups._

   **Implementation:** Currently iwxxm:MeteorologicalAerodromeObservationReport/trendForecast has a multiplicity of [0..3] which may be too restrictive that what is being required.  It is proposed to relax the multiplicity to [0..*] (See [revised UML diagram](https://user-images.githubusercontent.com/30064374/113086953-42f12300-9215-11eb-9fd0-b3ffe90f224b.png)).

4. **Issue [#203](https://github.com/wmo-im/iwxxm/issues/203):** Guidance on R/SNOCLO appears to be incompatible with IWXXM.nilReasonCheck.

   **Implementation:** It is proposed to indicate in the TAC-to-XML Guidance that iwxxm:runwayState shall be NIL with nilReason 'http://codes.wmo.int/common/nil/inapplicable' for SNOCLO. There will be no change to the schema, just the documentations.

## TAF

1. **Issue [#233](https://github.com/wmo-im/iwxxm/issues/233):** Attribute cloudAndVisibilityForecast in MeteorologicalAerodromeForecast in TAF should be optional.

   **Implementation:** It is proposed to make attribute cloudAndVisibilityOK in MeteorologicalAerodromeForecast in TAF optional (See [revised UML diagram](https://user-images.githubusercontent.com/30064374/113087103-8350a100-9215-11eb-8211-f08982011fe9.png)).

## SIGMET

## AIRMET

1. **Issue [#206](https://github.com/wmo-im/iwxxm/issues/206):** AIRMET is unable to represent "ABV" for TAC template element "Phenomenon".

   **Implementation:** .

## Tropical Cyclone Advisory

1. **Amendment 79:** TAC template element "Observed CB cloud" can be nil.

   **Implementation:** The respective IWXXM element is already capable to have nil values and nilReasons.  No change to the information model is required.  It is proposed to update the TAC-to-XML Guidance to include appropriate use of nilReason 'http://codes.wmo.int/common/nil/inapplicable' for iwxxm:cumulonimbusCloudLocation.

2. **Amendment 79:** TAC template element "Changes in intensity" was introduced to indicate changes of maximum surface wind speed at time of observation.

   **Implementation:** It is proposed to add a new XML element iwxxm:intensityChange of simple type with enumeration values "NO_CHANGE", "WEAKEN" and "INTENSIFY" to indicate the change (See [revised UML diagram](https://user-images.githubusercontent.com/30064374/113087248-d4609500-9215-11eb-841a-97a88370dea5.png)).

3. **Issue [#166](https://github.com/wmo-im/iwxxm/issues/166):** The TAC elements "Forecast of centre" and "Forecast of maximum surface wind" could be nil under certain situations.

   **Implementation:** It is proposed to make iwxxm:tropicalCyclonePosition and iwxxm:maximumSurfaceWindSpeed in the forecast part of the Tropical Cyclone Advisory nillable and when nil with a nilReason of 'http://codes.wmo.int/common/nil/inapplicable'.  The TAC-to-XML Guidance should be revised accordingly (See [Revised UML diagram](https://user-images.githubusercontent.com/30064374/113087404-1e497b00-9216-11eb-99a8-8f13e0ffc0d5.png)).

## Volcanic Ash Advisory

1. **Amendment 79:** TAC template elements "State or region" and "Summit elevation" can be "UNKNOWN".

   **Implementation:** To represent "UNKNOWN" for "State or region" it is proposed to enter text "UNKNOWN" directly into iwxxm:stateOrRegion.  For "Summit elevation", as it corresponding XML element iwxxm:summitElevation has a type of iwxxm:LengthWithNilReason, it is proposed to represent "UNKNOWN" by making the XML element nil with nilReason 'http://codes.wmo.int/common/nil/unknown".  In either cases the TAC-to-XML Guidance should be revised accordingly (See [revised UML diagram](https://user-images.githubusercontent.com/30064374/113087738-d9721400-9216-11eb-9ec3-b1595cdb841d.png)).

2. **Amendment 79:** TAC template element "Summit elevation" can report a text string "SFC".

   **Implementation:** Change WITHHELD. ICAO METP WG-MOG IAVW Work Stream Lead had confirmed that it was ANC who made the last minute change to represent re-suspended ash with "SFC" instead of 0 m.  It is understood that VAACs will not use "SFC" for the time being.  The work stream will also submit an Annex 3 change request for the upcoming Amendment 81 to (i) remove the use of "SFC", (ii) extend this element to cover both elevation of summit or averaged height of re-suspended ash, and (iii) rename the element to "source elevation" to reflect a change of the information the element intends to carry.

3. **Amendment 80:** Examples to TAC template elements "Name of volcano", "Information source", "Eruption details" and "Remarks" have new text.

   **Implementation:** No change is required as all of the respective XML elements are of type iwxxm:StringWithNilReason and it doesn't matter the exact text string to be included.

## Space Weather Advisory

1. **Amendment 79:** TAC template element "Space weather effect and intensity" can have multiple effect and intensity of the space weather phenomena.

   **Implementation:** No change is required.  The respective XML element iwxxm:phenomenon has multiplicity [0..*] which is already able to accommodate multiple combinations of phenomena, effect and intensity.

2. **Amendment 79:** TAC template element "Observed or expected space weather phenomenon" can have multiple latitude bands.

   **Implementation:** No change is required.  The respective XML element iwxxm:region has multiplicity [1..*] which is already able to accommodate multiple latitude bands.

3. **Amendment 79:** TAC template element "Forecast of the phenomenon" can have multiple latitude bands.

   **Implementation:** No change is required.  The respective XML element iwxxm:region has multiplicity [1..*] which is already able to accommodate multiple latitude bands.

4. **Amendment 79:** TAC template element "Next advisory" should be able to indicate "will be issued by [time instant]".

   **Implementation:** No change is required.  The respective XML element iwxxm:nextAdvisoryTime is of type gml:TimeInstant which is able to present temporal concept either at or before the indicated time instant with GML attribute "indeterminatePosition" as below.  It is proposed to update the TAC-to-XML Guidance to reflect this representation:

```
    <iwxxm:nextAdvisoryTime>
        <gml:TimeInstant gml:id="uuid.ff02e4b5-e54c-4ec3-b34c-842229274727">
            <gml:timePosition indeterminatePosition="before">2016-11-08T07:00:00Z</gml:timePosition>
        </gml:TimeInstant>
    </iwxxm:nextAdvisoryTime>
```
   Note: GML is unable to represent the concept "on or before" a certain time instant.

## WAFS SIGWX Forecast

# UML diagrams and schemas/schematron rules

To be included.

# Examples for validation

To be included.

# Proposed release notes

```
=========================================
3.1-dev - TBA
=========================================
* Changes involving Amendments 79 and 80 to ICAO Annex 3
  * METAR/SPECI:
    * Modified the multiplicity of iwxxm:trendForecast to [0..*]
  * Tropical Cyclone Advisory
    + Added iwxxm:intensityChange to indicate changes of maximum surface wind speed at the time of observation
  * Modified iwxxm:ReportType to preparation for the introduction of WAFS SIGWX Forecasts 
  * Updated the content of TAC-to-XML-Guidance.txt (also from issues #107)
* Made iwxxm:tropicalCyclonePosition and iwxxm:maximumSurfaceWindSpeed in the forecast part of the Tropical Cyclone Advisory
  nillable (issue #166)
* Fixed the issue regarding the recommended nilReason for SNOCLO cannot pass Schematron validation (issue #203)
* Fixed the issue regarding AIRMET is unable to represent phenomenon CLD nnn/[ABV][n]nnnM (issue #206)
* Made attribute cloudAndVisibilityOK in MeteorologicalAerodromeForecast in TAF optional (issue #233)
* Allowed the use of xsi:nil="true" of some elements for a consistent representation of nil information (issue #241)
* Updated the code lists of iwxxm:AerodromePresentOrForecastWeather and iwxxm:SpaceWeatherLocation
```
