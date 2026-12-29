# DS 6410: Machine Learning II — Methods and Applications
**Spring 2027 | University of Virginia, School of Data Science**

---

## Course Information

- **Course Dates:** 01/20 – 05/04, 2027
- **Credit Hours:** 3
- **Meeting Time:** Monday & Wednesday, 09:30 – 10:45
- **Location:** SDS 246
- **Schedule:** [Course Schedule](schedule.md)

**Prerequisites**  
Students must have passed all required SDS PhD fall semester courses.

**Instructor**  
Aiying Zhang, Assistant Professor, School of Data Science  
Email: xsa5db@virginia.edu  
Office: SDS 330  
Office Hours: Monday, 11am – 12pm

---

## Course Overview

**A beautiful question to guide the course:** When should you trust what a model tells you — and what does it take to find out?

This question sits at the heart of everything we do in ML II. It asks you not just to build models, but to interrogate them: to understand the assumptions they rest on, the conditions under which they break down, and the standards of evidence required before their outputs can responsibly inform scientific conclusions or real-world decisions. It also asks you to consider who is affected by those decisions — and what it means to practice machine learning responsibly in a world where algorithmic systems increasingly shape human lives.

Machine Learning II is a PhD-level course that builds on foundational machine learning knowledge and shifts the focus from *how to run models* to *how and why models work — or fail — in real-world settings*. While ML I emphasizes predictive performance, ML II emphasizes **methodological understanding, statistical validity, robustness, interpretability, and generalizability**. The course situates machine learning methods within a broader statistical and scientific framework, with particular attention to high-dimensional and complex data.

> **Core theme:**  
> *Machine Learning II is not about learning more models — it is about learning when, why, and how machine learning methods can be used responsibly and rigorously. That includes not only statistical rigor, but ethical clarity: understanding the human consequences of the methods we build and deploy.*

---

## Learning Outcomes

By the end of the semester, you will be able to:

1. **Explain** the fundamental concepts, assumptions, and theoretical properties of core machine learning models — including their mathematical foundations, the conditions under which they are valid, and how they relate to one another within a unified statistical framework.
2. **Identify** an open question, limitation, or unexplored extension in a method studied in the course and articulate it as a potential research direction.
3. **Choose and justify** the class of methods most appropriate for a novel research problem, based on the structure of the data and the scientific question — and recognize when a standard ML approach is being misapplied and articulate why.
4. **Communicate** methodological choices clearly and precisely, in writing (e.g., a research paper) and orally (e.g., in response to probing questions), for a PhD-level scientific audience.
5. **Reflect** on how the deployment of machine learning methods affects different communities and populations, and articulate how methodological choices — what data is collected, how models are validated, how results are communicated — shape real-world outcomes.

---

## How Class Works

- **Lecture sessions** develop the theory: what a method assumes, why it works, and when it fails. When we start a new topic, a student opens with a mini-presentation.
- **Lab sessions** are hands-on. Some begin with a short quiz on your most recent written homework. You will then implement, tune, evaluate, and compare the methods we are studying, with the instructor in the room. Discussion with peers is encouraged. Take notes on your choices and observations; you will need them for the lab part of your homework.
- **Case discussions** (10–15 minutes, in selected labs) look at a real deployment of the method you just used, such as a hiring algorithm or a medical diagnostic model. We ask who is affected, how, and what you would have done differently.

---

## Grading

| Component | Percentage |
|---------|------------|
| Homework Assignments (written + lab) | 20% |
| Class Attendance | 5% |
| In-class Mini-Presentations | 10% |
| In-class Quizzes | 10% |
| Course Project (paper + oral presentation) | 30% |
| Final Written Exam | 25% |
| **Total** | **100%** |

---

## Assignments and Assessments

### Homework (20%)

**What you will do.** You will complete approximately five assignments, spaced about two weeks apart. Each has two parts, submitted together as one reproducible document (e.g., Markdown, PDF, or HTML):

- **Written part:** derive, prove, or analytically justify key results, such as deriving an estimator or characterizing a bias–variance trade-off.
- **Lab part:** extend the work you began in the lab session. You will explain your computational choices, interpret your results, and test what happens when a method's assumptions are met or violated.

Each assignment comes with its own detailed instructions.

**Why it matters.** Working through both parts teaches you not just how to apply a method, but why it works and what happens when its assumptions break down. It also shows you, and me, where your understanding has gaps well before the final exam.

**What strong work looks like.**

- *Theoretical correctness:* derivations are logically sound, assumptions are explicit, and notation is precise.
- *Purposeful computation:* code runs, is reproducible, and is designed to answer a specific question.
- *Justified decisions:* choices of metric, tuning range, and comparison are explained, not arbitrary.
- *Analytical depth:* you explain why the results look the way they do, rather than only describing them.

