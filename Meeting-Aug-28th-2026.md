# Participants

* Philipp Ahmann (Host)
* Simone Weiss (first 15 minutes)
* Nicole Pappler
* Wendi Urribarri
* Arthit Suriyawongkul

# Regrets

# Previous participants

* Philipp Ahmann (Host)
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
- ~~AI-Nicole: We may want to consider AI as well. Active offer by Arthit Suriyawongkul to support us, as he is doing the same thing for AI as we do for OSS.~~
  - Closing this item as Arthit joined the meeting
- AI-Daniel: Reach out to Dirk Riehle to check if we can get university support.
  - Message dropped, will get more concrete once we know, if the technical initiative proposal is accepted by TSC.
- AI-Philipp: Check with Min about the OTH Regensburg who is our contact as Associate member.


## Discuss issue #5 - md templates
- From last meeting:
  - Having the first version there is important, as the XEN FuSa working group want to have access to the information.
  - It should be maintained in the GitHub repo and migrate from the spreadsheet.
  - Markdown to be structured that it can be transformed into a requirement specification like for Basil, StrictDoc, SPDX, ...
  - It will not be a markdown table.
  - We start with different markdown formats and keep the structure consistent so that we can transfer it on demand. 
  - Start with [OLD]Practices https://docs.google.com/spreadsheets/d/1jR0oGQpwJTdThJAOtWP70GrdWSz7K-ol84j5BWX2h8g/edit?gid=1945096738#gid=1945096738
- Simone prepared two proposals
- 1. sara-governance
  - fields/definition are handled in yaml
  - you can create coverage reports
  - you can give the markdown a structure by the yaml file.
  - requirements are structured as specified.
  - https://github.com/cledouarec/sara
  - Sara has similarity to strictDoc for some parts.
- 2. doorstop
  - doorstop has a gui.
- 3. strictDoc
  - now has native markdown support
  - grammar describes which fields need to be present
  - Use browser to take a look. 
- Simone liked "sara" a lot as it is "simple enough" and handy.
- With StrictDoc we would have the community near by. -> We know people, which can be a benefit. 
- Also we do not add a new dependency and some members already know it.
- Doorstop is not judged as appealing. 
- StrictDoc generates html which can be run in CI, so that we have a proper documentation based on our sources.
  - See plain example at: https://zephyrproject-rtos.github.io/reqmgmt/index.html
  - See integrated into Zephyr documentation here: https://docs.zephyrproject.org/latest/safety/safety_requirements/requirements_catalog.html
- AI: Check with Simone by next time, if the examples can be shared directly so that we can play with it.
  - Can be her GitHub or we offer some playground within ELISA lighthouse.
- What we need anyway is to transfer the spreadsheet into plain text either in "strictDoc" format or "sara" format.
  - Mapping between columns and rows would need to be created to match fields/properties/attributes in markdown.
  - Base on the example provided by Sara: https://github.com/cledouarec/sara/tree/main/examples/smart-home
  - Transfer the spreadsheet to a format
  - Benefit is that Sara language is still simply rendered in markdown (even within GitHub)


## Checklist flyer for OSS EU

- Create a checklist flyer which can be filled and thrown into a box as a response.
  - It can be used to explain what we do, also as a take along home and also to respond.
  - Have also the option what is wrong, missing, comment. 
  - Give context to the reader.
  - Use the markdown content as a base on how to create a readable document.
- **Discuss about details on the content and layout.** 
- Min mentioned it would be good to have something printable by Mid of September. (Worst case we print on our own)
  - Maybe use a QR code + short URL which points to the checklist, so that it can be filled out on PC or phone. 
- Short survey in presentation:
  - project worth assessing.
  - which practices are important. 
- **Can we take a screen to collect ideas via slido or similar?**

## AoB

- PR #4 closed
- **Next meeting:** How is the checklist fitting to what Arthit is already doing/planning for AI parts. Where can both sides benefit? 
- **AI:** review Wendi's two small PRs. #8 and #9
- Pick up topic from previous meetings:
  - https://github.com/elisa-tech/wg-osep/pull/59 comments:
  - The OSEP WG meeting clarified that the doc comes from the OSEP WG position and that upstream
    Linux has no sufficient evidences to support a systematic capability claim.
    However it seems that the direction taken lead to the only possible conclusion of applying
    ASIL decomposition and safety scope reduction of the Kernel baseline; while this is a valid
    conclusion in the short term, it risks to hide the long term goal work being done by other WG
    and by other projects (e.g. SPDX) to reduce the overall Linux technical debt and hence to allow
    other usage scenarios.
  - A.I.: Gab to write an email to both WGs mailing lists to see if/how we can address the concern above

***

**Helpful links**


* Repository: https://github.com/elisa-tech/lighthouse-oss/
* Location of meeting minutes: https://github.com/elisa-tech/lighthouse-oss/wiki
* GDrive: https://drive.google.com/drive/folders/1MRq7-5fnGnB4Ve3pJn0coD4XeOMT_rbl
* Mailing list: https://lists.elisa.tech/g/lighthouse
* Discord: https://chat.elisa.tech

***