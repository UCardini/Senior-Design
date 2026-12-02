# Senior-Design - JPEG vs. PNG Steganography

---

## Table of Contents

1. [Team and Abstract](#1-team-and-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays--project-advisor-assessment)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team and Abstract

**Team:** Carter Smith, Alex Watts  
**Advisor:** Justin Zhan, CEAS Computer Science  

**Abstract:**   

> This senior design project examines whether steganographic payloads are harder to detect in JPEG images than PNG images. We embed hidden messages into 50 cover images in both formats and design a detection pipeline to compare detection rates by format. Results give forensic analysts a data-backed answer to which format may warrant closer scrutiny. Targets ACM CCS deadlines; complete by January.  

---

## 2. Project Description
[Project Description](./Project-Description.md)

> A comparison of steganography embedding and detection across JPEG and PNG image formats. PNG is lossless, so a hidden message survives encoding intact, which should make it marginally easier to detect. JPEG compression may inadvertently obscure a hidden message. The core research question is: does JPEG compression accidentally conceal steganography?     
>  
> We will apply the same off-the-shelf embedding and detection tools to both formats and measure detection rates. If detectability differs between formats, that tells forensic analysts which format warrants closer scrutiny. If it turns out the same, that result is equally interesting.  

---

## 3. User Stories and Design Diagrams

[User Stories](User_Stories.md)  
[Design Diagrams](Design_Diagrams/)  
[Requirements](Requirements_Document.md)  
[Technical Specification](Technical_Specification.md)  
[Test Plan](Test_Plan.md)   
[Traceability Matrix](Design_Diagrams/Traceability_Matrix.md)    

> [!IMPORTANT]
> Section 3 carries the user stories, the D0, D1, and D2 diagrams, the conventions, and a brief purpose for each component, and links the requirements document, technical specification, and test plan.
>
> Put the traceability matrix here: every requirement ID maps to a design element and at least one test case, with no orphans either way.

---

## 4. Project Tasks and Timeline
[Tasklist.md](Tasklist.md)

> T01: Refine error handling in C2 (Embedding) to skip-and-log corrupt source files, matching C3's error protocol. Owner: Carter Smith.  
> T02: Develop C2 (Embedding) real-tools track for PNG embedding using stegano (E1a). Owner: Carter Smith.  
> T03: Validate C2 (Embedding) message recoverability for both formats after format-appropriate embedding. Owner: Carter Smith.  
> T04: Specify final experiment protocol for C4 (Detection Score Comparison), fixing N_IMAGES, JPEG quality, and payload parameters. Owner: Carter Smith.  
> T05: Document technical specification from D0–D2 traceability matrix for all C1–C4 pipeline components. Owner: Carter Smith.  
> T06: Document final analysis of C4 (Detection Score Comparison) output for the senior design paper. Owner: Carter Smith.  
> T07: Refine C4 (Detection Score Comparison) to add a warning when a format or label group has no rows in detection_results.csv. Owner: Carter Smith.  
> T08: Obtain and configure E2 (Aletheia) detection tool in the C3 (Steganography Detection) pipeline environment. Owner: Alex Watts.  
> T09: Develop C2 (Embedding) real-tools track for JPEG embedding using outguess (E1b). Owner: Alex Watts.  
> T10: Develop C3 (Steganography Detection) real-tools integration to call E2 (Aletheia) in place of the inline chi-square. Owner: Alex Watts.  
> T11: Investigate JPEG quality sweep (50/75/90/95) through the full C1->C2->C3->C4 pipeline and record detection rates. Owner: Alex Watts.  
> T12: Test statistical significance of C4 (Detection Score Comparison) JPEG vs. PNG difference using Mann-Whitney U. Owner: Alex Watts.  
> T13: Validate end-to-end C1->C2->C3->C4 pipeline with real tools against AC-01.1 and AC-01.2 acceptance criteria. Owner: Alex Watts.  
> T14: Develop final presentation and live demo of the C1->C2->C3->C4 pipeline for the senior design expo. Owner: Alex Watts.  
> T15: Research E2 (Aletheia) cover-source calibration requirements for the C3 (Steganography Detection) BOSSBase dataset. Owner: Alex Watts.  
> T16: Draft conference paper outline, abstract, and section scaffold targeting USENIX Security (primary) or CCS (contingency). Owner: Carter Smith.  
> T17: Write conference paper introduction and related work covering LSB steganography, JPEG compression effects, and chi-square steganalysis. Owner: Carter Smith.  
> T18: Write conference paper methodology section documenting the C1->C2->C3->C4 pipeline design and experimental protocol. Owner: Carter Smith.  
> T19: Write conference paper results, discussion, and conclusion sections using C4 output and Mann-Whitney U analysis. Owner: Carter Smith.  
> T20: Format paper to conference LaTeX template, proofread for consistency, and prepare submission package. Owner: Alex Watts.  
> Data collection & pipeline (T01-T15) - December 31st, 2026  
> Paper Writing (T16-T19) - January 11th, 2027  
> Submission (T20) - January 15th, 2027   

---

## 5. ABET Concerns Essay
[Constraints_Essay.md](Constraints_Essay.md)  

> #### Professional  
>  
> Professionally, we are not security experts or cryptographers who specialize in least significant bit (LSB) steganography. However, we do not need to be experts to conduct an interesting and novel experiment for our CS Conference submission. Although greater expertise might strengthen the project's credibility, the proposed experiment remains within our technical capabilities. Our relative lack of expertise may also help us evaluate whether these techniques are accessible to individuals with a general computer science background.  
>  
> #### Economic  
>  
> The project has a $0 budget. All tools, libraries, and datasets must be free or open-source. This rules out paid cloud GPU instances, paid dataset licenses, and proprietary steganalysis tools, and forces the choice of BOSSBase (free via kagglehub), Python scientific libraries (all BSD-licensed), and chi-square as the baseline detector (no compute cost). The tension between Professional and Economic is concrete: a credentialed security research lab would have access to commercial tools and GPU compute that could strengthen the results, but the budget constraint forces every choice to the open-source alternatives that happen to be the standard in academic steganalysis research.  
>  
> #### Ethical  
>  
> At the same time, our findings could potentially help malicious actors conceal information more effectively. Our project has a dual use which raises important ethical questions about how we present and share our results. Ultimately, we believe the project's potential to support beneficial research and improve security practices outweighs the risk of misuse.  

---

## 6. PPT Slideshow
[Presentation PDF](Presentation/JPEG-vs-PNG-Steganography_Presentation_Final.pdf)  

> [!IMPORTANT]
> Add summary maybe runsheet info

---

## 7. Self-Assessment Essays + Project Advisor Assessment 
[Team and Self Assessment](pdfs/Team+Self-Assessment.pdf)  
[Project Advisor Assessment](pdfs/CS5001-fall-advisor-judging-rubric-2.pdf)  

> [!CAUTION]
> Don't commit this!
>
> #### Self-Assessment Essay   
>   #  
>  
> #### Project Advisor Assessment   
>   #  

---

## 8. Professional Biographies
[Carter Smith](Carter-Smith-Professional-Bio.md)   
[Alex Watts](Alex-Watts-Professional-Bio.md)   

> [!IMPORTANT]
> #### Carter Smith
>   #
>  
> #### Alex Watts
>   # 

---

## 9. Budget

No anticipated expenses

---

## 10. Appendix

#### References: 
* https://www.sigsac.org/ccs/CCS2027/  
* https://github.com/ACM-CCS-2027/CfP/blob/main/CfP.md  

#### Repository: https://github.com/UCardini/Senior-Design 

#### Effort Log:
**Alex (Total hours = ~52hrs)**:  
  
* (Assignments 01-12) ~4hrs per assignment * 12 => ~48hrs  
* (Assignments 13-16) ~1hrs per assignment * 04 => ~04hrs  

**Carter (Total hours = ~60hrs):**   
  
* (Assignments 01-12) ~4hrs per assignment * 12 => ~48hrs  
* (Assignments 13-16) ~3hrs per assignment * 04 => ~12hrs  
