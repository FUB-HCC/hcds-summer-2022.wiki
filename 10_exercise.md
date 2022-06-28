[🏠 ](https://github.com/FUB-HCC/hcds-summer-2022/wiki)&nbsp;
[:arrow_backward: 09 | Exercise](../wiki/09_exercise_A5)
:white_circle:
[11 | Exercise :arrow_forward:](../wiki/11_exercise_A6)

# 08 | Exercise - Interpretable Explanations
`28.06.22`

In this exercise session, we discuss how interpretable current explanation methods are to experts and non-experts.

## Agenda
- 10:15 - 10:20: Welcome and arrival
- 10:20 - 10:25: Introductory questions
- 10:25 - 10:50: SHAP Demonstration
- 10:50 - 11:00: Input on explanation types
- 11:00 - 11:35: Interpretable Explanations Task
- 11:35 - 11:40: Challenges in current explanation methods
- 11:40 - 11:45: Goodbye and outlook

## Session notes
[Slides for the tenth exercise][2].

## SHAP Demonstration
We'll be looking at one of the most popular explanation tools in a demo session. The tool was first proposed by Lundberg and Lee in the paper *"A Unified Approach to Interpreting Model Predictions"*, which you can find [here][1]<sup>[1]</sup>.

## In-exercise Task: Interpretable Explanations
<!-- The task is discussed during the exercise and the instructions can be found in the [session notes][2]. -->

Imagine yourself working in a team that develops an *"AI-powered decision support system"*, which goal is to help its users make an informed decision in the credit loan approval process. Based on several attributes of a loan applicant, your system is predicting their credit rating. In the end, you want to showcase this rating to the system's users and explain how this rating was derived. However, these explanations are still not implemented. Although your system is very sophisticated, you have an expert's understanding of its functionality. You know of current explanation methods, but you find them too complex for non-experts. Together with your team, you now have to find an appropriate way to explain your system's decisions to a lay-person.

**Task:**  Think about possible ways to explain such complex decisions to non-experts. Based on your thoughts, create a design mockup of what such a more interpretable explanation could look like (e.g. on paper).

What you may consider:
- There are multiple users of the system with very different needs. How could you help fulfill them?
- The context of the decisions and how they are delivered.
- What are possible mental models that the users may have?
- What is making current explanations hard to interpret?
- What kind of abstractions are necessary?

Because of the limited time in the exercise, **focus on one aspect** that you would like to address.

If you create a presentation, you may upload it under: `hcds-summer-2022/exercise/tasks/ex10_explanations/`.


***
### References
<sup>[1]</sup> S. M. Lundberg and S.-I. Lee, “A Unified Approach to Interpreting Model Predictions,” NIPS 2017


[1]: https://papers.nips.cc/paper/2017/file/8a20a8621978632d76c43dfd28b67767-Paper.pdf
[2]: https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-10.pdf
[3]: https://github.com/slundberg/shap
