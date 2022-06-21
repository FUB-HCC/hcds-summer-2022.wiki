[🏠 ](https://github.com/FUB-HCC/hcds-summer-2022/wiki)&nbsp;
[:arrow_backward: 07 | Exercise](../wiki/07_exercise_A4)
:white_circle:
[09 | Exercise :arrow_forward:](../wiki/09_exercise_A5)

# 08 | Exercise - Fairness Metrics and Bias Mitigation Algorithms
`14.06.22`

In this exercise session, we will discuss fairness metrics and bias mitigation algorithms. Most of them are used in the [AI Fairness 360 toolkit][7], so discussing them should help you with the [fourth programming assignment](../wiki/07_exercise_A4).

## Agenda
- 10:15 - 10:20: Welcome and arrival
- 10:20 - 10:25: Introductory questions
- 10:25 - 11:00: Fairness Metrics task
- 11:00 - 11:40: Bias Mitigation Algorithms task
- 11:40 - 11:45: Goodbye and outlook

## Session notes
[Slides for the eighth exercise][6].

## In-exercise Task: Fairness Metrics
The task is discussed during the exercise and the instructions can be found in the [session notes][6].

If you'd like to create a presentation, you may upload it under: `hcds-summer-2022/exercise/tasks/ex08/`.

### Resources
These resources should help with the task for your chosen metric.
- [Average odds difference](https://aif360.readthedocs.io/en/latest/modules/generated/aif360.sklearn.metrics.average_odds_difference.html)
- [Disparate impact ratio](https://aif360.readthedocs.io/en/latest/modules/generated/aif360.sklearn.metrics.disparate_impact_ratio.html)
- [Equalized odds](https://en.wikipedia.org/wiki/Equalized_odds?oldformat=true)
- [Conditional use accuracy equality](https://fairware.cs.umass.edu/papers/Verma.pdf)

## In-exercise Task: Bias Mitigation Algorithms
The task is discussed during the exercise and the instructions can be found in the [session notes][6].

### Resources
Here are the links to the original papers introducing the algorithms.
- [Optimized pre-processing][1]<sup>[1]</sup>
- [Disparate impact remover][2]<sup>[2]</sup>
- [Adversarial debiasing][3]<sup>[3]</sup>
- [Reject option classification][4]<sup>[4]</sup>

You may also make use of this great [overview for fairness-aware machine learning][5]<sup>[5]</sup> for your task presentations.

***
### References
<sup>[1]</sup> Calmon, F. P., Wei, D., Vinzamuri, B., Natesan Ramamurthy, K., and Varshney, K. R. Optimized preprocessing for discrimination prevention. In Advances in Neural Information Processing Systems 30, pp. 39924001, Long Beach, USA, December 2017.

<sup>[2]</sup> Feldman, M., Friedler, S. A., Moeller, J., Scheidegger, C., and Venkatasubramanian, S. Certifying and removing disparate impact. In Proceedings of the ACM SIGKDD International Conference on Knowledge Discovery and Data Mining, pp. 259–268, Sydney, Australia, August 2015.

<sup>[3]</sup> Zhang, B. H., Lemoine, B., and Mitchell, M. Mitigating unwanted biases with adversarial learning. In Proc. AAAI/ACM Conf. Artif. Intell., Ethics, Society, New Orleans, USA, February 2018. 

<sup>[4]</sup> Kamiran, F., Karim, A., and Zhang, X. Decision theory for discrimination-aware classification. In IEEE International Conference on Data Mining, pp. 924–929, 2012. doi: https://doi.org/10.1109/ICDM.2012.45.

<sup>[5]</sup> Dunkelau, J., Leuschel, M., Fairness-Aware Machine Learning An Extensive Overview


[1]: https://papers.nips.cc/paper/2017/file/9a49a25d845a483fae4be7e341368e36-Paper.pdf
[2]: https://dl.acm.org/doi/pdf/10.1145/2783258.2783311
[3]: https://dl.acm.org/doi/pdf/10.1145/3278721.3278779
[4]: https://mine.kaust.edu.sa/Documents/papers/ICDM_2012.pdf
[5]: https://www.phil-fak.uni-duesseldorf.de/fileadmin/Redaktion/Institute/Sozialwissenschaften/Kommunikations-_und_Medienwissenschaft/KMW_I/Working_Paper/Dunkelau___Leuschel__2019__Fairness-Aware_Machine_Learning.pdf
[6]: https://github.com/FUB-HCC/hcds-summer-2022/blob/main/exercise/HCDS22_Exercise-08.pdf
[7]: https://github.com/Trusted-AI/AIF360