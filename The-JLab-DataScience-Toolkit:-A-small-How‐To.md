This page aims to summarize the key aspects of the Jefferson Lab Data Science Toolkit. Moreover, it will highlight a few rules for writing and implementing a new module. 

# The composable Data Science Workflow
Nearly every research project conducted at the Jefferson Lab Data Science department involves the following four steps:
1. Load a data set (e.g. a pandas dataframe)
2. Prepare the data set (e.g. normalize all digits between 0 and 1)
3. Train and evaluate a model (e.g. a keras klassifier)
4. Run a post analysis (the plots that usually go into your report or publication)

You are most likely working on more than one project, thus it can be cumbersome to repeat these four steps every single time. This is the reason why this repository has been created: Avoid repetitive and redundant work. Shown below is the workflow containing the four steps presented above. The information flows from left to right.

![jdst_scheme](https://github.com/JeffersonLab/jlab_datascience_core/assets/19531538/2c58f59e-60fc-4cd7-9722-c966b6420947)

A unique feature of this workflow is that all components are modules that can be exchanged. For example: You want to analyze a data set with a GAN but also with a VAE for comparison. Instead of writing two workflows from scratch, you simply run the workflow above twice, each time with a different model module. The rest stays the same.

## The Workflow Modules
From now on, the individual workflow components will be called module. 
