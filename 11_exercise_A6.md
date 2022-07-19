[🏠 ](https://github.com/FUB-HCC/hcds-summer-2022/wiki)&nbsp;
[:arrow_backward: 10 | Exercise](../wiki/10_exercise)
:white_circle:
[12 | Exercise :arrow_forward:](../wiki/12_exercise)

# 11 | Exercise
`05.07.22`

In this exercise session, we will review and discuss the fifth assignment. After that, we will get familiar with designing an explanation interface.

## Agenda
- 10:15 - 10:20: Welcome and arrival
- 10:20 - 10:50: Assignment 5 presentation
- 10:50 - 11:20: Assignment 5 discussion
- 11:20 - 11:25: Assignment 6 introduction
- 11:25 - 11:40: Designing Explanation Systems presentation
- 11:40 - 11:45: Goodbye and outlook    

## Session notes
[Slides for the eleventh exercise](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-11.pdf).

## Assignment 6 - Designing an Explanation Interface **[1 point]**
🕐 &nbsp; **Due: Tue, 2022-07-19 10:00 AM**

This assignment will give you the opportunity to put your gained knowledge of interpretability and explanations into practice. You will create a low-fidelity explanation interface for a real-life hypothetical scenario, based on the experience you gained during the course and your assignment work with credit data.

:exclamation: Make use of the items in the `Resources` section down below for guidance on the assignment! 

Create your group subfolder in `hcds-summer-2022/assignments/A6_Exp_Int/` with your group name. Create a PDF file called `A6_Exp_Int.pdf` inside your group folder. In the end, your group's final solution should be contained within this single PDF file. 

:exclamation: Don't forget to submit your group's final commit hash to the `Exercise Programming Assignment 6` Whiteboard assignment!

### Domain characterization
The first step in designing an explanation system is understanding the system's domain and the needs of the intended users. Imagine this hypothetical scenario:

***
You are working in a team that develops an *"AI-powered decision support system"*, which goal is to help its users make an informed decision in the credit loan approval process. Based on several attributes of a loan applicant, your system is predicting their credit rating. In the end, you want to showcase this rating to the system's users and explain how this rating was derived. However, these explanations are still not implemented. Although your system is very sophisticated, you have an expert's understanding of its functionality. You know of current explanation methods, but you find them too complex for non-experts. Together with your team, you now have to find an appropriate way to explain your system's decisions to the target users.
***

In order to be able to work on the tasks, you have to put yourself in the position of the developers of this hypothetical decision support system. You are allowed to take creative liberties with the scenario and the system if you so wish to. 

Normally, we would have elicited the explanation needs of users through multiple rigorous data collection methods **with** and **without** active user involvement. For this assignment, we assume that this has already been done. The results were the following user questions for one specific target user.

**User Questions** for a loan officer, working in the credit department of a bank and responsible for managing credit risk and loan approval:
- What is the meaning of the score?
- When is a score considered to be good or bad?
- How did the score come to be?
- What is the relevant information for this applicant? (payment history, background, reasons for the loan, etc.)
- Is the score impacted by sensitive attributes like sex or race?
- Can I trust the score?
- How confident is the decision support system in its prediction?

Most loan officers have a bachelor's degree in the field of business or finance. They have knowledge in accounting, reading financial reports, and analytics.

### Explanation abstractions
With these questions established, you can now think about the explanations your system should provide.

**Task 6.1**: 
- Map the user questions to abstract system tasks/actions that can be done to help answer these questions.

For example, if the user question wants to know the best time to visit a crowded place the abstract task could be to determine the usual distribution of visitors throughout the day.

- :pencil2: Write down tasks/actions and include them in your `A6_Exp_Int.pdf` file. 

Keep the description of these actions short (not more than 15 words)! 

### Explanation representations and interaction design
<!-- In the best case, you would involve domain experts and target users in something like a **participatory design** workshop to generate a prototype for your explanation interface. But you don't have access to that for this assignment. -->
Now we finally want to create the explanations that the target users will be able to interact with in the end. For that, we have to decide how the explanations should look and how you can move between them. The result will be a low-fidelity prototype of your explanation interface.

**Tasks 6.2**: 
- Create a simple mockup for a base interface view for your *"AI-powered decision support system"*. This is the view that is displaying the predicted credit rating to the user.
- Think about appropriate ways to represent your explanations to the target user. They should be based on your identified tasks from above and answer the target user's explanation needs. Create mockups of how they would look! 

These mockups should be **low-fidelity** (they may simply be drawn on a piece of paper and then scanned and included in your pdf). You also **don't have to** create mockups of your explanations for all user questions! Do **at least two** explanation mockups so that you can have an interaction between them later.

- Design the interaction between your base view and your explanation representations in a meaningful way and keep the user experience in mind. Visualize the interactions through connections between the different components!

Make sure to name your components and describe your interactions so that another person is able to understand what is shown!

:exclamation: Here is a reminder to review the resources below for examples, guidance, and prototyping tools. 

<!-- Look at the principles of good design page from the [lecture 09 slides](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/lecture/HCDS22-09_Interpretability.pdf). -->

### Evaluation
Normally, you would evaluate your low-fidelity prototypes with your intended audience and iterate on the feedback. However, this is not possible in the scope of this assignment.

Instead, we will be looking together at your prototypes in the exercise session on `June 19th, 2022` and provide feedback on them.

### Comparison with other users
We only looked at one type of potential target user. Think about the explanation needs of yourselves, as the **developer** of the system. How would your explanation needs differ from the ones of the target user? What changes would you implement in your low-fidelity prototype?

**Tasks 6.3**: 
- :pencil2: Document your answers to these questions. You may also visualize your changes in the low-fidelity prototype.

### Resources
It is recommended that you review the slides from the lecture and the previous exercise. There are also some other pages providing tips regarding the design.
- [Slides from exercise 11](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-11.pdf) Starting from page 6. Provides an example to designing explanation systems by Anuyah et. al.<sup>[1]</sup> that this assignment is based upon
- [Slides from exercise 12](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-12.pdf)
- All lecture slides covering explanations: [lecture 8](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/lecture/HCDS22-08_Explainability.pdf), [lecture 9](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/lecture/HCDS22-09_Interpretability.pdf), [lecture 10](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/lecture/HCDS22-10_Evaluting.pdf)
- [Self-explanation Scorecard and Design Principles for Human-centered Explainable Systems][2]<sup>[2]</sup> (starting from page 6)
- [Explainable AI Guidelines](https://experience.sap.com/fiori-design-web/explainable-ai/) (only the non-SAP software specific parts)
- [Guidelines for Human-AI Interaction Design](https://www.microsoft.com/en-us/research/blog/guidelines-for-human-ai-interaction-design/)

**Tools**

Here are some tools that you can use in the creation of your low-fidelity prototype. As already mentioned, they are **not required** and something drawn on paper is just as valid.
- [Figma](https://www.figma.com/)
- [Balsamiq](https://balsamiq.com/)
- [Penpot](https://penpot.app/)
- [Adobe XD](https://www.adobe.com/products/xd.html)
- [Invision](https://www.invisionapp.com/)
- [Miro](https://miro.com/)
- [Pencil](https://pencil.evolus.vn/)

## Peer-Review
🕐 &nbsp; **Due: Tue, 2022-07-26 10:00 AM**
Assigned groups will review each other's submissions from the assignments.

:exclamation: Because this is the last assignment, you will have to do two peer-reviews, one for assignment 5 and one for assignment 6, after its deadline on July 19th, 2022. 

The **deadline** for both peer-reviews is **July 26th, 2022 at 10 AM**.

You can find the submission of your peers here: `/hcds-summer-2022/assignments/A5_Explanations/`, and here: `/hcds-summer-2022/assignments/A6_Exp_Int/`

The assigned groups for the peer-review of **A5** are:
```
Group_08 and Group_01,
Group_HJR and Group_02,
Group_04 and Group_03,
```

The assigned groups for the peer-review of **A6** are:
```
Group_08 and Group_02,
Group_HJR and Group_01,
Group_04 and Group_03,
```

After you checked that the other group has actively done the assignment:
- Add the other group to the `done.txt` in the respective submission folder.
- Sign with your group name, e.g. group 1 (reviewed by group 6).

### Feedback
We are interested in your feedback in order to improve this course. We will read all of your feedback and evaluate it. What you share may have a direct impact on the rest of the course, or future iterations of it. 

Add a file called `feedback.txt` to your group folder. 

Write down your feedback on the lecture, the exercises, or the assignments in the text file. Please also write down roughly how much time you needed for the assignment. You may also write about your insights, what you found interesting, or questions that you have.

### Checklist for Deliverables
- [ ] `A6_Exp_Int.pdf`
- [ ] `feedback.txt`
- [ ] `commit hash`

***
### References
<sup>[1]</sup> O. Anuyah, W. Fine, and R. Metoyer, “Design Decision Framework for AI Explanations,” Mensch und Computer, p. 7, 2021.

<sup>[2]</sup> S. T. Mueller et al., “Principles of Explanation in Human-AI Systems,” p. 10, 2020.


[1]: https://dl.gi.de/bitstream/handle/20.500.12116/37372/Contribution_237__a.pdf?sequence=1&isAllowed=y
[2]: https://arxiv.org/ftp/arxiv/papers/2102/2102.04972.pdf