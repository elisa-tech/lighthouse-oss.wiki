# Participants

   * Philipp Ahmann (Host)

# Regrets

   * Daniel Weingaertner
   * Hugo Cornelis
   * Wendi Urribarri
   * Gabriele Paoloni
   * Tu Thanh Nguyen
   * Nicole Pappler
   * Simone Weiss

# Previous participants

   * Daniel Weingaertner
   * Hugo Cornelis
   * Wendi Urribarri
   * Simone Weiss
   * Nicole Pappler
   * Tu Thanh Nguyen
   * Karen Bennet
   * Girish
   * Ivan Perez
   * Michael Armbruster
   * Daniel Pisanu
   * Olivier Charrier   
   * Vinicius Tadeu Zein
   * Leonardo Rossetti 
   * Naoto Yamaguchi
   * Yuya Okamoto
   * Hiroaki Shigehara
   * Sebastian Hetze
   * Philippe Quere
   * Roberto Paccapeli
   * Eric Laurin
   * Fadi Labib
   * Daniel Haack
   * Mikel Azkarate
   * Deena
   * Naga (Timesys/Lynx)

# Topics & Notes

## Action items from last meeting(s)

- ~~**AI-Simone will create a spread sheet for Xen~~
  - presented status during ELISA WS in November
  - **DONE.**
- **AI-Daniel W.** and **AI-Ivan** will create a spread sheet for Linux 
  - Kate has some paper on best practices for Linux which was considered for Zephyr.
  - Daniel will drop a message to Kate.
- **AI-Nicole** will create a spread sheet for Zephyr (later probably due to BW issues)
- **AI-Philipp: Review the sheets "Practices" and "Common themes" and provide feedback to Wendi.
  - Will go through another round.
- **AI-Philipp:** Check with Paul where "definition of Quality" in OSEP-WG is leading to.
- **AI:** Put maturity level in the spreadsheet.
  - For details see meeting minutes: https://github.com/elisa-tech/lighthouse-oss/wiki/Meeting-October-24th-2025
  - Something to look at and finalize beginning of 2026

## Recap 2025 & Plan 2026

- 2025 achievements
  - UnConference session at CHAOSSCon
  - Survey conducted together with LF Europe
  - Presentation of concept at ELISA WS in Lund with poll for feedback. 
    --> https://directory.elisa.tech/workshops/2025-05-Lund/3-3-Best_Practices_Standard.pdf
  - Presentation at OSS North America: Developing a Community-Driven Standard for Open Source Software Quality
    --> https://youtu.be/J4TSb_JDr3M?si=bK6IchmUuz_5nzQd
  - Interaction with Eclipse Automotive Process SIG (within Systems WG)
    - checked that we are not doing same thing twice
  - started the SIG
  - template prepared to evaluate projects based on literature information
    - First project checks with Yocto, Xen, LLVM
    - Literature evaluation
  - First presentation to community at ELISA WS by Simone
  - Eclipse SDV Meetup presentation around LLVM and Lighthouse work by Wendi
- 2026 plans
  1. continue active tasks
     - pending actions in spreadsheet like maturity level
     - extended review of projects (as only 3 communities are evaluated so far) to also get trends
       - E.g. is a best practices actually a best practices
       - consider also mature/older projects and smaller size projects. Example: curl, openSSH, OPTEE OS
  2. missed 4th pillar (next to standards, literature and projects/foundations) which is "existing records of best practices.
     - Examples: https://www.bestpractices.dev/en, OpenSSF scorecards and lfx insights
     - Compare frameworks. See below agenda item.
     - Help the general community not just this SIG. The value and best use of each.
     - Reach out to relevant communities e.g. openSSF, CHAOSS, "bitergia", ...
  3. Prepare the input to know what is needed to create a standard.
     - Reach out to JDF, OpenChain, Roberto, Kate, ...
  4. Interaction with OSEP WG to have explanation of what quality actually means (and related terminology)
     - E.g.: Ask Pete and Paul how far they came on the definition of quality.

### Discord discussion: Scope and intended outcome & What is on the radar for 2026
- Originally: Start from publications, quality standards and OSS projects.
- Missed: Existing best practices framework were not evaluated.
- There are also further metrics e.g. by bitergia about community health, but there is nothing which gives a quality guide
- Ask Pete and Paul and see how far they came on the definition of quality.

- Work on feedback from ELISA workshop in Munich
  - Compare what is available in: https://www.bestpractices.dev/en, OpenSSF scorecards and lfx insights
  - Where is Trustable overlapping and where not. 
  - What else have we missed? Create a list.
  - What have we missed, what are we covering which they don't have.
  - Seek discussion and exchange with those maintaining existing frameworks providing data and metrics. 
  - What are these frameworks, what are they not and how do we differentiate on this. 
    - Who is the intended audience of the activities
  - Beside Trustable non of these targets to create a standard.
- Distinguish between process (e.g. DO178C) and product standards. 
  - Lighthouse-SIG falls heavily in the process standard category. In best way it will be referred to in other safety integrity standards (meant for processes) and safety standards (meant for products).
- Good goal could be to come to a consensus based on all the different activities already measuring quality, community health, robustness or other scores to a ground truth. 

## Maturity level / scale review and finalization
- From past meeting minutes: Maturity is mainly on the maturity of our best practice hypothesis. The KPI will rate on the project as a second stage.
- https://docs.google.com/spreadsheets/d/1jR0oGQpwJTdThJAOtWP70GrdWSz7K-ol84j5BWX2h8g/edit?gid=729577778#gid=729577778
- Step 1 Level 0 and Step 2 Level 0 Observable indicators are similar
- Observable indicator can be improved in general to be easier followed.
- For process robustness could be cross checked with what ASPICE defines and adopted to Open Source language/practices
- Higher ASPICE levels to have a process for the process improvement is part of ASPICE. Check how this relates to OSS projects.
  - OSS project may have something like a yearly review and improvement parts. To improve the process.
--> Will continue next meeting. Wendi will work on draft and ping us on Discord.

## AoB
- Shift next meeting from Jan 30th to Feb 6th (due to Fosdem)
- ELISA Virtual WG & SIG Update on Feb 11th & 12th open for registration: https://elisa.tech/event/wg-sig-annual-updates-2026/2026-02-11/
  - Lighthouse-SIG is own agenda item.
- AI-Philipp: Add OSS NA presentation about Lighthouse SIG to ELISA directory: https://directory.elisa.tech/conferences/index.html

- What is needed to create a standard?
  - There is a standard which helps to describe a standard to follow ISO standard rules. (Roberto once briefly explained this in one of the SIG meetings.)
  - Roberto can support in drafting as he is doing standards since a long time.
  - Follow the standard guidelines by the standard issuing organization.
  - Joint Development Foundation https://jointdevelopment.org/ may help to create the standard as they did for OpenChain https://en.wikipedia.org/wiki/ISO/IEC_5230.


***


**Helpful links**


* Repository: https://github.com/elisa-tech/lighthouse-oss/
* Location of meeting minutes: https://github.com/elisa-tech/lighthouse-oss/wiki
* GDrive: https://drive.google.com/drive/folders/1MRq7-5fnGnB4Ve3pJn0coD4XeOMT_rbl
* Mailing list: https://lists.elisa.tech/g/lighthouse
* Discord: https://chat.elisa.tech

***