**Tip.** Before running a simulation, write down what you expect to see. Then explain any gap between your expectation and the result.

### Pre-Class Concept Review and Mini-Presentations (10%)

**What you will do.**

- **Before each new topic (everyone; 80% of this grade):** submit 2–3 sentences saying what you already know about the method, plus one specific question you have. Reflections are due before class and are not accepted late.
- **When it is your turn (20% of this grade):** open the lecture with a 5-minute individual presentation introducing the new method to the class, followed by a brief question or two. Slides are not necessary.

You may use AI tools to prepare. Preparation should be light, but you must understand and be able to explain what you present.

**Why it matters.** Explaining a new method in your own words is a quick check of what you understand and what you don't. It also shows me where to spend class time.

**What strong work looks like.** You are graded on the quality of your thinking, not on correctness.

A strong reflection states what you already know in your own words and asks a specific question.

A strong presentation:

- considers three questions: What is this method for? What does it assume? What is the core idea behind how it works?
- is in your own words, and holds up when someone asks a follow-up question.
- separates what you understand well from what you are unsure about. "I know X, but I am not sure about Y, because…" is a strong statement.
- connects the method to something you have already learned.

**Tip.** If you use an AI tool, question what it tells you. Choose one claim you are not sure about and bring it to class.

### In-Class Quizzes (10%)

**What you will do.** You will take approximately five short, closed-note quizzes (5–10 minutes), each at the beginning of a lab session. Each quiz tests the theory from the written part of the homework you most recently submitted. No coding is required.

**Why it matters.** The quizzes check that you understand the theory in your homework well enough to use it on your own. They also help you prepare for the closed-book final.

**How it is graded.** Quizzes are deliberately low-stakes. Half the credit is for a genuine attempt at every question and half is for correctness, with partial credit for sound reasoning. Your lowest quiz score is dropped.

**Tip.** Before each quiz, redo the key steps of your written homework without your notes. If you can explain why each step holds, you are ready.

### Course Project (30%)

**What you will do.** You will conduct an individual mini research study in predictive modeling, write it up in the style of a journal paper, and present and defend it orally in class. I will provide some research projects to choose from, or you may propose your own dataset and prediction task with my approval. Your study must include:

1. **Problem formulation:** the prediction task, response type, dataset, and scientific or practical motivation.
2. **Exploratory data analysis:** summary statistics, response distribution, predictor–response plots, missing data, and correlations, all interpreted and not just plotted.
3. **Preprocessing:** documented and justified, including your data-splitting strategy.
4. **At least three models** from the methods covered in this course. You may add one method we did not cover.
5. **Tuning:** the strategy, tuning curves or tables, and a justification of your final choices. Untuned models lose significant credit.
6. **Rigorous evaluation:** repeated train/test splits, repeated cross-validation, or nested cross-validation. Report the mean, standard deviation, and number of repetitions, and compare models with a method that suits your resampling design.
7. **Comparison and discussion:** which model performs best and whether the difference is meaningful, evidence of overfitting, interpretability–accuracy trade-offs, limitations, who could be affected if the model were deployed, and **one open question or extension** you would pursue next.
8. **Lay summary:** about 150 words explaining your study to a reader with no technical background.

**Milestones**

| Milestone | Date |
|---|---|
| Project introduced; begin choosing a dataset | TBA |
| Proposal due: dataset, prediction task, preliminary EDA, three planned models, tuning and evaluation plan, anticipated challenges | TBA |
| In-class peer review of work in progress | TBA |
| Oral presentations with Q&A | Mon, Apr 26 and Wed, Apr 28 |
| Final paper due | Tue, May 4 |

**The oral presentation.** You will present your study to the class, then answer questions from me and your peers. Expect to be asked why you made a choice, what your methods assume, what would happen if an assumption were violated, and how your models compare with alternatives from the course. You will have 12 minutes: about 8 to present and 4 for questions. You may use the feedback to improve your final paper.

You may revise your planned models after the proposal as we cover new methods.

**Why it matters.** This is where you bring the whole course together in service of one research question, and practice the writing your dissertation and papers will demand. The presentation lets you show understanding that is genuinely your own, and it is direct practice for your dissertation defense and conference talks.

**How it is graded.** The paper counts for 70% of the project grade and the oral presentation for 30%.

| Paper (70%) | Weight within paper |
|---|---|
| Problem formulation | 10% |
| Exploratory data analysis | 15% |
| Modeling correctness | 20% |
| Tuning rigor | 20% |
| Statistical evaluation | 15% |
| Comparative insight | 10% |
| Discussion depth | 10% |

| Oral presentation (30%) | What strong work looks like |
|---|---|
| Conceptual accuracy | Your explanations of methods and results are correct and precise |
| Depth of understanding | You address why your methods work, when they fail, and how they relate to alternatives |
| Intellectual honesty | You say what you are unsure of and reason through it, rather than bluffing |
| Clear communication | Your talk and answers are organized, concise, and within time |

