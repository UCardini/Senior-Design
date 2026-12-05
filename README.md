# Senior-Design - JPEG vs. PNG Steganography

---

## Table of Contents

1. [Team and Abstract](#1-team-and-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## Project Repo

* [./README.md](./README.md)
* [./Project-Description.md](./Project-Description.md)
* [./Constraints_Essay.md](./Constraints_Essay.md)
* [./Team_Contract.md](./Team_Contract.md)
* [./approval.png](./approval.png)
* [./Alex-Watts-Professional-Bio.md](./Alex-Watts-Professional-Bio.md)
* [./Carter-Smith-Professional-Bio.md](./Carter-Smith-Professional-Bio.md)
* [./notebooks/](./notebooks/)
    * [smith_notebook.md](./notebooks/smith_notebook.md)
    * [watts_notebook.md](./notebooks/watts_notebook.md)
* [./Presentation/](./Presentation/)
    * [Run_Sheet.md](./Presentation/Run_Sheet.md)
    * [JPEG-vs-PNG-Steganography_Presentation_Final.pdf](./Presentation/JPEG-vs-PNG-Steganography_Presentation_Final.pdf)
* [./Design_Diagrams/](./Design_Diagrams/)
    * [D0_High_Level_Design.md](./Design_Diagrams/D0_High_Level_Design.md)
    * [D0_High_Level_Design.pdf](./Design_Diagrams/D0_High_Level_Design.pdf)
    * [D1_Detailed_Design.md](./Design_Diagrams/D1_Detailed_Design.md)
    * [D1_Detailed_Design.pdf](./Design_Diagrams/D1_Detailed_Design.pdf)
    * [D2_Detailed_Design.md](./Design_Diagrams/D2_Detailed_Design.md)
    * [D2_Detailed_Design.pdf](./Design_Diagrams/D2_Detailed_Design.pdf)
* [./Ethics_Statement.md](./Ethics_Statement.md)
* [./Ethics_Statement.pdf](./Ethics_Statement.pdf)
* [./Requirements_Document.md](./Requirements_Document.md)
* [./Requirements_Document.pdf](./Requirements_Document.pdf)
* [./Technical_Specification.md](./Technical_Specification.md)
* [./Technical_Specification.pdf](./Technical_Specification.pdf)
* [./Tasklist.md](./Tasklist.md)
* [./Test_Plan.md](./Test_Plan.md)
* [./User_Stories.md](./User_Stories.md)

***

## 1. Team and Abstract

**Team:** Carter Smith, Alex Watts  
**Advisor:** Justin Zhan, CEAS Computer Science  

**Abstract:**   

> This senior design project examines whether steganographic payloads are harder to detect in JPEG images than PNG images. We embed hidden messages into 100 cover images in both formats and design a detection pipeline to compare detection rates by format. Results give forensic analysts a data-backed answer to which format may warrant closer scrutiny. Targets ACM CCS deadlines; complete by January.  

---

## [2. Project Description](./Project-Description.md)

> A comparison of steganography embedding and detection across JPEG and PNG image formats. PNG is lossless, so a hidden message survives encoding intact, which should make it marginally easier to detect. JPEG compression may inadvertently obscure a hidden message. The core research question is: does JPEG compression accidentally conceal steganography?     
>  
> We will apply the same off-the-shelf embedding and detection tools to both formats and measure detection rates. If detectability differs between formats, that tells forensic analysts which format warrants closer scrutiny. If it turns out the same, that result is equally interesting.  

---

## [3. User Stories and Design Diagrams](./Design_Diagrams/)

#### High-Level System Design:
* [D0_High_Level_Design.md](./Design_Diagrams/D0_High_Level_Design.md)  
* [D0_High_Level_Design.pdf](./Design_Diagrams/D0_High_Level_Design.pdf)  

#### Detailed System Design, Part 1 (Design D1):
* [D1_Detailed_Design.md](./Design_Diagrams/D1_Detailed_Design.md)  
* [D1_Detailed_Design.pdf](./Design_Diagrams/D1_Detailed_Design.pdf)  

#### Detailed System Design, Part 2 (Design D2):  
* [D2_Detailed_Design.md](./Design_Diagrams/D2_Detailed_Design.md)  
* [D2_Detailed_Design.pdf](./Design_Diagrams/D2_Detailed_Design.pdf)  

#### Requirements Document:    
* [Requirements_Document.md](./Requirements_Document.md)  
* [Requirements_Document.pdf](./Requirements_Document.pdf)  

#### Technical Specification Document:    
* [Technical_Specification.md](./Technical_Specification.md)  
* [Technical_Specification.pdf](./Technical_Specification.pdf)  

#### Test Plan and User Stories:
* [User_Stories.md](./User_Stories.md)  
* [Test_Plan.md](./Test_Plan.md)  

### [Traceability Matrix (written within full technical specification document)](./Technical_Specification.pdf)

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
| :--- | :--- | :--- | :--- | :--- |
| REQ-01 | Make JPEG/PNG carriers | D2: C1 `image_prep.py` | Designed | TC-01 |
| REQ-02 | Embed payload with E1 | D2: C2 `embedding_runner.py`, I2 | Designed | TC-02 |
| REQ-03 | Score every stego image | D1: C3 `detection_runner.py`, I4 | Designed | TC-03 |
| REQ-04 | Side-by-side summary | D1: C4 `comparison_analyzer.py` | Designed | TC-04 |
| REQ-05 | Skip unreadable images | D2: EC-C3-03 | Designed | TC-05 |
| REQ-06 | Single-format report | D2: EC-C4-01 | Designed | TC-06 |
| NFR-01 | 100 images in 30 min | D2: I2/I4 timeouts | Designed | TC-07 |
| NFR-02 | No payload in outputs | D2: G2 logging | Planned | TC-08 |
| NFR-03 | One-command run | D2: G1 configuration | Planned | TC-09 |
| NFR-04 | Survive 10% bad images | D2: Fig D2.2 error paths | Designed | TC-10 |
| CON-01 | Use existing tools | D0: E1, E2 | In progress | TC-02 |
| CON-02 | Dual-use handling | D2: G2 logging | Planned | TC-08 |
| CON-03 | Local, Python, zero cost | D0: pipeline pattern | Designed | TC-09 |


### [User Stories](./User_Stories.md)

**US-01 (primary):** As a digital forensics analyst, I want to know if hidden messages are harder to detect in JPEG images than within PNG images, so that I know which images are vulnerable.

**US-02 (secondary):** As an image security researcher, I want to see detection results for JPEG and PNG images side by side, so that I can decide which format to use in my demonstration.

**US-03 (hidden):** As a security software developer, I want to know which file type hides information better, so that I can make systems check those files more closely.

---

## [4. Project Tasks and Timeline](Tasklist.md)

T01: Refine error handling in C2 (Embedding) to skip-and-log corrupt source files, matching C3's error protocol. Owner: Carter Smith.  
T02: Develop C2 (Embedding) real-tools track for PNG embedding using stegano (E1a). Owner: Carter Smith.  
T03: Validate C2 (Embedding) message recoverability for both formats after format-appropriate embedding. Owner: Carter Smith.  
T04: Specify final experiment protocol for C4 (Detection Score Comparison), fixing N_IMAGES, JPEG quality, and payload parameters. Owner: Carter Smith.  
T05: Document technical specification from D0–D2 traceability matrix for all C1–C4 pipeline components. Owner: Carter Smith.  
T06: Document final analysis of C4 (Detection Score Comparison) output for the senior design paper. Owner: Carter Smith.  
T07: Refine C4 (Detection Score Comparison) to add a warning when a format or label group has no rows in detection_results.csv. Owner: Carter Smith.  
T08: Obtain and configure E2 (Aletheia) detection tool in the C3 (Steganography Detection) pipeline environment. Owner: Alex Watts.  
T09: Develop C2 (Embedding) real-tools track for JPEG embedding using outguess (E1b). Owner: Alex Watts.  
T10: Develop C3 (Steganography Detection) real-tools integration to call E2 (Aletheia) in place of the inline chi-square. Owner: Alex Watts.  
T11: Investigate JPEG quality sweep (50/75/90/95) through the full C1->C2->C3->C4 pipeline and record detection rates. Owner: Alex Watts.  
T12: Test statistical significance of C4 (Detection Score Comparison) JPEG vs. PNG difference using Mann-Whitney U. Owner: Alex Watts.  
T13: Validate end-to-end C1->C2->C3->C4 pipeline with real tools against AC-01.1 and AC-01.2 acceptance criteria. Owner: Alex Watts.  
T14: Develop final presentation and live demo of the C1->C2->C3->C4 pipeline for the senior design expo. Owner: Alex Watts.  
T15: Research E2 (Aletheia) cover-source calibration requirements for the C3 (Steganography Detection) BOSSBase dataset. Owner: Alex Watts.  
T16: Draft conference paper outline, abstract, and section scaffold targeting CCS (contingency). Owner: Carter Smith.  
T17: Write conference paper introduction and related work covering LSB steganography, JPEG compression effects, and chi-square steganalysis. Owner: Carter Smith.  
T18: Write conference paper methodology section documenting the C1->C2->C3->C4 pipeline design and experimental protocol. Owner: Carter Smith.  
T19: Write conference paper results, discussion, and conclusion sections using C4 output and Mann-Whitney U analysis. Owner: Carter Smith.  
T20: Format paper to conference LaTeX template, proofread for consistency, and prepare submission package. Owner: Alex Watts.  

<table>
  <tr>
    <td>Data collection &amp; pipeline</td>
    <td>T01-T15</td>
    <td>Dec. 31, 2026</td>
  </tr>
  <tr>
    <td>Paper Writing</td>
    <td>T16-T20</td>
    <td>Jan. ~14, 2027</td>
  </tr>
</table>

---

## [5. ABET Concerns Essay](Constraints_Essay.md)  

#### Professional  
> Professionally, we are not security experts or cryptographers who specialize in least significant bit (LSB) steganography. However, we do not need to be experts to conduct an interesting and novel experiment for our CS Conference submission. Although greater expertise might strengthen the project's credibility, the proposed experiment remains within our technical capabilities. Our relative lack of expertise may also help us evaluate whether these techniques are accessible to individuals with a general computer science background.  

#### Economic  
> The project has a $0 budget. All tools, libraries, and datasets must be free or open-source. This rules out paid cloud GPU instances, paid dataset licenses, and proprietary steganalysis tools, and forces the choice of BOSSBase (free via kagglehub), Python scientific libraries (all BSD-licensed), and chi-square as the baseline detector (no compute cost). The tension between Professional and Economic is concrete: a credentialed security research lab would have access to commercial tools and GPU compute that could strengthen the results, but the budget constraint forces every choice to the open-source alternatives that happen to be the standard in academic steganalysis research.  

#### Ethical  
> At the same time, our findings could potentially help malicious actors conceal information more effectively. Our project has a dual use which raises important ethical questions about how we present and share our results. Ultimately, we believe the project's potential to support beneficial research and improve security practices outweighs the risk of misuse.  

---

## [6. PPT Slideshow](./Presentation/JPEG-vs-PNG-Steganography_Presentation_Final.pdf)

#### [Run Sheet](./Presentation/Run_Sheet.md)

### Speaking Roles  

- **Alex Watts:** Title, Team, Abstract, End-of-Term Goals, Division of Work  

- **Carter Smith:** User Stories and Design Diagrams, Technical Analysis, Progress Review   

- **Both:** Questions slide and the following Q&A  

### Slide List

#### Slide 1: Title  

- **Speaker:** Alex  

- **Start:** 0:00   

- **Hand-off line:** N/A   

#### Slide 2: The Team  

- **Speaker:** Alex  

- **Start:** ~0:10   

- **Hand-off line:** N/A   

#### Slide 3: Abstract  

- **Speaker:** Alex  

- **Start:** ~0:20   

- **Hand-off line:** "Carter will show who this is for and how the pipeline works."  

#### Slide 4: User Stories and Design Diagrams  

- **Speaker:** Carter  

- **Start:** ~0:50   

- **Hand-off line:** N/A   

#### Slide 5: Technical Analysis  

- **Speaker:** Carter  

- **Start:** ~1:30   

- **Hand-off line:** N/A   

#### Slide 6: Progress Review  

- **Speaker:** Carter  

- **Start:** ~2:10   

- **Hand-off line:** "Alex will cover the rest of the term."  

#### Slide 7: End-of-Term Goals  

- **Speaker:** Alex  

- **Start:** ~2:40   

- **Hand-off line:** N/A   

#### Slide 8: Division of Work

- **Speaker:** Alex  

- **Start:** ~3:10   

- **Closing line:** "That's our project, and we'd be happy to take questions."  

#### Slide 9: Questions?  

- **Speaker:** Both  

- **Start:** ~3:30   

- **Hand-off line:** N/A  

---

## 7. Self-Assessment Essays

**Carter Smith:** 

> Moving the team from shared files to a GitHub workflow with Markdown and LaTeX in Week 10 fixed most of our continuity and versioning errors and is the decision I am most proud of. In hindsight, I kept shifting the project's scope to fit course requirements; starting the full project at full scope early in the semester would have let us compose more detailed design documents to present for this course.

**Alex Watts:**

> I did a great deal of initial document drafting, but overall played a much more supporting role in this project, which I did quite well with. Looking back on the last semester, I wish I had discussed more in depth about distribution of work and where each of us did best. If we had discussed these more in depth, I believe I could have been much more of an asset in the overarching project and idea forming.

---

## 8. Professional Biographies

### [Carter Smith](Carter-Smith-Professional-Bio.md)  

### [Alex Watts](Alex-Watts-Professional-Bio.md)   

---

## 9. Budget

No expenses to date ($0). No donated items; all tools, libraries, and datasets are free and open-source.

---

## 10. Appendix

#### References: 
* ACM-CCS-2027 [https://www.sigsac.org/ccs/CCS2027/](https://www.sigsac.org/ccs/CCS2027/)
* ACM-CCS-2027 CFP Draft - [https://github.com/ACM-CCS-2027/CfP/blob/main/CfP.md](https://github.com/ACM-CCS-2027/CfP/blob/main/CfP.md)  
* BOSSBase - [https://www.kaggle.com/datasets/lunan0/bossbase-1-01](https://www.kaggle.com/datasets/lunan0/bossbase-1-01) 
* Stegano - [https://github.com/cedricbonhomme/Stegano](https://github.com/cedricbonhomme/Stegano)
* Outguess - [https://github.com/resurrecting-open-source-projects/outguess](https://github.com/resurrecting-open-source-projects/outguess)
* Aletheia - [https://github.com/daniellerch/aletheia](https://github.com/daniellerch/aletheia)

#### Repository: [https://github.com/UCardini/Senior-Design/tree/cs5001-final](https://github.com/UCardini/Senior-Design/tree/cs5001-final)

#### Effort Log:
**Alex (Total hours = ~52hrs)**:  
  
* (Assignments 01-12) ~4hrs per assignment * 12 => ~48hrs  
* (Assignments 13-16) ~1hrs per assignment * 04 => ~04hrs  

**Carter (Total hours = ~60hrs):**   
  
* (Assignments 01-12) ~4hrs per assignment * 12 => ~48hrs  
* (Assignments 13-16) ~3hrs per assignment * 04 => ~12hrs  

#### Notebooks:
* [Carter Smith](./notebooks/smith_notebook.md)
* [Alex Watts](./notebooks/watts_notebook.md)
