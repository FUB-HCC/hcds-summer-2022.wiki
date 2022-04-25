# Tools
We will employ the commonly used data science workflow of Python and Jupyter Notebooks during this course. The [first assignment](https://github.com/FUB-HCC/hcds-summer-2022/blob/main/assignments/A1_R1_WarmUp/A1_WarmUp.ipynb) contains instructions for how this workflow looks like.

## Prerequisites
Please make sure that you have [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git), [Python](https://www.python.org/downloads/) and [Jupyter](https://jupyter.org/install) installed on your machine. The exercise files have been tested with python version `3.9.7`. If you have trouble running the exercise files, try using this version.

### Anaconda
If these tools are new to you, the simplest way to get everything running is by using [Anaconda](https://www.anaconda.com/). This will install Python, Jupyter, and the most commonly used data science packages on your machine. You can find the install instructions for your OS [here](https://docs.anaconda.com/anaconda/install/).

## Jupyter Notebooks
The jupyter notebook App can be launched in your browser by typing 
```
jupyter notebook
```
inside your terminal. You can then navigate to the `.ipynb` file and open it.

You can also start the notebook server using the Anaconda Navigator if you chose to use Anaconda.

Detailed instructions for launching a jupyter notebook (including how to change the startup folder) can be found [here](https://jupyter-notebook-beginner-guide.readthedocs.io/en/latest/execute.html).

There are also other ways to run a jupyter notebook. Many editors or IDEs have support for running notebooks directly within them, e.g. [VS Code](https://code.visualstudio.com/) or [PyCharm](https://www.jetbrains.com/pycharm/).

### Running a collaborative jupyter notebook
There are many sites available that offer collaboration services with jupyter notebooks (with a different degree of collaboration functionality). Here is a non-exhaustive list of options:
- [CoCalc](https://cocalc.com/features/jupyter-notebook)
- [Deepnote](https://deepnote.com/)
- [Google Colab](https://colab.research.google.com/)
- [Kaggle Kernels](https://www.kaggle.com/code)
- [Binder](https://mybinder.org/)
- [Curvenote](https://curvenote.com/)

Jupyter notebook is by itself running a local server. You can also host that that server and enable collaboration using the `--collaborative` flag.


## Installing Packages
You can install new python packages using [pip](https://pypi.org/project/pip/) or [conda](https://docs.conda.io/en/latest/). If you installed Anaconda you can also do this using the Anaconda Navigator.

The corresponding terminal commands are:

```
pip install PACKAGENAME
```

or

```
conda install PACKAGENAME
```

For the Anaconda Navigator you can install additional packages inside the `Environments` tab. Make sure that you select `not installed`or `all` when you are searching for a package. Detailed instructions can be found [here](https://docs.anaconda.com/anaconda/navigator/tutorials/manage-packages/).