The four presentation criteria count equally.

Excellence is not the highest accuracy. It is a rigorous, transparent study in which every decision is explicit and justified. Ask yourself: would a careful reviewer find this analysis fair, reproducible, and credible?

**Tip.** Finish your EDA and plan your evaluation before you fit any models. Before you present, ask a classmate to question your choices out loud.

### Final Written Exam (25%)

**What you will do.** You will take an individual, closed-book written exam during the final exam period, covering the conceptual and theoretical foundations of the whole course. You may be asked to state a method's assumptions, derive or sketch a key result, reason through what happens when an assumption is violated, or compare two methods and justify which suits a given problem. The date and length will be announced in class.

**Why it matters.** Preparing for the exam helps you connect ideas across the course. It is also direct practice for your comprehensive exam.

**What strong work looks like.**

- *Correctness:* derivations are logically sound, assumptions are explicit, and notation is precise.
- *Depth:* you explain why results hold, when methods fail, and how ideas connect.
- *Clarity:* your reasoning is organized, concise, and easy to follow.

Partial credit is given for sound reasoning with a minor error or gap.

**Tip.** For each major method, practice writing a short answer without notes: what problem does it solve, what does it assume, how does it work, and where does it break down? Then review the written parts of your homework.

---

## Topics

**Supervised learning**
- Generalized linear models
- Model assessment (cross-validation, bootstrapping)
- Spline regression and additive models
- Sparse modeling and regularization
- Kernel methods
- Tree-based and ensemble methods (bagging, boosting, model averaging)
- Introduction to neural networks and deep learning

**Unsupervised learning**
- Dimensionality reduction (PCA, CCA, ICA)
- Mixture models, latent variable models, and the EM algorithm
- Clustering, representation learning, and latent space interpretation
- Graphical models (Bayesian networks, Markov random fields, structure learning and inference)

See the [Course Schedule](schedule.md) for dates.

---

## Software and Learning Resources

**Required software**
- R (http://cran.us.r-project.org) with RStudio (https://posit.co/downloads/)
- Python (NumPy, SciPy, scikit-learn, PyTorch or equivalent)

**Textbooks (all free online)**
1. **[CASI]** Efron & Hastie, *Computer Age Statistical Inference: Algorithms, Evidence, and Data Science* — https://hastie.su.domains/CASI/
2. **[ESL]** Hastie, Tibshirani & Friedman, *The Elements of Statistical Learning* (2nd ed.) — https://web.stanford.edu/~hastie/ElemStatLearn/
3. **[ISLR]** James, Witten, Hastie & Tibshirani, *An Introduction to Statistical Learning* (2nd ed.) — https://www.statlearning.com/
4. **[PRML]** Bishop, *Pattern Recognition and Machine Learning* — https://www.microsoft.com/en-us/research/publication/pattern-recognition-machine-learning/

Review papers and tutorials will be provided throughout the semester. Slides and assignments will be linked from the [Course Schedule](schedule.md).

---

## Course Policies

### Attendance
There are 27 scheduled classes. Attendance is worth 5 points of your final grade.

- Each unexcused absence costs 1 point.
- Two late arrivals count as one absence.
- With more than five unexcused absences (fewer than 22 classes attended), you are not eligible for a passing grade.
- Excused absences, such as illness, emergencies, or conference travel, do not count against you. Contact me before class whenever possible.

The optional Q&A session on May 3 does not count toward attendance.

### Late work
You have five late days for the semester to use on homework, with no more than two on any one assignment. You do not need to give a reason; note it on your submission. Beyond your late days, homework loses 10% per day and is not accepted more than three days after its (extended) deadline. Late days do not apply to the project proposal, presentation, or final paper. If you have an illness or emergency, contact me as early as you can.

### Missed quizzes and presentations
There are no make-up quizzes. A missed quiz scores zero, but your lowest quiz score is dropped. 
One student is selected for mini-presentations at random at the start of class, so come prepared each time we begin a new topic. Each student presents at least once during the semester. If you present more than once, you will earn 1 point of extra credit toward your final grade.
If you have an excused absence that day, contact me before class to reschedule.

### Devices in class
Laptops, tablets, and phones are not allowed during **lecture sessions** unless the instructor indicates otherwise. Keep devices closed during quizzes. Bring your laptop to every **lab session** and to project presentations.

### Academic integrity and AI tools
Collaboration is encouraged, but all submitted work must reflect your own understanding. Use of AI tools must be acknowledged and must comply with SDS and UVA policies. AI tools are allowed for preparing mini-presentations. They are not allowed during quizzes or the final exam.

---

**Last Updated:** Dec 2026
