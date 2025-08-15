## Details
2025-Aug-14, 12:00-13:00 UTC, Webex

## Agenda
This is a kickoff discussion on how to proceed with the development of IWXXM schemas for AMOIS and AMFIS.


## Notes
1. Choy presented some initial thoughts as well as inputs and advises anticipated from other experts (see [slides](https://github.com/user-attachments/files/21782670/Early.discussion.on.IWXXM.for.AMOIS.and.AMFIS.pdf)).
2. The planned schedule to have the first IWXXM schemas published by Q1 2026 for testing is good enough.
3. Salient points discussed:
   * iwxxm:MeteorologicalFeature (WxObject) is the container of a single meteorological phenomenon which is expected to be the smallest transportable entity in IWXXM format.  To allow it to be used standalone it comes with descriptors like issuing organization, time, etc.
   * In developing AMOIS and AMOFS we need to develop property descriptors for each phenomenon, and check if the current predefined geometric descriptions are enough.
   * Property descriptors should cover (i) representation of the phenomenon, (ii) (as necessary) metric (e.g. unit of measure), (iii) (as necessary) procedure in arriving at the represented data (e.g. for observations the averaging period), (iv) (as necessary) probabilistic information, (v) (as necessary) spatial/temporal variations (e.g. timeseries), etc.
   * iwxxm:MeteorologicalFeatureCollection is the container of a collection of WxObjects with a list of descriptors specific to the collection.  It mimics an existing product (e.g. METAR, Local Routine Report (LRR), etc.).  IWXXM VONA is a good example.
   * Participants had different views regarding the what collection should look like for AMOIS and AMFIS.  In particular:
      * In METAR it is understood that meteorological parameters reported a site is supposed to be representative of the conditions of the whole aerodrome so to speak.  If there is a METAR-like collection it is a natural choice for the geometric descriptor in the contained WxObjects to be the aerodrome, and if one want to also mention the location of the sensor in a separate geometric descriptor under the property descriptor.  In other words:
         ```
         <iwxxm:MeteorologicalFeatureCollection>  <-- A METAR-like collection
            <iwxxm:feature>
               <iwxxm:MeteorologicalFeature>
                  <iwxxm:phenomenonGeometry/>  <-- Covering the whole aerodrome
                  <iwxxm:phenomenonProperty/>  <-- In case the location of the sensor is needed it will be included as an entity under property
               </iwxxm:MeteorologicalFeature>
            </iwxxm:feature>
            <iwxxm:feature/>  <-- Other WxObjects with geometry covering the whole aerodrome
         </iwxxm:MeteorologicalFeatureCollection>
         ```
      * Choy's question is, will there be a chance that an AMOIS collection will include both METAR-like and LRR-like WxObjects in a single collection?
         ```
         <iwxxm:MeteorologicalFeatureCollection>  <-- An AMOIS collection
            <iwxxm:feature/>  <-- A WxObject representing condition of the whole aerodrome
            <iwxxm:feature/>  <-- A WxObject representing condition at the TDZ
         </iwxxm:MeteorologicalFeatureCollection>
         ```
      * In case a single sensor (let's call it A at the moment) is being used to provide both aerodrome and TDZ information, and its location is being included too, it would be interesting to see:
         ```
         <iwxxm:MeteorologicalFeatureCollection>  <-- An AMOIS collection
            <iwxxm:feature>
               <iwxxm:phenomenonGeometry/>  <-- A WxObject representing condition of the whole aerodrome
               <iwxxm:phenomenonProperty/>  <-- Location of sensor A
            </iwxxm:feature>
            <iwxxm:feature>
               <iwxxm:phenomenonGeometry/>  <-- A WxObject representing condition at TDZ
               <iwxxm:phenomenonProperty/>  <-- Location of sensor A
            </iwxxm:feature>
         </iwxxm:MeteorologicalFeatureCollection>
         ```
   * Further discussions with experts in WG-MRAD will be required to confirm how to realize the "representative (coverage)" concept in IWXXM which is implicit in TAC and legacy IWXXM messages.
   * The possibility for a collection to have WxObjects with different issuing centres had been discussed in other occasions and was thought to be useful for an HWIS integrator to issue consolidated HWIS WxObjects in an IWXXM collection of its responsible region.
   * With AFS a message prepared and disseminated by a producer is what a consumer received and consumed.  The situation is similar for pub/sub pattern over SWIM.  For req/rep the situation is a bit different, as a server can do whatever processing it can and gives something different from the original message the producer prepared to the consumer.  This leads to the situation that the message prepared by a producer are not necessary the same message retrieved by a consumer under req/rep.  Choy hopes that WxObject is the smallest entity to be provided in a SWIM MET information service, which technically also allows providers to claim their information services are providing IWXXM compliant outputs.  We may also want to explore if automatically generated IWXXM collection is allowed and whether we want to provide guidance on that.
   * Regarding the physical representation of data (a timeseries of data in a WxObject, or a timeseries of WxObjects each of which carry only a single data point, as well as the SWA spatial coverage representation) may depend on use cases.  Industrial (i.e. software developer) and consumer input may be relevant in making relevant design choices.


## Actions
Choy to continue prepare the SN for discussion in upcoming MIE/13 and for further review by WG-MRAD experts.  He will also contribute to the IP Becky is preparing for the workshop in MIE/13.


## Next Meetings
Not scheduled.


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | :-:
Boon-leung CHOY | Hong Kong, China | X
Bill Maynard | Canada | X
Tim Hailes | Australia | X
Rosalind Lapsley | EUROCONTROL | X
Dirk ZINKHAN | Germany | X
Joonas Eklund | Finland | X
Rebecca Kotten | United States | X
Tom Helms | United States | X
Amanda Hoprich | United States | X
Maluta Tshifaro | South Africa | 
Shan CAO | China | X
Sunny CHAN | Hong Kong, China | X