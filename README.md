# CIVE 121: Computational Methods (W2027)

|<img src="doc/img/civil_engineer.png" height="200">|**Instructor:** Chul Min Yeum (cmyeum@uwaterloo.ca) <br> **WEEF TA:** TBD (TBD) <br> **Lecture:** Mon (8:30-09:50 AM) and Wed (8:30-09:50 AM) at EIT-1015 <br> **Lab:** Mon (2:30 to 4:50 PM) at E2-1792 <br> **Office hours (TA)**: Visit the WEEF TA office (E2-1787) <br> **Office hours (Instructor)**: By appointment|
|:--------|:-----------|

**Key links**  
- [**LEARN**](https://learn.uwaterloo.ca/d2l/home/1355437)
- [**MATLAB Grader-New Tutorial: Computational Method**](https://grader.mathworks.com/courses/180710) 
- [**FAQ document**](qna)
- [**Course Notes**](comp_method_book_cm_s25.pdf)
- [**Kahoot**](tutorial/Kahoot)

<details>
<summary><strong>Previous Course Offerings</strong></summary>

- [**Computational Method (Spring 2026)**](old/s2026)
- [**Computational Method (Winter 2025)**](old/w2025)
- [**Computational Method (Spring 2024)**](old/s2024)
- [**Computational Method (Spring 2022)**](old/s2022)
- [**Computational Method (Winter 2022)**](old/w2022)
- [**Computational Method (Spring 2021)**](old/s2021)
- [**Computational Method (Spring 2020)**](old/s2020)
- [**Computational Method (Spring 2019)**](old/s2019)

</details>

## Table of Contents
- [Course Description](#course-description)
- [Course Objectives](#course-objectives)
- [Getting Started](#getting-started)
- [Course Outline](#course-outline)
- [Course Calendar](#course-calendar)
- [Tutorial](#tutorial)
- [Programming Lab](#programming-lab)
- [Quiz](#quiz)
- [Grading](#grading)
- [Course Attendance](#course-attendance)
- [Academic Integrity During Assessments](#academic-integrity-during-assessments)
- [Communication](#communication)
- [University Policies and Student Resources](#university-policies-and-student-resources)

## Course Description
**CIVE 121** introduces first-year engineering students to the **fundamentals of computer programming** using MATLAB. MATLAB’s readable syntax and built-in tools for data analysis make it an excellent choice for students learning to program for the first time. You will learn to break down engineering problems into manageable steps, translate those steps into programs using variables, conditional statements, loops, and functions, and test and debug your solutions. You will also learn to use vectors and matrices to organize and analyze engineering data and create plots to communicate your results.

**Keep in mind that the primary goal of this course is to develop your programming and problem-solving skills.** MATLAB serves as a tool for learning fundamental programming concepts that you can apply across different programming languages throughout your engineering studies and professional career.

The course consists of four main components:

* [**Lectures**](#course-outline) introduce key programming concepts through explanations and worked examples. Over 23 lectures, the instructor will cover the topics presented in the [*course material*](comp_method_book_cm_s25.pdf).
* [**Tutorial**](#tutorial) are **self-study resources** designed to reinforce your understanding of the concepts covered in lectures. Each module offers a wide range of practice problems available through [*New Tutorial: Computational Method*](https://grader.mathworks.com/courses/180710) on MATLAB Grader.
* [**Programming Labs**](#programming-lab) provide hands-on experience in writing, testing, and debugging programs with guidance and feedback from teaching assistants. You are encouraged to start with the [**recommended practice problems**](#practice-problems-to-solve-first) for each module before attempting additional problems.
* [**Quiz**](#quiz) assess your ability to read, write, and debug code independently. All four quizzes are cumulative and **must be completed on paper without AI assistance.**

## Course Objectives
By the end of the course, you should be able to do the following independently.

1. **Define an engineering problem** in terms of inputs, units, data types, and required outputs. 
2. **Develop an algorithm** and implement it in readable MATLAB scripts and functions using arrays, decisions, loops and built-in functions.
3. **Read and understand existing programs** by explaining how the code works and predicting its results without running it.
4. **Test and debug a program** using cases that expose errors, including errors in code that runs without warnings. Locate the cause in MATLAB, correct it and repeat the tests.
5. **Evaluate AI-generated code** by comparing it with your solution. Explain when each works and justify your choice with evidence.
6. **Adapt a program** when the requirements change. Extract information from data records and use a labelled plot to explain the result and its limitations.

## Getting Started

Review vectors, matrices and basic matrix operations from CIVE 115 (Linear Algebra). **No textbook purchase is required.**

1. **Set up MATLAB.** Sign in to [Waterloo’s MATLAB portal](https://www.mathworks.com/academia/tah-portal/university-of-waterloo-31483447.html) with your `userid@uwaterloo.ca` account. The campus licence lets you [install MATLAB](https://uwaterloo.atlassian.net/wiki/spaces/ISTKB/pages/284525621/MATLAB) on your computer or use [MATLAB Online](https://matlab.mathworks.com/) in your browser. You can also use a lab computer.
2. **Find the tutorials.** Open [MATLAB Grader](https://grader.mathworks.com/courses/180710) using the link in your Winter 2027 invitation. Confirm that you can see the course titled "New Tutorial: Computational Method".
3. **Complete the first assignment.** In MATLAB Grader, open **Getting Started**. Enter your solution and select **Run Script** to check the output. Select **Submit** to see the test results. This assignment is ungraded.

For screenshots, see [How to use MATLAB Grader](https://github.com/chulminy/AE_ENVE_GEOE_121/tree/master/doc/matlab_grader#matlab-grader-questions). The guide shows an earlier term, so use your Winter 2027 invitation to access the course.

For extra practice, try [MATLAB Onramp](https://matlabacademy.mathworks.com/details/matlab-onramp/gettingstarted) or [Programming in MATLAB](https://matlabacademy.mathworks.com/details/programming-in-matlab/lpmlprm). Optional references include Stormy Attaway’s *MATLAB: A Practical Introduction to Programming and Problem Solving* and Holly Moore’s *MATLAB for Engineers*.


## Course Outline
All lectures will be held in person and will follow the [course notes](comp_method_book_cm_s25.pdf) prepared by the instructor. Lectures focus on developing your understanding of fundamental programming concepts and problem-solving strategies. **You should not expect every type of quiz question to be demonstrated in class.**

All practice problems and quiz questions are based on concepts introduced in the course. You are expected to apply these concepts independently to unfamiliar problems. If you have difficulty connecting a practice problem to the lecture material, revisit the relevant concepts and examples before seeking additional help.

### Module Schedule

**All four quizzes are cumulative.** The last column shows the full range of modules covered by each quiz.

| Module | Topic | Lec. hrs | Total hrs | Quiz coverage |
| :---: | :--- | ---: | ---: | :--- |
| **Module 00** | Preliminaries | 1 | 1 | — |
| **Module 01** | Basic MATLAB Programming | 3 | 4 | — |
| **Module 02** | Vectors and Matrices | 4 | 8 | **Quiz 01** (01–02) |
| **Module 03** | Selection Statements | 3 | 11 | — |
| **Module 04** | Loop Statements | 4 | 15 | **Quiz 02** (01–04) |
| **Module 05** | Built-in Functions | 3 | 18 | — |
| **Module 06** | Operators | 5 | 23 | **Quiz 03** (01–06) |
| **Module 07** | Functions | 5 | 28 | — |
| **Module 08** | Plotting | 1 | 29 | — |
| **Module 09** | Data Structures | 0.5 | 29.5 | — |
| **Module 11** | Text Manipulation | 1 | 30.5 | **Quiz 04** (01–07, 09, 11) |

**Note:** Module 10 is not covered in this course. Module numbering follows the original course materials.

The course consists of **23 lecture sessions**, including two sessions dedicated to ungraded practice quizzes (Lectures 12 and 23). The instructional hours allocated to each module are approximate and may be adjusted depending on student progress.

## Course Calendar
![CIVE 121 Winter 2027 Course Calendar](doc/calendar-121.png)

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
| Regular programming labs | Attempt the problem independently before using GenAI for hints, explanations or debugging assistance. |
| Independent exercises and ungraded practice quizzes | Work alone without GenAI or model solutions until the review begins. |
| Graded quizzes and final exam | **No GenAI or outside assistance.** |

[Waterloo recommends](https://uwaterloo.ca/students/blog/6-ways-genai-can-make-your-academic-life-easier-0) using [Microsoft Copilot](https://copilot.microsoft.com/) with your University account. Use examples you create yourself. Do not upload exams, restricted course materials, personal information or another student’s work to an AI service without permission.

### Practice Problems to Solve First
| Module        | Topic                    | Practice problems |
|:-------------:|:-------------------------|:------------------|
| **Module 00** | Preliminaries            | — |
| **Module 01** | Basic MATLAB Programming | `M01001` `M01013` `M01016` `M01017` `M01019` `M01020`<br/> `M01004` `M01018` `M01021` `M01022` `M01023` |
| **Module 02** | Vectors and Matrices     | `M02046` `M02047` `M02005` `M02013` `M02043` `M02044`<br/> `M02048` `M02049` `M02051` `M02015` `M02045` `M02050` |
| **Module 03** | Selection Statements     | `M03011` `M03007` `M03001` `M03010` |
| **Module 04** | Loop Statements          | `M04032` `M04035` `M04022` `M04033` `M04037` `M04001`<br/> `M04002` `M04034` `M04038` `M04039` |
| **Module 05** | Built-in Functions       | `M05024` `M05026` `M05027` `M05028` `M05025` `M05029` <br/> `M05005` `M05018` `M05020` `M05030` |
| **Module 06** | Operators                | `M06020` `M06022` `M06021` `M06023` `M06024` `M06002` <br/> `M06015` `M06017` `M06025` `M06026` |
| **Module 07** | Functions                | `M07052` `M07055` `M07002` `M07004` `M07035` `M07056` <br/> `M07059` `M07053` `M07054` `M07057` `M07058` `M07060` |
| **Module 08** | Plotting                 | — |
| **Module 09** | Data Structures          | `M09009` `M09005` `M09007` `M09001` `M09008` `M09010` <br/> `M09011` |
| **Module 11** | Text Manipulation        | `M11014` `M11016` `M11015` `M11017` `M11018` `M11019` <br/> `M11005` |

## Programming Lab
Programming labs provide an opportunity to apply the concepts introduced in lectures, develop your programming skills and receive assistance from the teaching assistants. During regular lab sessions, you are encouraged to work through the
recommended practice problems in MATLAB Grader and ask questions when you encounter difficulties. Regular programming labs are ungraded. However, selected lab sessions will be used for practice quizzes and graded quizzes. Please refer to the [Course Calendar](#course-calendar) for details.

## Quiz
All four quizzes are cumulative and must be completed independently on paper. Quiz questions are based on the concepts introduced in lectures and reinforced through MATLAB Grader tutorials and programming labs. You are expected to read, write, trace and debug MATLAB code without access to a computer. Quiz questions may require you to apply familiar programming concepts to unfamiliar engineering problems.

### Missed Quizzes
If you are unable to attend a scheduled quiz due to illness or other extenuating circumstances, follow the
[Faculty of Engineering's absence procedures](https://uwaterloo.ca/engineering/undergraduate-students/getting-support/declaring-absences)
and contact the instructor as soon as possible.

Students who self-declare an absence must contact the instructor within 24 hours of submitting their declaration.

**Appropriate accommodations and arrangements for missed quizzes will be discussed with the instructor on a case-by-case basis**,
taking into account individual circumstances and applicable University and Faculty policies. All approved accommodations and academic considerations will be honoured.

### Quiz Schedule 
| Assessment | Modules Covered | Date | Duration | Location | Weight |
|:-----------|:----------------|:-----|:---------|:---------|------:|
| **Quiz 01** | 01–02 | Monday, February 1 | 90 min | E2-1792 | 10% |
| **Quiz 02** | 01–04 | Monday, March 1 | TBD | E2-1792 | 20% |
| **Quiz 03** | 01–06 | Monday, March 29 | TBD | E2-1792 | 25% |
| **Quiz 04 (Final Exam)** | 01–07, 09, 11 | TBD | 150 min | TBD | 30% |

**Note:** Module 08 (Plotting) is covered in lectures but is excluded from the graded quizzes.

**Quiz 04 serves as the final examination for this course. There is no additional final examination.**


## Grading  
| Assessment | Weight |
|:-----------|-------:|
| Attendance | 15% |
| Quiz 01 | 10% |
| Quiz 02 | 20% |
| Quiz 03 | 25% |
| Quiz 04 (Final Exam) | 30% |
| **Total** | **100%** |

### Course Components

| Component | Purpose | Format | Graded |
|:----------|:--------|:-------|:------:|
| **Lectures** | Learn fundamental programming concepts | In person | Attendance only |
| **Tutorials** | Develop independent problem-solving skills | Self-study through MATLAB Grader | No |
| **Programming Labs** | Practise programming with TA assistance | In person | No* |
| **Practice Quizzes** | Prepare for written assessments | In person | No |
| **Quizzes** | Demonstrate independent programming skills | Written, in person | Yes |


## Course Attendance
Lectures are your primary resource for learning the fundamentals of programming in MATLAB. Each topic builds on concepts introduced in earlier lectures. When you are new to programming, reading an AI-generated solution can give you a **false sense of understanding**. Answering questions in class helps you identify which concepts you can apply independently and where you need more practice. Attendance counts toward your grade to encourage consistent study throughout the term.

**How attendance marks work**  
- You are expected to attend every lecture.
- Eight unannounced attendance checks will be conducted using Kahoot.
- You earn 2.5 points for joining each selected Kahoot session while physically present in class. Neither response speed nor accuracy affects your mark.
- Your attendance mark is capped at 15 points. Participating in any six of the eight attendance checks earns full marks.
- You may miss up to two attendance checks without losing marks.
- If you experience technical difficulties during an attendance check, notify the instructor or TA before leaving the classroom.

**Absences and records**  
You do not need to contact the instructor or TA about a missed lecture unless you are requesting academic consideration or an
accommodation. Missed sessions earn no points and cannot be made up. If you need to request an exception, follow [Engineering’s absence procedures](https://uwaterloo.ca/engineering/undergraduate-students/getting-support/declaring-absences). Approved accommodations will be honoured. The teaching team will update your attendance record in LEARN. If you notice an error, email the TA with the lecture date and explain what needs to be corrected.

**Academic integrity**  
You must be physically present in class and use only your own Kahoot account to record attendance. Do not join remotely, share the PIN with an absent student or use another account to record attendance for someone else. Suspected violations will be handled under [Policy 71 – Student Discipline](https://uwaterloo.ca/secretariat/policies-procedures-guidelines/policy-71). For each student found responsible, I will recommend **a mark of zero for the entire attendance component (0/15)**. This applies equally to **the student who shares the PIN and the student who uses it to claim attendance remotely**.

## Academic Integrity During Assessments

**Quizzes and final exam**
Complete each quiz independently on paper. During the quiz, you must not look at another student’s paper to check an answer, even briefly. Copying someone else’s work and knowingly allowing someone to copy yours are both academic offences. Giving or receiving unauthorized help, including through GenAI, is prohibited. I will recommend **a grade of zero for the entire assessment** for each student found responsible.

**Electronic devices**
Unless your approved accommodations specify otherwise, turn off all electronic devices, including calculators, and store them out of reach before the assessment begins. Do not wear them, keep them in your pockets or leave them on your desk, even if they are switched off. This includes smartphones, smartwatches, smart glasses (including AI-enabled glasses), earbuds, headsets, concealed earpieces, hidden cameras and devices that can record, transmit or receive live audio or video.

**Approved accommodations**
If you require assistive technology for a quiz or exam, obtain prior approval from [AccessAbility Services (AAS)](https://uwaterloo.ca/accessability-services/). Only technology authorized under your accommodation plan is permitted. You must activate your accommodations for CIVE 121 and [schedule your assessment through the AAS Exam Centre](https://uwaterloo.ca/accessability-services/booking-exams). On quiz day, **report directly to the location assigned by AAS instead of the regular programming lab**.

**Reporting and penalties**
The teaching team will report suspected offences to the [Engineering Academic Integrity Office](https://uwaterloo.ca/engineering/undergraduate-students/policies-regulations/academic-integrity) under [Policy 71 – Student Discipline](https://uwaterloo.ca/secretariat/policies-procedures-guidelines/policy-71). The Faculty determines the final penalty. Additional penalties may apply, particularly for repeat offences.
          
## Communication  
**All course materials, schedules and policies will be posted on this course website.** Students are responsible for checking the website regularly. LEARN will be used for course announcements and online Q&A discussions. This course has a **full-time WEEF teaching assistant (TA)**. You are welcome to visit the WEEF TA’s office during regular working hours or ask questions through **Microsoft Teams**. Students are encouraged to ask questions, answer their classmates’ questions and share useful knowledge and resources. Please post general course-related questions on the **Discussion Forum on LEARN** so that everyone can benefit from the discussion. For personal matters or questions that require sharing your code or solutions, please contact the TAs or instructor directly by email.

## University Policies and Student Resources

### Generative artificial intelligence

Generative artificial intelligence (GenAI) trained using large language models (LLMs) or other methods to produce text, images, music, or code, like ChatGPT, DALL-E, or GitHub Copilot, may be used for assignments in this class with proper documentation, citation, and acknowledgement. [Recommendations for how to cite GenAI in student work at the University of Waterloo may be found through the Library.](https://subjectguides.uwaterloo.ca/citationstyles/genaitools)

Please be aware that generative AI is known to falsify references to other work and may fabricate facts and inaccurately express ideas. GenAI generates content based on the input of other human authors and may therefore contain inaccuracies or reflect biases.

To protect your data, you should sign in to the University’s version of [Microsoft Copilot](https://copilot.microsoft.com/) with your UW ID. Other GenAI services may monitor your activity, track your location, use your input to train their models or reproduce it in responses to others. This can expose personal information or infringe intellectual property rights.

In addition, you should be aware that the legal/copyright status of generative AI inputs and outputs is unclear. Exercise caution when using large portions of content from AI sources, especially images. [More information is available from the Copyright Advisory Committee.](https://uwaterloo.ca/copyright-at-waterloo/teaching/generative-artificial-intelligence)

You are accountable for the content and accuracy of all work you submit in this class, including any supported by generative AI. You should be able to readily demonstrate your knowledge of your submissions. You should keep your sources, research and brainstorming notes, prompts and drafts. You may be asked to submit these materials, including earlier versions of your work, to show how you developed your ideas.

### Academic integrity

In order to maintain a culture of academic integrity, members of the University of Waterloo community are expected to promote honesty, trust, fairness, respect and responsibility.

For more information, visit the [Office of Academic Integrity](https://uwaterloo.ca/academic-integrity/).

### Grievance

A student who believes that a decision affecting some aspect of their university life has been unfair or unreasonable may have grounds for initiating a grievance. Read [Policy 70 – Student Petitions, Grievances and Requests for Reassessment, Section 7](https://uwaterloo.ca/secretariat/policy-70-student-petitions-grievances-and-requests). When in doubt, contact the department’s administrative assistant for further assistance.

### Discipline

A student is expected to know what constitutes academic integrity, to avoid committing an academic offence and to take responsibility for their actions. A student who is unsure whether an action constitutes an offence, who needs help understanding how to avoid academic offences (e.g., plagiarism or cheating), or who has questions about the rules governing group work and collaboration should seek guidance from the course instructor, academic advisor or undergraduate associate dean.

For information on categories of offences and types of penalties, students should refer to [Policy 71 – Student Discipline](https://uwaterloo.ca/secretariat/policies-procedures-guidelines/policy-71). For typical penalties, consult the [Guidelines for the Assessment of Penalties](https://uwaterloo.ca/secretariat/guidelines/guidelines-assessment-penalties).

### Appeals

A decision made or penalty imposed under [Policy 70 – Student Petitions, Grievances and Requests for Reassessment](https://uwaterloo.ca/secretariat/policy-70-student-petitions-grievances-and-requests) (excluding petition decisions) or [Policy 71 – Student Discipline](https://uwaterloo.ca/secretariat/policies-procedures-guidelines/policy-71) may be appealed if there are valid grounds for an appeal. Students who believe they have grounds for an appeal should refer to [Policy 72 – Student Appeals](https://uwaterloo.ca/secretariat/policies-procedures-guidelines/policy-72).

### Turnitin.com

Text-matching software (Turnitin®) may be used to screen assignments in this course. Turnitin® is used to verify that all materials and sources in assignments are documented. Students' submissions are stored on a U.S. server. Therefore, students who are concerned about their privacy or security must be given an alternative (e.g., a scaffolded assignment or an annotated bibliography).

Students will be informed of the arrangements and alternatives for using Turnitin® in this course during the first week of the term and/or when assignment details are provided.

Students who wish to complete an alternative assignment are responsible for notifying the instructor during the first week of the term or when assignment details are provided.

### Mental health supports

The University of Waterloo is committed to supporting your mental and emotional well-being. [Counselling Services](https://uwaterloo.ca/students/health-and-well-being/counselling-appointments) offers confidential support, including individual counselling, workshops and crisis support.

If you are experiencing difficulties, please reach out for support by calling **519-888-4096 (option 2)** or visiting the Counselling Services website.

### Accessibility services

The University of Waterloo recognizes its obligations under the Ontario Human Rights Code to accommodate students with known or suspected disabilities and disabling conditions, including medical conditions, injuries and the impacts of trauma, to the point of undue hardship.

[AccessAbility Services (AAS)](https://uwaterloo.ca/accessability-services/) collaborates with all academic departments and schools to facilitate appropriate academic accommodations for students with disabilities and disabling conditions without compromising the academic integrity of the curriculum.

If you believe you may require academic accommodations, including classroom or testing accommodations, please register with AccessAbility Services as early in the term as possible by completing the [online application](https://uwaterloo.ca/accessability-services/students/applying-academic-accommodations).

Students already registered with AccessAbility Services must activate their accommodations for each course at the beginning of every academic term through the AAS online system.

For further assistance, contact AccessAbility Services.

- **Phone:** 519-888-4567, ext. 35082
- **Email:** [access@uwaterloo.ca](mailto:access@uwaterloo.ca)
- **Location:** Needles Hall North, First Floor, Room 1401