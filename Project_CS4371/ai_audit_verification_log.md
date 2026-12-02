# AI_AUDIT — Team AI Verification Log
**CS 4379H Cryptography, Fall 2026**

* **Team name / number:** Group 6
* **Paper:** Evaluating Internet of Medical Things CNN-Based Attack Detector Using Synthetic Data and Lighter Model
* **AI assistant(s) used:** ChatGPT (GPT-6), Claude (Sonnet 5.5)

---

## How to use this log
AI use in this project is required, not banned. Every AI output your team relies on (a claim you repeat, a citation you include, code you commit, an idea you adopt) must appear here as one row, whether or not it turned out to be correct. You do not need to log throwaway drafts or outputs you discarded without using.

One log per team, kept in the root of your GitHub repository and updated as you work, not reconstructed at the end. Commit history should show it growing over the semester. The completeness and honesty of this log is graded under Project Code; catching an AI error earns credit, hiding one costs it.

---

## Categories

| Code | Category |
| :--- | :--- |
| **FC** | Fabricated citation (paper, author, or venue that does not exist or does not say what was claimed) |
| **NA** | Nonexistent API or function (library, method, flag, or parameter that does not exist) |
| **MR** | Misstated result (real source, but the number, finding, or claim is wrong) |
| **CW** | Code runs but is wrong (executes without error, output is incorrect) |
| **OC** | Overclaim (true in a narrow case, stated as general) |
| **OK** | Verified correct (the output survived verification) |

---

## Log
*Role is one of: Reviewer, Archaeologist, Student Researcher, Reproducibility Checker, Quanta Correspondent. Add rows as needed.*

| # | Date | Role | What the AI claimed or produced (short quote or summary) | Category | Verified? (yes / no / partially) | How you checked it (source, test, experiment) | Team member |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 10/05 | Reviewer | The AI produced a summery of the paper that we have chosen as a topic. | OC | yes | I read the paper and compared the AI output to content from the paper | Christopher Jaime |
| 2 | 10/05 | Researcher | The AI produced three possible follow-up project ideas passed on the task 2 description. | OK | yes | For the three suggested ideas, I went to Google scholar and tried to find papers relating to the suggested ideas. For the technically flawed idea, I used previously known knowledge from lectures to know that this idea is flawed | Kelley Jenkins |
| 3 | 11/05 | Reproducibility Checker | The AI claimed that a sliding window technique could be used on the data. This would have enabled us to use sliding window time-series. | OC | yes | Yes, the code was not running properly. After doing research through the internet, I found information regarding this approach that showed that the data can not be used for a sliding window time-series. | Christopher Jaime |
| 4 | 10/05 | Quanta Correspondent | The AI wrote an article based on the original paper that is supposed to be like a news article. | N/A | Partially | We did not have a class vote for the articles. The AI article that I prompted was accurate and was reflective of what I had written. There were no invalid claims. | Christopher Jaime|
| 5 | 11/25 | Researcher | I asked the AI to explain what SMOTE was. The AI gave an accurate review of the topic. The AI gave a similar explanation of SMOTE that all other sources gave. | OK | yes | I investigated online textbooks and other online resources to verify that SMOTE was what the AI produced | Kelley Jenkins |
| 6 | 11/25 | Researcher | After confirming SMOTE was going to be used for this project, I asked AI to help produce the code for using SMOTE, as I had never seen it before. Additionally, charts recording results were AI generated (the code). | OK | yes | I ran the code and everything seemed to work. Additionally, I ran the code through other AI agents to see what different agents thought of the code. Finally, I compared the code to some of the code found in textbooks that I had read through. I compared the expected outputs with the charts that the AI generated code produced.| Kelley Jenkins |
| 7 | 11/25 | Archaeologist | Suggested Dadkhah et al. (2024), the CICIoMT2024 dataset paper, as our foundational prior paper, with a full APA citation. | OK | Partially | Confirmed the paper via its preprint and the UNB dataset page. Still checking the DOI for the volume and article number. | Spencer Johnson |
| 8 | 11/26 | Archaeologist | Suggested Uddin et al. (2025, arXiv:2508.10346) as later work that cites our paper and notes the CNN can't detect zero-day attacks. | OK | yes | Checked the citation and comparison table (Table VI) in the arXiv paper. | Spencer Johnson |
| 9 | 11/27 | Archaeologist | Wrote "How it helped us" paragraphs for the slides and README; the slide version added two claims our group didn't make. | OC | Partially | Compared with our repo and slides; README version holds up, slide claims [kept / edited]. | Spencer Johnson |

---

## End-of-semester summary 
*(fill in before the final demo)*

* **Total AI outputs logged:** 9
* **Verified correct:** 5
* **Failed verification:** 4

### The two most consequential AI failures 
*(present these in Task 6, lessons learned)*

* **Failure 1:** #3. This cost us a lot of time as we were trying to figure out how to get this method to work. Additionally, we were trying to learn what this method is.
* **Failure 2:** #5. This failure led to us trying to find the paper online. We thought we found the paper but after extensive research, we found that the paper was not the same one that the AI produced.

### Which verification habit saved your team the most time?
The verification habit that helped our team the most was just reading and understanding the paper. When we did this, we were easily able to tell if AI was incorrect about information regarding the paper.
