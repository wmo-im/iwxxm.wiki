## Details
2026-Mar-18, 10:00-11:30 UTC, Microsoft Teams

## Agenda
This is a follow-up meeting to address the issues identified with current HWIS requirements specifications and to explore possible solutions.

## Salient Discussion Points
**(Extracted from the draft notes of meeting for sharing of topics of interest only.  They should not be considered as decisions of the group)**

The meeting was held to review the current HWIS specification, with particular focus on data formats, metadata requirements, and representation of hazardous weather parameters. The discussion aimed to clarify technical inconsistencies identified during MRAD/5 and to ensure the specification remains compatible with both contributor and integrator capabilities, while meeting user needs.

### Metadata and identification fields
It was discussed that the specification should clarify the use of metadata identifying the source of the data. In particular, there may be a need to define both the originating centre and the integrating centre within the metadata structure.
While end users may primarily require information about the integrating centre, the integrator must also be able to identify the contributing centre from which the data was received.

It was agreed that metadata definitions should be aligned across different data formats, including IWXXM and gridded formats, to ensure consistency as well as the potential need for consumers to pass data in one format or the other due to different constraints in different use cases.

### Alignment with existing WAFS specifications
The group noted that, where possible, HWIS requirements should align with existing WAFS practices to avoid unnecessary divergence.

One example discussed was the vertical extent of the forecast domain, where HWIS currently indicates a lower upper limit than WAFS. It was considered preferable to maintain consistency with WAFS unless there is a clear operational reason not to do so.

### Data formats for gridded information
The discussion considered which formats should be supported for gridded data exchange.

NetCDF was identified as a flexible format with stronger metadata capability, while GRIB2 remains widely used, particularly within WMO and WAFS systems.

While it surely benefits interoperability by mandating a single format, it was recognised that contributors, integrators, and consumers may have different technical constraints, and therefore the specification should allow flexibility as well as consideration for less capable formats (a more extreme example is GeoTIFF) to carry data at this stage.

Trials should be used to determine the most suitable operational approach.

### Use of gridded data Vs polygon objects
Grid and polygon are different ways of describing spatial distribution of a parameter of interest.  Grid works better with continuous parameters such as wind, temperature and turbulence in EDR while polygon works better with ranges and categories.  Having said that, it is possible for grid to carry categories and polygon to carry continuous parameters but operations will become trickier in these situations (e.g. how can one determine the boundary of category ‘1’ in a grid when interpolation does not make sense?).

End-user applications, including EFB systems, may prefer raw gridded data so that hazard thresholds can be applied according to aircraft type or operator requirements.

Polygon representations may still be useful for certain operational products, but these can be derived from gridded data where appropriate.  Again one should consider the potential need for consumers to pass data in one form or the other due to different constraints in different use cases.

The specification should therefore support both representations, with the final balance to be confirmed through trials.

### Continuous Vs categorical parameters
The meeting noted an important distinction between continuous variables and categorical or discrete variables.

Continuous parameters (such as EDR) can be interpolated and merged more easily in gridded form, while categorical parameters (such as icing severity categories) are more difficult to integrate using purely gridded methods.

This has implications for how different hazards should be defined in the specification and may require different handling for different phenomena.

### Representation of CB Cloud
It was noted that the current requirement referring to **percentage of CB** coverage may not be suitable for gridded data.

The term “coverage” is difficult to interpret when applied to grid cells and may lead to ambiguity.

It was suggested that CB should instead be represented as **occurrence of CB**, using a binary indicator, with probability used as a separate attribute.

This approach would allow consistent use for both gridded and polygon representations. [Post meeting note: Choy suggest if one considers it important to have a consistent two-way conversion between grid and polygon we will probably need to define clearly how to convert **occurrence of CB** which is 0 or 1 in grid cells to **percentage of CB coverage** which is between 0 and 1 in an attribute to a polygon].

### Use of probability
The use of probability fields was discussed, particularly whether probability should remain optional.

It was noted that if probability is not provided, systems may assume that the phenomenon is occurring with certainty [AI hallucination?], which could lead to incorrect interpretation.

It was therefore suggested that probability should be mandatory where the phenomenon is included, with defined increments to ensure consistent interpretation by automated systems.  [Post meeting note: Choy learnt that it used to be a decision of WG-MRAD to have probability optional and the team may want to find this out as necessary.  From representation perspective it is important to have a clear indication that if probability is not provided should occurrence of the phenomenon involved has a default probability (e.g. 50% or may be certainty?) or undefined, as this affects interpretation of the information provided].

### Hazard severity representation
For turbulence, the use of numerical values such as EDR was considered preferable to legacy categorical terms (MOD/SEV), as numerical values are independent of aircraft type and allow user-specific interpretation.

For icing, it was recognised that numerical categorisation may still be required, as no universally accepted continuous parameter currently exists. **Need to indicate that consumers should not interpolate but use the values as they are**.  

Further review of existing WAFS and other methodologies was considered necessary before finalising the icing specification.

### Integration considerations
It was noted that the specification should avoid imposing requirements that may be too restrictive for potential integrators.

Different integrators may have different technical capabilities, and excessive constraints could discourage participation during the trial phase.

It was therefore agreed that the specification should define preferred approaches while allowing flexibility during trials.


## Next Steps
* Review CB cloud representation and revise specification wording.
* Review probability field requirements and clarify whether mandatory.
* Review vertical extent limits and align with WAFS where appropriate.
* Clarify metadata requirements for originating and integrating centres.
* Based on metadata requirements identify best supporting data formats for trials (NetCDF / GRIB2 / IWXXM).  [Post meeting note: Choy suggest the team may also want to consider whether they want to allow passing data in less capable formats by say less capable contributor/integrator/consumer].
* Update specification text before WG-MRAD/6 meeting.


## Next Meetings
N/A.


## Invitees / Attendance
Name | Country/Affiliation | Attendance
-- | -- | :-:
Boon-leung CHOY | Hong Kong, China | X
Ashwin NAIDU | BoM | X
Clemens WEIDEMANN | EUROCONTROL | 
Graham RENNIE | IATA | X
Jiska MANICUS | IATA | X
Tom HELMS | FAA | X
Jeffrey OSIENSKY | FAA | X
James SHAPLAND | UKMO | X