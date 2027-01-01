# AE/ENVE/GEOE 121: Computational Method (W2027)

|<img src="doc/img/civil_engineer.png" height="200">|**Instructor:** Chul Min Yeum (cmyeum@uwaterloo.ca) <br> **WEEF TA:** TBD (TBD@uwaterloo.ca) <br> **Class:** Mon (8:30-10:00 AM) and Wed (8:30-10:00 AM) at EIT-1015 <br> **Lab:** Mon (2:30 to 4:50 PM) at E2-1792 <br> **Office hours (TA)**: Visit the WEEF TA office (E2-1787) <br> **Office hours (Instructor)**: By appointment|
|:--------|:-----------|

**Key links**  
- [**LEARN**](https://learn.uwaterloo.ca/d2l/home/1355437)
- [**MATLAB Grader- New Tutorial: Computational Method**](https://grader.mathworks.com/courses/18318) 
- [**FAQ document**](qna)
- [**Course material**](comp_method_book_cm_s25.pdf)
- [**Kahoot**](tutorial/Kahoot)

<details>
<summary><strong>Courses in previous terms</strong></summary>

- [**Computational Method (Spring, 2026)**](old/s2026)
- [**Computational Method (Winter, 2025)**](old/w2025)
- [**Computational Method (Spring, 2024)**](old/s2024)
- [**Computational Method (Spring, 2022)**](old/s2022)
- [**Computational Method (Winter, 2022)**](old/w2022)
- [**Computational Method (Spring, 2021)**](old/s2021)
- [**Computational Method (Spring, 2020)**](old/s2020)
- [**Computational Method (Spring, 2019)**](old/s2019)

</details>

## Table of Contents
- [Course Description](#course-description)
- [Course Objectives](#course-objectives)
- [Getting Started](#getting-started)
- [Course Outline](#course-outline)
- [Tutorial](#tutorial)
- [Course Attendance](#course-attendance)
- [Course Calendar](#course-calendar)
- [Quiz](#quiz)
- [Policy for Cheating](#policy-for-cheating)
- [Communication](#communication)
- [Grading](#grading)
- [Note](#note)

## Course Description
**CIVE 121** introduces first-year engineering students to the **fundamentals of computer programming** using MATLAB. MATLAB’s readable syntax and built-in tools for data analysis make it an excellent choice for students learning to program for the first time. You will learn to break down engineering problems into manageable steps, translate those steps into programs using variables, conditional statements, loops, and functions, and test and debug your solutions. You will also learn to use vectors and matrices to organize and analyze engineering data and create plots to communicate your results.

**Keep in mind that the primary goal of this course is to develop your programming and problem-solving skills.** MATLAB serves as a tool for learning fundamental programming concepts that you can apply across different programming languages throughout your engineering studies and professional career.

The course consists of four main components:

* [**Lectures**](#course-outline) introduce key programming concepts through explanations and worked examples. Over 23 lectures, the instructor will cover the topics presented in the [*course material*](comp_method_book_cm_s25.pdf).
* [**Tutorials**](#tutorial) are **self-study resources** designed to reinforce your understanding of the concepts covered in lectures. Each module offers a wide range of practice problems available through [*Tutorial: Computational Method*](https://grader.mathworks.com/courses/180710) on MATLAB Grader.
* [**Programming Labs**](#programming-lab) provide hands-on experience in writing, testing, and debugging programs with guidance and feedback from teaching assistants. You are encouraged to start with the [**recommended practice problems**](#practice-problems-to-solve-first) for each module before attempting additional problems.
* [**Quizzes**](#quiz) assess your ability to read, write, and debug code independently. All four quizzes are cumulative and **must be completed on paper without AI assistance.**

## Course Objectives
By the end of the course, you should be able to do the following independently.

1. **Define an engineering problem** in terms of inputs, units, data type, and required outputs. 
2. **Develop an algorithm** and implement it in readable MATLAB scripts and functions using arrays, decisions, loops and built-in functions.
3. **Read and understand existing programs** by explaining how the code works and predicting its results without running it.
4. **Test and debug a program** using cases that expose errors, including errors in code that runs without warnings. Locate the cause in MATLAB, correct it and repeat the tests.
5. **Evaluate AI-generated code** by comparing it with your solution. Explain when each works and justify your choice with evidence.
6. **Adapt a program** when the requirements change. Extract information from data records and use a labelled plot to explain the result and its limitations.

## Getting Started

Review vectors, matrices and basic matrix operations from CIVE 115 (Linear Algebra). **No textbook purchase is required.**

1. **Set up MATLAB.** Sign in to [Waterloo’s MATLAB portal](https://www.mathworks.com/academia/tah-portal/university-of-waterloo-31483447.html) with your `userid@uwaterloo.ca` account. The campus licence lets you [install MATLAB](https://uwaterloo.atlassian.net/wiki/spaces/ISTKB/pages/284525621/MATLAB) on your computer or use [MATLAB Online](https://matlab.mathworks.com/) in your browser. You can also use a lab computer.
2. **Find the tutorials.** Open [MATLAB Grader](https://grader.mathworks.com/) using the link in your Winter 2027 invitation. Confirm that you can see the "New Tutorial: Computational Method".
3. **Complete the first assignment.** In MATLAB Grader, open **Getting Started**. Enter your solution and select **Run Script** to check the output. Select **Submit** to see the test results. This assignment is ungraded.

For screenshots, see [How to use MATLAB Grader](https://github.com/chulminy/AE_ENVE_GEOE_121/tree/master/doc/matlab_grader#matlab-grader-questions). The guide shows an earlier term, so use your Winter 2027 invitation to access the course.

For extra practice, try [MATLAB Onramp](https://matlabacademy.mathworks.com/details/matlab-onramp/gettingstarted) or [Programming in MATLAB](https://matlabacademy.mathworks.com/details/programming-in-matlab/lpmlprm). Optional references include Stormy Attaway’s[*MATLAB: A Practical Introduction to Programming and Problem Solving* and Holly Moore’s *MATLAB for Engineers*.


## Course Outline
All lectures will be held in person and will follow the [course notes](comp_method_book_cm_s25.pdf) prepared by the instructor.
Lectures are to deliver fundamental knowledge and information in each module and **are not to give a direction on how to solve quizzes**. However, all the practice problems were designed based on the course materials. Thus, if students do not find the relevance between them, they have not understood lectures yet and should carefully review them again. 

### Schedule

**All four quizzes are cumulative.** The last column shows the full range of modules covered by each quiz.

| Module | Topic | Lec. hrs | Total hrs | Quiz coverage |
| :---: | :--- | ---: | ---: | :--- |
| **Module 00** | Preliminaries | 1 | 1 | — |
| **Module 01** | Basic MATLAB Programming | 3 | 4 | — |
| **Module 02** | Vectors and Matrices | 4 | 8 | **Quiz 01** (01–02) |
| **Module 03** | Selection Statements | 3 | 11 | — |
| **Module 04** | Loops | 4 | 15 | **Quiz 02** (01–04) |
| **Module 05** | Built-in Functions | 3 | 18 | — |
| **Module 06** | Operators | 5 | 23 | **Quiz 03** (01–06) |
| **Module 07** | Functions | 5 | 28 | — |
| **Module 08** | Plotting | 1 | 29 | — |
| **Module 09** | Data Structures | 1 | 30 | — |
| **Module 11** | Text Manipulation | 1 | 31 | **Quiz 04** (01–07, 09, 11) |

The course has **32.5 scheduled lecture hours**. We will use **Lec 12** (1.5 hours) for **Practice Quiz 02**, leaving **31 hours** for instruction.

## Tutorial
Tutorials are **ungraded practice** for quizzes. Start with the [recommended problems](#practice-problems-to-solve-first) for each module. Open Matlab Grader through your Winter 2027 course invitation. 

### How to practise
1. **Predict the result.** Identify the inputs and required output. Work through a simple example by hand.
2. **Write your own solution.** Work independently in MATLAB without generative AI (GenAI), model solutions or videos. If your output differs from your prediction, use the debugger to find out why.
3. **Ask for help if needed.** After your first attempt, you may ask a classmate, a TA or GenAI for a hint, an explanation or another approach. Verify the advice yourself.
4. **Test your code in MATLAB Grader.** Copy your code into the matching problem. Select **Run Script** or **Run Function** to check the output, then **Submit** to run the tests. Fix errors in MATLAB and try again.
5. **Check your logic.** Passing every test does not guarantee your code is correct. Never hard-code answers. Try a case the tests might miss. If you are counting readings above 50 cm, does your code exclude exactly 50 cm?
6. **Study the model solution.** Type it into MATLAB, run it and change an input. Compare the logic with your own. 
7. **Try again independently.** Revise your original solution, then close both versions. **Solve a similar problem on paper without help and explain why your solution works.** You do not need to memorize the code.

### Using generative AI
I recommend using GenAI for help after you have tried a tutorial problem on your own. Ask it to explain a programming concept, clarify a MATLAB error message or suggest a test case. Check its advice in MATLAB and make sure you can explain why your solution works.

The rules below also apply to **AI code completion** in your editor.

| Activity | When you may use GenAI |
| --- | --- |
| Self-study and MATLAB Grader practice | **Only after you predict the result and attempt the problem yourself.** Test any suggested code and explain how it works. |
| Guided code reviews | Review the supplied code on your own. Then ask a classmate or GenAI to suggest an alternative approach. Test both approaches and explain which you would choose and why.|
| Independent exercises and ungraded practice quizzes | Work alone without GenAI or model solutions until the review begins. |
| Graded quizzes and final exam | **No GenAI or outside assistance.** The supplied MATLAB syntax sheet is the only permitted reference. |

[Waterloo recommends](https://uwaterloo.ca/students/blog/6-ways-genai-can-make-your-academic-life-easier-0) using [Microsoft Copilot](https://copilot.microsoft.com/) with your University account. Use examples you create yourself. Do not upload exams, restricted course materials, personal information or another student’s work to an AI service without permission.

### Practice Problems to Solve First
| Module        | Topic                    | Practice problems |
|:-------------:|:-------------------------|:------------------|
| **Module 00** | Preliminaries            | — |
| **Module 01** | Basic MATLAB Programming | `M01001` `M01013` `M01016` `M01017` `M01019` `M01020`<br/> `M01004` `M01018` `M01021` `M01022` `M01023` |
| **Module 02** | Vectors and Matrices     | `M02046` `M02047` `M02005` `M02013` `M02043` `M02044`<br/> `M02048` `M02049` `M02051` `M02015` `M02045` `M02050` |
| **Module 03** | Selection Statements     | `M03011` `M03007` `M03001` `M03010` |
| **Module 04** | Loop Statements          | `M04032` `M04035` `M04022` `M04033` `M04037` `M04001`<br/> `M04002` `M04034` `M04038` `M04039` |
| **Module 05** | Built-in Functions       | `M05024` `M05026` `M05027` `M05028` `M04040` `M05025`<br/> `M05029` `M05005` `M05018` `M05020` `M05030` |
| **Module 06** | Operators                | `M06020` `M06022` `M06021` `M06023` `M06024` `M05031`<br/> `M06002` `M06015` `M06017` `M06025` `M06026` |
| **Module 07** | Functions                | `M07052` `M07055` `M07002` `M07004` `M07035` `M07056`<br/> `M07059` `M07053` `M07054` `M07057` `M07058` `M07060` |
| **Module 08** | Plotting                 | — |
| **Module 09** | Data Structures          | `M09009` `M07061` `M07062` `M09005` `M09007` `M09001`<br/> `M09008` `M09010` `M09011` |
| **Module 10** | Text Manipulation        | `M11014` `M11016` `M11015` `M11017` `M11018` `M11019`<br/> `M11005` |

## Course Attendance
Lectures are your primary resource for learning the fundamentals of programming in MATLAB. Each topic builds on concepts introduced in earlier lectures. When you are new to programming, reading an AI-generated solution can give you a **false sense of understanding**. Answering questions in class helps you identify which concepts you can apply independently and where you need more practice. Attendance counts toward your grade to encourage consistent study throughout the term.

**How attendance marks work**  
- You’re expected to attend every lecture. I’ll use Kahoot throughout the term, sometimes when participation is low. I’ll select eight sessions at random for unannounced attendance checks.
- You earn 2.5 points for joining each selected session in person. Neither speed nor accuracy affects your mark.
- Join any six of the eight sessions to earn the full 15 points. You can miss two checks without losing marks, for example if you’re ill or have a job interview.

**Absences and records**  
You do not need to email the instructor or TA to explain your absence. Missed sessions earn no points and cannot be made up. If you need to request an exception, follow [Engineering’s absence procedures](https://uwaterloo.ca/engineering/undergraduate-students/getting-support/declaring-absences). Approved accommodations will be honoured. The teaching team will update your attendance record in LEARN. If you notice an error, email the TA with the lecture date and explain what needs to be corrected.

**Academic integrity**  
You must be physically present in class and use only your own Kahoot account to record attendance. Do not join remotely, share the PIN with an absent student or use another account to record attendance for someone else. Suspected violations will be handled under [Policy 71 – Student Discipline](https://uwaterloo.ca/secretariat/policies-procedures-guidelines/policy-71). For each student found responsible, I will recommend **a mark of zero for the entire attendance component (0/15)**. This applies equally to **the student who shares the PIN and the student who uses it to claim attendance remotely**.

## Course Calendar
![](doc/calendar-121.png)


## Quiz
The quizzes will be taked as a written tests. The problems are designed based on the through the MATLAB Grader like tutorials or lab assignments, and written tests. 

### Schedule 
|Quiz|Topics|Date|Duration|Location|Instruction|
|:---|:-------|:-----|:----|:----|:----|
|**Quiz 01**|Module 01 ~ 02|Feb 01|90 minutes|E2-1792 |TBD|
|**Quiz 02**|Module 01 ~ 04|Mar 01|TBD|E2-1792 |TBD|
|**Quiz 03**|Module 01 ~ 06|Mar 29|TBD|E2-1792 |TBD|
|**Quiz 04**|Module 01 ~ 07, 09, 11|TBD|150 minutes|TBD|TBD|

## Policy for Cheating 

**Quizzes and final exam**
Complete each quiz independently on paper. During the quize, you must not look at another student’s paper to check an answer, even briefly. Copying someone else’s work and knowingly allowing someone to copy yours are both academic offences. Giving or receiving unauthorized help, including through GenAI, is prohibited. I will recommend **a zero on the entire quiz or exam** for each student found responsible.

**Electronic devices**
Unless your approved accommodations specify otherwise, turn off all electronic devices, even a calculator, and store them out of reach before the assessment begins. Do not wear them, keep them in your pockets or leave them on your desk, even if they are switched off. This includes smartphones, smartwatches, smart glasses (including AI-enabled glasses), earbuds, headsets, concealed earpieces, hidden cameras and devices that can record, transmit or receive live audio or video.

**Approved accommodations**
If you require assistive technology for a quiz or exam, obtain prior approval from [AccessAbility Services (AAS)](https://uwaterloo.ca/accessability-services/). Only technology authorized under your accommodation plan is permitted. You must activate your accommodations for CIVE 121 and [schedule your assessment through the AAS Exam Centre](https://uwaterloo.ca/accessability-services/booking-exams). On quiz day, **report directly to the location assigned by AAS instead of the regular programming lab**.

**Reporting and penalties**
The teaching team will report suspected offences to the [Engineering Academic Integrity Office](https://uwaterloo.ca/engineering/undergraduate-students/policies-regulations/academic-integrity) under [Policy 71 – Student Discipline](https://uwaterloo.ca/secretariat/policies-procedures-guidelines/policy-71). The Faculty determines the final penalty. Additional penalties may apply, particularly for repeat offences.

          
## Communication  
**All course materials, schedules and policies will be posted on this course website.** Students are responsible for checking the website regularly. LEARN will be used for course announcements and online Q&A discussions. This course has a **full-time WEEF teaching assistant (TA)**. You are welcome to visit the WEEF TA’s office during regular working hours or ask questions through **Microsoft Teams**. Students are encouraged to ask questions, answer their classmates’ questions and share useful knowledge and resources. Please post general course-related questions on the **Discussion Forum on LEARN** so that everyone can benefit from the discussion. For personal matters or questions that require sharing your code or solutions, please contact the TAs or instructor directly by email.

## Grading  
|Component|Scores|
|:---|:-----|
|**Attendance**|15|
|**Quiz #1**| 10 |
|**Quiz #2**| 20 |
|**Quiz #3**| 25 |
|**Quiz #4**| 30 |
|**Total** |100| 

## Note

### Generative artificial intelligence
Generative artificial intelligence (GenAI) trained using large language models (LLM) or other methods to produce text, images, music, or code, like Chat GPT, DALL-E, or GitHub CoPilot, may be used for assignments in this class with proper documentation, citation, and acknowledgement. Recommendations for how to cite GenAI in student work at the University of Waterloo may be found through the Library: https://subjectguides.uwaterloo.ca/chatgpt_generative_ai. Please be aware that generative AI is known to falsify references to other work and may fabricate facts and inaccurately express ideas. GenAI generates content based on the input of other human authors and may therefore contain inaccuracies or reflect biases. 

In addition, you should be aware that the legal/copyright status of generative AI inputs and outputs is unclear. Exercise caution when using large portions of content from AI sources, especially images. More information is available from the Copyright Advisory Committee: https://uwaterloo.ca/copyright-at-waterloo/teaching/generative-artificial-intelligence  

You are accountable for the content and accuracy of all work you submit in this class, including any supported by generative AI. 

### Academic integrity
In order to maintain a culture of academic integrity, members of the University of Waterloo community are expected to promote honesty, trust, fairness, respect and responsibility. [Check <a href="https://uwaterloo.ca/academic-integrity/">the Office of Academic Integrity</a> for more information.]</p>

### Grievance 
A student who believes that a decision affecting some aspect of his/her university life has been unfair or unreasonable may have grounds for initiating a grievance. Read <a href="https://uwaterloo.ca/secretariat-general-counsel/node/100">Policy 70, Student Petitions and Grievances, Section 4</a>. When in doubt, please be certain to contact the department’s administrative assistant who will provide further assistance.</p>

### Discipline
A student is expected to know what constitutes academic integrity to avoid committing an academic offence, and to take responsibility for his/her actions. [Check <a href="https://uwaterloo.ca/academic-integrity/">the Office of Academic Integrity</a> for more information.] A student who is unsure whether an action constitutes an offence, or who needs help in learning how to avoid offences (e.g., plagiarism, cheating) or about “rules” for group work/collaboration should seek guidance from the course instructor, academic advisor, or the undergraduate associate dean. For information on categories of offences and types of penalties, students should refer to <a href="https://uwaterloo.ca/secretariat-general-counsel/node/97">Policy 71, Student Discipline</a>. For typical penalties, check <a href="https://uwaterloo.ca/secretariat-general-counsel/node/131">Guidelines for the Assessment of Penalties</a>.</p>

### Appeals
A decision made or penalty imposed under <a href="https://uwaterloo.ca/secretariat-general-counsel/node/100">Policy 70, Student Petitions and Grievances</a> (other than a petition) or <a href="https://uwaterloo.ca/secretariat-general-counsel/node/97">Policy 71, Student Discipline</a> may be appealed if there is a ground. A student who believes he/she has a ground for an appeal should refer to <a href="https://uwaterloo.ca/secretariat-general-counsel/node/99">Policy 72, Student Appeals</a>.</p>

### Note for students with disabilities 
<a href="https://uwaterloo.ca/disability-services/">AccessAbility Services</a>, located in Needles Hall, Room 1401, collaborates with all academic departments to arrange appropriate accommodations for students with disabilities without compromising the academic integrity of the curriculum. If you require academic accommodations to lessen the impact of your disability, please register with AccessAbility Services at the beginning of each academic term.</p>

### Turnitin.com
Text matching software (Turnitin®) may be used to screen assignments in this course. Turnitin® is used to verify that all materials and sources in assignments are documented. Students' submissions are stored on a U.S. server, therefore students must be given an alternative (e.g., scaffolded assignment or annotated bibliography), if they are concerned about their privacy and/or security. Students will be given due notice, in the first week of the term and/or at the time assignment details are provided, about arrangements and alternatives for the use of Turnitin in this course.</p>

<p>It is the responsibility of the student to notify the instructor if they, in the first week of term or at the time assignment details are provided, wish to submit alternate assignment.</p>
