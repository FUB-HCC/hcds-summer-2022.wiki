[🏠 ](https://github.com/FUB-HCC/hcds-summer-2022/wiki)&nbsp;
[:arrow_backward: 01 | Exercise](../wiki/01_exercise_A1)
:white_circle:
[03 | Exercise :arrow_forward:](../wiki/03_exercise)

# 02 | Exercise - Dataset Exploration
`03.05.22`

In this exercise session, we will recap and discuss the first steps of the typical data science workflow. In the second assignment, we will explore a well-known dataset, which we will also use in future exercises to cover topics like reproducibility or fairness.

## Agenda
- 10:15 - 10:25: Welcome and arrival
- 10:25 - 10:30: Organizational updates
- 10:30 - 11:00: First steps of DS workflow - What do I have to consider?
- 11:00 - 11:10: Assignment 2 introduction
- 11:10 - 11:40: Assisted programming
- 11:40 - 11:45: Goodbye and outlook

## Session notes
[Slides for the second exercise](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-02.pdf).

## Assignment 2 - Data Acquisition, Pre-processing and Data Analysis **[1 point]**
🕐 &nbsp; **Due: Tue, 2022-05-17 10:00 AM**

In this exercise you will be working with the [German Credit Data (GCD)][1]<sup>[1]</sup> dataset. We will also use this dataset in the following assignments, so now is the perfect opportunity to get acquainted with it. This dataset has been used in various scientific papers. Any time you spend with it now, you won't have to invest in a future assignment.

Create your group subfolder in `hcds-summer-2022/assignments/A2_GCD_Explo/` with your group name. Create a jupyter notebook file called `A2_GCD_Explo.ipynb` inside your group folder. You will use this notebook to work on the assignment's tasks and to document your steps. In the end, your group's final solution should be contained within the notebook. 

:exclamation: Don't forget to submit your group's final commit hash to the `Exercise Programming Assignment 2` Whiteboard assignment!


### Data Acquisition
Download the German Credit dataset from [here][1]. 

Read the `german.doc` file to understand more of what you just downloaded.

:mag: Look into the `german.data` file.

What can you already tell about this dataset? Where does it come from and how was the data collected? :pencil2: Write down your insights into a separate cell in your notebook! 

### Pre-processing
We want to process the dataset so that it is more human-readable. This will make gaining insights from it easier down the line.

1. Transform the `german.data` file into the CSV file format, i.e. `german_processed.csv`.
2. Add a header row with the attribute names.
3. Convert all categorical data points into something more human-understandable, e.g. `A42 -> furniture/equipment`.
4. Submit the final processed CSV file to your group folder (`hcds-summer-2022/assignments/A2_GCD_explo/GROUP`).

### Data Analysis
It is now time to explore the processed dataset. 

This task is intended to be open-ended so that you are able to explore and try out different ideas. You may use whatever data analysis methods you know. Draw inspirations from your prior knowledge and your background. 

You may look at the following topics for inspiration:

- [ ] What can you say about the features?
- [ ] What are the proportions of applicants belonging to a certain feature?
- [ ] How is the distribution of a feature?
- [ ] Who is considered to have a good or bad credit risk?

:pencil2: Document all of your insights inside your notebook! Describe what you are doing and your reasoning for it!

Make sure that all your visualizations are directly viewable when you open the file on Github. You may of course diverge from this if you have this *"super awesome visualization"* that is not rendered in Github's web view. In that case, please add a screenshot of that visualization to your folder. 

### Feedback
We are interested in your feedback to improve this course. We will read all of your feedback.  What you share may have a direct impact on the rest of the course, or future iterations of it. 

Add a file called `feedback.txt` to your group folder. 

Write down your feedback on the lecture, the exercises, or the assignments in the text file. Please also write down roughly how much time you needed for the assignment. You may also write about your insights, what you found interesting, or questions that you have.

### Checklist for Deliverables
- [ ] `A2_GCD_explo.ipynb`
- [ ] `german_processed.csv` 
- [ ] `feedback.txt`
- [ ] `commit hash`

***
### References
<sup>[1]</sup> Professor Dr. Hans Hofmann (1994). Statlog (German Credit Data) Data Set, UCI Machine Learning Repository.

[1]: https://archive.ics.uci.edu/ml/datasets/statlog+(german+credit+data) 
