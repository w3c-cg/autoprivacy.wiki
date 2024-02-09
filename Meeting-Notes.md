2024-02-08
* Administrivia
  * Need to select chairs, Ted filling in initially. We should have two or more for better coverage
  * Differences between a W3C Working Group and Community Group
* Potential deliverables / scope for the group
  * Guidelines, leveraging existing (eg Spatial Data on the Web) where applicable with additional automotive perspective
* Focus Areas
  * Data ownership - who owns the data? OEM, owner, operator, passenger?
  * Erecting silos
    * OEMs are creating silos, islands with lack of consistent data models, interfaces, consistent individual profile (eg Decentralized ID), permissions, sticky policy etc stifling interoperability and robust data exchanges
    * Collected data not being protected, susceptible to breaches and massive exfiltration could result if hefty (EU, elsewhere) regulator fines
      * Solutions like proxy re-encryption need to be considered although the complexity/cost of establishing a deterrent for adoption - strong business argument needs to be made on liability 
  * User experience
    * Clear, concise GDPR compliant consent management UI
      * Complex edge cases such as minors (under 18 years old) operating vehicle who cannot legally give consent, must come from parent or guardian 
      * Privacy profile from web or paired device (smartphone) to handle alternate operators/passengers (AV MaaS) of a vehicle 
        * Seek collaboration from Apple/Google given wide adoption of Apple CarPlay and Android Auto
        * Can enable interesting use cases such as adding an individual's (not vehicle owner) insurance to a given trip
    * Ensure purge of any PII on rentals, MaaS service vehicles, vehicle resale/end of lease
    * [NJ law requiring dealers to offer purge service on resale, end of lease](https://pub.njleg.state.nj.us/Bills/2022/A5000/4723_R2.PDF)
  * Owner data rights, duty to inform operator of immutable data collection set by owner
  * Sensitive information leakage
    * Some data not encrypted during transfer
      * GNS chips send location information and additional data points back to cloud for more precise location calculation. Separate from OEM data collection
        * Should someone obtain identifier for specific GNS chip from vehicle, could track individual if backend breached or transmission intercepted


2024-02-01 kickoff
* Detailed introductions to get background, interest and expertise of individuals and organizations they represent
* Brief overview of COVESA/W3C work
** creating a common data model, API
** AOSP work and interest in forming a Consent Management project to leverage that UI
** Observations on complexities of auto industry, observed practices with respect to privacy