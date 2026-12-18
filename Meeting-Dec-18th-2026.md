# Participants

* Philipp Ahmann (Host)
* Victor Lu
* Daniel Weingaertner
* Tu Thanh Nguyễn
* Wendi Urribarri
* Nicole Pappler

# Regrets

# Previous participants

* Philipp Ahmann (Host)
* Victor Lu
* Nicole Pappler
* Wendi Urribarri
* Daniel Weingaertner
* Simone Weiss
* Hugo Cornelis
* Karen Bennet
* Pawel Wodnicki
* Manjushree Sathyanathan
* Oscar Slotosch
* Tu Thanh Nguyen
* Girish
* Ivan Perez
* Olivier Charrier
* Hiroaki Shigehara
* Sebastian Hetze
* Roberto Paccapeli
* Eric Laurin
* Fadi Labib
* Mikel Azkarate
* Deena
* Naga (Timesys/Lynx)

# Topics & Notes

## Action items from last meeting(s)

- AI-Daniel W. and AI-Ivan will create a spread sheet for Linux
- AI-Nicole will create a spread sheet for Zephyr (TODO: next meeting check if this is down to Kate)
  - Kate mentioned interest in filling the spreadsheet for Zepyhr, received via Wendi
- AI-Philipp: Check with Paul where "definition of Quality" in OSEP-WG is leading to.
  - Philipp still needs to join meeting and discuss with Paul. Maybe OSS EU is a good time to continue.
- AI-Philipp: Align to have the survey also as LinkedIn post and for OSS Japan
  - LinkedIn Post done: https://lnkd.in/p/eaDtcx_v
  - OSS Japan pending
  - Next year check if there are more responses.
- AI: Create a plan on the technical initiative proposal how to resolve bottlenecks 

## Bring maturity levels to md/Sara
- How should it look like? 
- Fields, types, attributes?
- Simone said she wants to prepare a draft, so Philipp will check with her, if she already has a draft. Otherwise he will pick it up.

## Add navigation to practices
- https://github.com/elisa-tech/lighthouse-oss/pull/16
- Wendi left review comments which Philipp will integrate in the coming days.
- All findings are good and valid, so need to be addressed.

## Open Source Safety Critical Landscape

- https://github.com/elisa-tech/wg-systems/pull/18
- Ready to merge.
- Added comment that Philipp checks the safety critical BoF from Japan and creates follow up issues eventually.


## AoB
- **One of coming meetings:** How is the checklist fitting to what Arthit is already doing/planning for AI parts. Where can both sides benefit? 
- What should be in scope for Functional Safety compared to Cyber Security -> Question in Discord
  - CVSS v4.0 has an optional Safety metric for cases where exploitation could injure someone. See 4.2.1 Modified Base Metrics and Safety, also 5.1. Safety (S)...
  - How do you tell what is a security and what is a safey issue?
  - Impact analysis: How does the issue impacts you? Performance, risk to human, security.
  - Risk and impact analysis may be very similar for safety and security. Analyze from the system you are running it on. Not standalone.
  - Safety issues are a weakness of the system itself while in Security there is typically an external attacker involved.
  - Vulnerability is something build in the system. A Weakness already comes in the design phase. 
  - General comment: "[CWE - CWE-1446: CWE Grouping: Weaknesses That are Specific to AI/ML Technology (5.0)](https://cwe.mitre.org/data/definitions/1446.html) As of CWE 4.20, it is still difficult to distinguish common AI/ML related attacks from the underlying weaknesses…….Since AI/ML is frequently derived from repositories of software that consume AI/ML components - many public reports of AI/ML vulnerabilities **ultimately result from commonly-occurring weaknesses that appear in most kinds of software**. 
There are several weakness-focused research efforts within the industry, but these efforts are still in the early stages."
    - "most kind of software" also implies that what we see now publicly in OSS projects will be the same for proprietary closed source software. 
    - Model and context also need to be looked at for AI/ML related attacks and overall work. 
  - Often looking into vulnerabilities/weakness in security comes into a reactive mode. From safety looking into it earlier is a shift left for safety and security analysis. 
  - https://openssf.org/projects/openvex/ -> Victor was introducing ELISA to the working group. Pre-assessment and analysis can be really beneficial for security aspects with the shift left.
  - CVSS framework based score for safety as an indicator could be interesting for e.g. the kernel community and increase the likeliness to do changes.
  - The topic can have a strong relation to **OSEP WG** activities as well.
  - May even be a topic valuable to be discussed in a **TSC meeting**.
  - In 2027 Igor (maybe with support from Simone) will prepare an ELISA blog about safety is not same as security.
- **Next meeting: Jan 15th 2027. Meeting Jan 1st gets cancelled.**
  - **Wendi would like to bring up a few more things after looking into gcc and make some proposals e.g. on splitting some practices and rework (similar like GOV-007 was to be updated while reviewing against a project).**
  - Decide if we want to pull in or shift the meeting from Jan 29th (FOSDEM) at the meeting of Jan 15th.

***

**Helpful links**


* Repository: https://github.com/elisa-tech/lighthouse-oss/
* Location of meeting minutes: https://github.com/elisa-tech/lighthouse-oss/wiki
* GDrive: https://drive.google.com/drive/folders/1MRq7-5fnGnB4Ve3pJn0coD4XeOMT_rbl
* Mailing list: https://lists.elisa.tech/g/lighthouse
* Discord: https://chat.elisa.tech

***