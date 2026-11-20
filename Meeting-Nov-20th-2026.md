# Participants

* Philipp Ahmann (Host)
* Victor Lu
* Wendi Urribarri
* Nicole Pappler
* Daniel Weingaertner

# Regrets

# Previous participants

* Philipp Ahmann (Host)
* Victor Lu
* Nicole Pappler
* Wendi Urribarri
* Daniel Weingaertner
* Hugo Cornelis
* Simone Weiss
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
- ~~**AI-Philipp:** Add the exida presentation to the lighthouse-sig and ELISA directory as references.~~
  - pdf: https://github.com/elisa-tech/lighthouse-oss/blob/main/docs/decks/presentations/2026-10-28-exida-symposium-philipp-ahmann.pdf
  - source: https://github.com/elisa-tech/lighthouse-oss/blob/main/docs/decks/2026-exida-symposium-philipp-ahmann-FINAL.pptx
  - pdf in directory: https://directory.elisa.tech/conferences/2026-10-28-exida-symposium-philipp-ahmann.pdf
- AI-Philipp: Align to have the survey also as LinkedIn post and for OSS Japan
  - LinkedIn Post done: https://lnkd.in/p/eaDtcx_v
  - OSS Japan pending
  - Next year check if there are more responses.
- AI: Create a plan on the technical initiative proposal how to resolve bottlenecks 

## Discuss issue #5 - Transfer spreadsheet to md

- Initial PR closed:  https://github.com/elisa-tech/lighthouse-oss/pull/12
- **Topic for this call:**
  - Which parts to add.
  - Who will improve where.
  - Anything to raise awareness and collect feedback?
- Observation:
  - Some practices have evidences, where others miss link to literate
    - Would be also good to put evidences as "leading by example projects" to see it live
    - Improvement for later. Can **create a ticket** for it as action item
  - How to properly work with the checklist files. Do we need a Sara guide or some "clickable" Overview/cluster
    - Can we enhance the model to navigate to categories and overview with some more markdown elements?
    - Reason for this topic is accessibility/UX.
    - Wendi also addressed this in the PR review. This can be done later, but will be required. -> Simone will update as per the review.
- **AI:** One practice GOV-007 needs an update to match page 90, rather than page 85
  - https://researchrepository.ul.ie/server/api/core/bitstreams/0d6cbb03-e0f9-429e-8c4e-eaf551c6cb07/content
  - Open Source definition already includes aspects to improve quality. https://opensource.org/definition-annotated?utm_source=chatgpt.com
    - Use permissive licensing for resilience -> Approved Open Source Software license.
      - Make also a reference to OSI and eventually also to OSD to define what Approved means.
  - Also in the assessment of gcc which Wendi does, this ends up in modification of the practice.
- Next thing needed: Maturity levels. 
  - Then need the checklist that combines both. Automating the formatting of the checklist may become complicated.

## Open Source Safety Critical Landscape

- https://github.com/elisa-tech/wg-systems/pull/18
- Comments from meeting:
  - How to treat projects which are not fully free? -> Open Source needs to be base and product usage should be equivalent to the open source version. Example Ferrocene provides the source code and you can use it. Others may be more restrictive like SafeRTOS which is based on FreeRTOS, but is not accessible for everybody directly.
    - Handle: Mention where there is a downstream version. AutoSD as upstream with same code with downstream RHIVOS. Same with 
    - Add "Commercial support" as a label below the logo (like LF Energy did with "workgroup", "sandbox", etc.)
    - Provide respective descriptions in the project pages. Add additional links where fitting.
Ferrocene.
  - Typo in Ferrocene
- Feel free to suggest any change and improvement directly in the PR.


## AoB
- **One of coming meetings:** How is the checklist fitting to what Arthit is already doing/planning for AI parts. Where can both sides benefit? 

***

**Helpful links**


* Repository: https://github.com/elisa-tech/lighthouse-oss/
* Location of meeting minutes: https://github.com/elisa-tech/lighthouse-oss/wiki
* GDrive: https://drive.google.com/drive/folders/1MRq7-5fnGnB4Ve3pJn0coD4XeOMT_rbl
* Mailing list: https://lists.elisa.tech/g/lighthouse
* Discord: https://chat.elisa.tech

***