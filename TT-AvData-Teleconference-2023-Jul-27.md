## Details

2023-Jul-27, 13:00-14:00UTC, Webex

## Agenda
1.  Welcome
1.  Outcome of MIE/10:
    <br><img src="https://github.com/wmo-im/iwxxm/assets/30064374/863828fc-bc3d-4db5-827d-a9913a1f0a42" width=700/>
1.  Items for discussion:
    * In a recent discussion on the interoperability between WIS2 and (MET-)SWIM, there are several interesting findings (see [Draft Guidance on Technical Specification of WIS2](https://github.com/wmo-im/iwxxm/files/12112471/Guidance.on.technical.specification.of.WIS2-v2.pdf)):
        * The IT parts (infrastructure adopted, protocol used) are basically the same.
        * However the difference in underpinning concept (Resource Oriented Architecture (ROA) Vs Service Oriented Architecture (SOA)) made the configuration and operation of the two very different.
            * WIS2 has a Global Catalogue for users to search for datasets (resources) while SWIM has a Registry for users to search for information services (services).
            * WIS2 has a Global Cache containing datasets that can be retrieved via req/rep.  Dataset links are made available through Dataset discovery metadata (via Global Catalogue) as well as data notification messages (via Global Brokers with pub/sub).  This arrangement is similar to Tier 1 (B2B) exchange in MET-SWIM.
        * This doesn't mean that in SOA environment there is no need (or room) for resource discovery and exchange.  In previous discussions, the need of "MET Service Provider Registry" in addition to the SWIM registry (see [diagram](https://github.com/wmo-im/iwxxm/assets/30064374/8ec1e9c5-8dd2-41ad-b2d4-aaf3e0dcc2e9) was brought up.  This registry is in fact equivalent to the WIS2 Catalogue which contains information on available resources (datasets).
    * It seems that a natural way to move forward, is to retain both Tier 1 (B2B) and 2 (B2C) arrangements, with global exchange of legacy/core MET information through regional brokers in Tier 1, and direct access to providers' pub/sub and req/rep servers in Tier 2, in the end-state MET-SWIM environment.

## Discussions and actions
TBI

## Attendees
*   Matt Wagner
*   BL Choy