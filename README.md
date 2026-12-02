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

> [!IMPORTANT]
> (add tasks and timeline)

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
    #

#### Repository: https://github.com/UCardini/Senior-Design 

#### Effort Log:
**Alex (Total hours = ~52hrs)**:  
  
* (Assignments 01-12) ~4hrs per assignment * 12 => ~48hrs  
* (Assignments 13-16) ~1hrs per assignment * 04 => ~04hrs  

**Carter (Total hours = ~60hrs):**   
  
* (Assignments 01-12) ~4hrs per assignment * 12 => ~48hrs  
* (Assignments 13-16) ~3hrs per assignment * 04 => ~12hrs  
