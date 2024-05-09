2024-04/05

Canceled a couple calls due to conference conflicts
Primarily discussing slides for an automotive privacy architecture workshop to be hosted by COVESA with goal of launching a more robust activity


2024-03-27

Logistics and start of recommendations outline

Asked to contribute to counter argument against OEMs as custodians of data instead of trusted third parties

Anomaly detect across vehicles by third parties (more sets of eyes) can alert probes, compromises, potential sleeper vehicles

OEMs have positioned themselves as custodian/guardian to protect security and privacy

Individuals and fleets are cross brand

Higher end cars tend to have better privacy - privacy is not a luxury solely for the rich

Chinese vehicles entering the market is raising concern about trusting OEM alone with data

FCC effort to get control over connected vehicle data transmission - apply the same ban used for regulating other communications to protect people from stalking

No major data breech to date - a matter of when not if


2024-03-14

Philippe's presentation of 360andme solution

Ted reports on conversation with GM, OEM hesitation to go with Web ID for profile [COVESA Common Vehicle Interfaces - Profile Use Cases](https://wiki.covesa.global/display/WIK4/Common+Vehicle+Interfaces+-+Use+Cases)

Ansgar report 

2024-03-07

We focused on FCC input on the Safe Connection Act, OEM perspective and starting on a best practices document in addition to the privacy profile idea.

The response deadline to the FCC letter to the industry has concluded, [asking explicitly for telcos and auto manufacturers to provide comment](https://docs.fcc.gov/public/attachments/DOC-399695A1.pdf) in addition to the public comments received regarding the Safe Connection Act.

They can be accessed through the [FCC’s Electronic Comment Filing System](https://www.fcc.gov/ecfs/search/search-filings/results?q=(Supporting%20Survivors%20of%20Domestic%20and%20Sexual%20Violence)) by searching in the FCC’s proceeding, Supporting Survivors of Domestic and Sexual Violence, Docket No. WC 22-238.

Outcome is unclear for any decision on moving forward on enforcement actions or potential exception for auto manufacturers, timeline likely would be August or September if not sooner.

2024-02-29

Summary of activity to date, automotive industry, overwhelmed with change EV, AV, connected vehicles, data services... 

OEM response to eg Proxy Re-Encryption so far has been seeing it as "overkill" and wanting to keep it simple, need to convince them the thinking is flawed and a common (across OEM), complete solution is essential.

Discussion of a few OEM and where they seem to be in their thinking

Privacy Profile (on web and smartphone) idea

Need to work collectively on an argument (whitepaper and/or pitch deck) to OEM on the problems around privacy to persuade them towards a better solution for the industry. Suggest using github wiki to crowd source editing from this group, start with outline. Comprised of business and legal arguments along with potential technical solution description. It may be useful to get some initial feedback before working on PoC in COVESA.

A workshop series, once a month recorded for review/catchup, with individual proposals based on their solution including discussion on how to combine them to create a cohesive ecosystem. Participants in this group should reach out to other efforts, get them to work with us.

2024-02-22

Mostly a continuation of privacy profile idea and outreach

2024-02-15
* Administrivia 
  * Ted filling in as chair, willing to continue or step aside as group prefers. Will send email to group mailing list to choose chairs. Asked Ansgar if he is willing to be a co-chair and described modest time demand.
* Focus Areas
  * OEM need to ensure they can do OTA updates to privacy settings to keep pace with changing regulations
    * Inability should result in deprecation of data collection even though it means reduction of user services/features - may be complicated legally - see section 5 of FTC act
  * Client (smartphone and/or online profile) application can have preferred privacy settings. This can be used for shared vehicles, rental, personal etc. paired through wifi, bluetooth, usb or the web
    * Does this exist in browsers? - ask Nick D, Rigo W
      * Opt out is limited GlobalPrivacyControl.org - only one legally recognized by California, Colorado and EU
      * More often in browser extensions
        * Philippe has a prototype to automate opting preferences for website cookies based on history 
    * Web profile can be shared by individual with eg a rental company and they can send directly to capable vehicle instead of requiring pairing
    * Develop idea further and present to OEMs for feedback - Ansgar and Ted to reach out to OEM contacts
    * If there are multiple parties in the vehicle with conflicting policies, which prevails? (most restrictive/minimalistic, how to determine? or only allow one to be paired) - ask Niclas G
      * Streamline pairing, painful and often requires vehicle to be stopped to complete - improve UX
        * Research how to do without incurring risk from promiscuous pairing - leaking of sensitive information could be a result
        * Similar issue likely exists for IoT - ask Dave R and Kaz A
      * Some OEM already allow multiple devices to pair (wifi presumably not BT) for infotainment purposes
    * OEM often willing to respond to data segregation/deletion requests citing the shared nature so having a clear identifier (not necessarily name of the individual) for the operator (or human in charge of AV for the trip)
    * Colorado department of law and alliance of automotive innovation require opt out for eg advertising
    * Can be applicable to passenger in ride share situation
    * Would require uniform adoption across OEM (or enough initially to persuade the others to add similar to ABS)
    * Web interface should be required as well to allow individuals to be able to eg erase personal data stored on a given vehicle after they are done using it. Complicated wrt timing - vehicle may be assigned to someone else, could use time range parameters 
  * Driver Monitoring System (DMS) - ensure assessments as most do and not video/photos (higher bandwidth and cloud storage, plus increased privacy concerns) sent off the vehicle
    * Facial recognition as a factor of authentication on smartphones is not far off to be available in vehicles - combined with Digital Key?
      * Can also be used with the consent pairing
  * Any biometrics should not be stored on the vehicle, purged on rentals and strong encryption on personally owned vehicles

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