--- Work in progress ---

# Reasons and requirements for having the new release

1. Known issues discovered since the publishing of IWXXM 3.0.0 (see the [Known Issues](https://github.com/wmo-im/iwxxm/wiki/Known-Issues) for details).
2. Amendments 79 and 80 to ICAO Annex 3 (see the [Impact Analysis](https://github.com/wmo-im/iwxxm/wiki/IA-2019_01) for details).

# Mind maps of the proposed changes

## METAR/SPECI

1. When a meteorological element is temporarily missing, or its value considered temporarily as incorrect, it is replaced by "/" for each digit of the abbreviation of the text message and indicated as missing for its IWXXM version.



# UML diagrams and schemas/schematron rules

# Examples for validation

{This should include a description of the background for change, the implementation and test samples used to demonstrate compliance to the requirements)

# Proposed release notes

```
=========================================
3.1-dev - TBA
=========================================
* Changes involving Amendments 79 and 80 to ICAO Annex 3
  * Volvanic Ash Advisory:
    * Modified iwxxm:summitElevation to allow reporting of SFC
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
