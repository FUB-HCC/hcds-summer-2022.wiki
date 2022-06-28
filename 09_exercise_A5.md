[🏠 ](https://github.com/FUB-HCC/hcds-summer-2022/wiki)&nbsp;
[:arrow_backward: 08 | Exercise](../wiki/08_exercise)
:white_circle:
[10 | Exercise :arrow_forward:](../wiki/10_exercise)

# 09 | Exercise
`21.06.22`

In this exercise session, we will review and discuss the fourth assignment. After that, we will get familiar with a tool for explainable AI in the fifth assignment.

## Agenda
- 10:15 - 10:20: Welcome and arrival
- 10:20 - 11:00: Assignment 4 peer-review
- 11:00 - 11:30: Assignment 4 discussion
- 11:35 - 11:40: Assignment 5 introduction
- 11:40 - 11:45: Goodbye and outlook

## Session notes
[Slides for the ninth exercise](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-09.pdf).

## Assignment 5 - Explanation Method: LIME **[1 point]**
🕐 &nbsp; **Due: Tue, 2022-07-05 10:00 AM**

LIME was introduced as a model-agnostic local explanation method. It based on the work from [this paper][1] by Ribeiro et. al. It will be our starting point into the area of trying to explain "less interpretable" machine learning models' behaviors.

Create your group subfolder in `hcds-summer-2022/assignments/A5_Explanations/` with your group name. Create a jupyter notebook file called `A5_Explanations.ipynb` inside your group folder. You will use this notebook to work on the assignment's tasks and to document your steps. In the end, your group's final solution should be contained within the notebook. 

:exclamation: Don't forget to submit your group's final commit hash to the `Exercise Programming Assignment 5` Whiteboard assignment!

### LIME Introduction
We will use the tutorial [Basic usage, two class. We explain random forest classifiers.](https://marcotcr.github.io/lime/tutorials/Lime%20-%20basic%20usage%2C%20two%20class%20case.html) provided in the [LIME repository](https://github.com/marcotcr/lime) on GitHub as an introduction to LIME.
1. Get familiar with the [LIME GitHub repository](https://github.com/marcotcr/lime) on GitHub and read their README.
2. Follow the installation instructions in the [README](https://github.com/marcotcr/lime/blob/master/README.md) file.
3. Get the [tutorial notebook](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/assignments/A5_Explanations/LIME_tutorial_notebook.ipynb) running on your machines.:exclamation:Don't commit changes to this notebook!
4. Step through the notebook and understand what is happening in each line. :pencil2: Please add markdown cells to your notebook to document your understanding of what is happening. You can also write down the question you have in mind while stepping through the notebook, or include links or references you used to get a deeper understanding of the notebook.
5. Look at explanations for **at least three different documents** of the given [newsgroup dataset](https://scikit-learn.org/0.19/datasets/twenty_newsgroups.html) (currently document number 83 is used).
6. :pencil2: Add a new markdown cell and please answer the following questions: 
    - What did you learn about the model?
    - How _well_ do you think the classifier works and why?
    - How useful is LIME for a non-data-scientist (e.g. non-ML-experts or designers) and why?
    - What questions is LIME able to answer and why?
    - Would you incorporate tools like LIME into your data science practice and how?

:exclamation: If you experience any trouble running the notebook on your machine, you may try using one of the online jupyter notebook services listed under the [wiki's tools page](../wiki/00_tools).

### LIME Model Work
Now that you (hopefully) have an understanding of LIME's basic functionality, it is time to go back to the [South German Credit dataset](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/assignments/A3_Reproducibility/southern%20german%20credit/south_german_credit_data_preprocessed.csv)<sup>[2]</sup> you already know from the previous assignments.

1. Train a _"less interpretable"_ classifiers on the South German Credit data, or use your previous one.
2. Make use of LIME to generate local explanations for the predictions of your classifier.
3. :pencil2: Write down your insights.
   - Were the explanations helpful to you?
   - Do you think that LIME helps you better understand the model's behaviors? 
   - Are you more confident in your knowledge about the model than before?
4. :pencil2: What is the _gist_ of the model's prediction behavior? What is your understanding of it and how would you explain it to a non-expert? 

[Optional] You may repeat this process for different classifiers and look for differences in the explanations.

[Optional] Try LIME out with different datasets and models you find interesting and check out the different LIME [examples](https://github.com/marcotcr/lime/tree/master/doc/notebooks).

### Peer-Review
Assigned groups will review each other's submissions from the last assignment.

You can find the submission of your peers here: `/hcds-summer-2022/assignments/A4_Fairness/`

After you checked that the other group has actively done the assignment:
- Add the other group to the `done.txt` in the submission folder.
- Sign with your group name, e.g. group 1 (reviewed by group 6).

The assigned groups are:
```
Group_08 and Group_03,
Group_HJR and Group_02,
Group_04 and Group_01
```

### Feedback
We are interested in your feedback in order to improve this course. We will read all of your feedback and evaluate it. What you share may have a direct impact on the rest of the course, or future iterations of it. 

Add a file called `feedback.txt` to your group folder. 

Write down your feedback on the lecture, the exercises, or the assignments in the text file. Please also write down roughly how much time you needed for the assignment. You may also write about your insights, what you found interesting, or questions that you have.

### Checklist for Deliverables
- [ ] `A5_Explanations.ipynb`
- [ ] `feedback.txt`
- [ ] `commit hash`

***
### References
<sup>[1]</sup> M. T. Ribeiro, S. Singh, and C. Guestrin, “‘Why Should I Trust You?’: Explaining the Predictions of Any Classifier,” arXiv:1602.04938 [cs, stat], Aug. 2016, Accessed: Jun. 16, 2022. [Online]. Available: http://arxiv.org/abs/1602.04938

<sup>[2]</sup> Ulrike Grömping (2019). South German Credit Data Set, UCI Machine Learning Repository.

[1]: https://arxiv.org/abs/1602.04938
[2]: https://archive.ics.uci.edu/ml/datasets/South+German+Credit



