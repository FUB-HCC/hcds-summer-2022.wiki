[🏠 ](https://github.com/FUB-HCC/hcds-summer-2022/wiki)&nbsp;
[:arrow_backward: 06 | Exercise](../wiki/06_exercise)
:white_circle:
[08 | Exercise :arrow_forward:](../wiki/08_exercise)

# 07 | Exercise - Fairness
`07.06.22`

In this exercise session, we will review and discuss the third assignment. After that, we will get familiar with a tool for bias mitigation in the forth assignment.

## Agenda
- 10:15 - 10:20: Welcome and arrival
- 10:20 - 11:00: Assignment 3 peer-review
- 11:00 - 11:30: Assignment 3 discussion
- 11:35 - 11:40: Assignment 4 introduction
- 11:40 - 11:45: Goodbye and outlook

## Session notes
[Slides for the seventh exercise](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-07.pdf).

## Assignment 4 - Fairness Tools **[1 point]**
🕐 &nbsp; **Due: Tue, 2022-06-21 10:00 AM**

In this assignment we will be looking at the [AI Fairness 360 toolkit][1]. It is an "extensible open-source library containing techniques developed by the research community to help detect and mitigate bias in machine learning models throughout the AI application lifecycle"<sup>[1]</sup>. The corresponding paper introducing it by R. K. E. Bellamy et al.<sup>[2]</sup> is available [here][2].

Create your group subfolder in `hcds-summer-2022/assignments/A4_Fairness/` with your group name. Create a jupyter notebook file called `A4_Fairness.ipynb` inside your group folder. You will use this notebook to work on the assignment's tasks and to document your steps. In the end, your group's final solution should be contained within the notebook. 

:exclamation: Don't forget to submit your group's final commit hash to the `Exercise Programming Assignment 4` Whiteboard assignment!

### AIF360
AI Fairness 360 package includes multiple methods for computing different fairness metrics and algorithms for bias mitigation.

In this task, you will get familiar with AIF360. You will use it to try to detect and mitigate bias on a self-chosen dataset. Many of the metrics and algorithms this toolkit provides will probably be new to you. Use this opportunity to read up on some of them and to deepen your knowledge on the area of fairness and bias mitigation.

1. Follow the [AIF360 installation instructions][1] under the setup section of the repository's README file. 
   - Install the `aif360` package on your machine.
   - Install the required dependencies for the algorithms, e.g. `pip install 'aif360[notebooks, OptimPreproc, LFR, AdversarialDebiasing, DisparateImpactRemover]'`
2. Carefully read the [guidance page][3].
3. Go through the [first tutorial notebook][4] on the, now familiar to you, German Credit dataset. 
   - You may also want to take a look at the second tutorial notebook and other examples [here][5].
4. Choose one of the provided [common datasets](https://aif360.readthedocs.io/en/stable/modules/datasets.html#common-datasets) to work with. 
   - **[Optional]** Create a AIF360 dataset out of the *South German Credit* dataset and use that one for the rest of the assignment.
5. Select a protected attribute from your chosen dataset for the next steps.
6. Compute multiple fairness metrics on that attribute (minimum: 4).
7. Try to mitigate bias using one of the bias mitigation algorithms provided by the toolkit. 
   1. If required by the algorithm, **train a classifier on the data**. 
   - What types of bias mitigation algorithm are available. :pencil2: Write down your answer in a markdown cell.
   - :pencil2: Do you see a difference between the different types of algorithms?
8. Compute your fairness metrics again after the mitigation step.
9. Compare your pre- and post mitigation metrics.
   1.  If you trained a classifier, evaluate it's performance before and after the mitigation.ß
   - :pencil2: What changes are you able to witness? 

**Repeat steps 6 to 9 again for at least four different bias mitigation algorithms**. After that, you can also look into a different protected attribute.

pencil2: Write down the differences between the results of your mitigation steps.


### Fairness Tools Overview
Do a research on other fairness tools that are currently available. What are their use cases? Have some of them been used in the development of commercial products? Take a closer look on at least three other tools.

:pencil2: Document your findings.

### Feedback
We are interested in your feedback in order to improve this course. We will read all of your feedback and evaluate it. What you share may have a direct impact on the rest of the course, or future iterations of it. 

Add a file called `feedback.txt` to your group folder. 

Write down your feedback on the lecture, the exercises, or the assignments in the text file. Please also write down roughly how much time you needed for the assignment. You may also write about your insights, what you found interesting, or questions that you have.

### Checklist for Deliverables
- [ ] `A4_Reproducibility.ipynb`
- [ ] `feedback.txt`
- [ ] `commit hash`

***
### References
<sup>[1]</sup> AI Fairness 360 (AIF360) GitHub repository, Available: https://github.com/Trusted-AI/AIF360

<sup>[2]</sup> R. K. E. Bellamy et al., “AI Fairness 360: An Extensible Toolkit for Detecting, Understanding, and Mitigating Unwanted Algorithmic Bias,” arXiv:1810.01943 [cs], Oct. 2018, Accessed: Mar. 24, 2022. [Online]. Available: http://arxiv.org/abs/1810.01943


[1]: https://github.com/Trusted-AI/AIF360
[2]: https://arxiv.org/abs/1810.01943
[3]: https://aif360.mybluemix.net/resources#guidance
[4]: https://github.com/Trusted-AI/AIF360/blob/master/examples/tutorial_credit_scoring.ipynb
[5]: https://github.com/Trusted-AI/AIF360/tree/master/examples


