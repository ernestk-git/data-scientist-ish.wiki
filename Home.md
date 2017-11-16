# Musings of a Data Science Student

Hi, my name is Ernest Kim and I am currently a student at the University of San Francisco, Masters of Analytics program.  Named 'Analytics' several years before 'data science' caught fire, this program takes neophyte data wranglers and turns them into full-fledged data scientists over a 12-month rigorous program of statistics, machine learning, deep learning and other areas of software development and maths.

Most of the students come from the sciences: computer science, math, engineering and various others.  However, I earned degrees in Philosophy and Political Science prior to joining the program.  Although I have tinkered with computers my entire life, I am writing from that perspective: a little knowledge of computers, a dip in the maths, but mostly from scratch.

This git contains lessons, best practices, projects, and other musings from my time at MSAN.  So let's begin:

## Setting up a Data Science Rig

[Initial Set-Up on an Ubuntu Box](./Initial-Set-Up-on-Ubuntu): Here you'll find descriptions and guides on setting up your own desktop box based on my own experiences.  I personally work on a MacBook (2017) with an SSH connection to my home PC for when I need the extra oomph.

[Initial Set-Up on MacOS X](./Initial-Set-Up-on-MacOS-X):  I describe the initial software I installed on my MacBook to assist my workflow.

[Initial Set-Up on Windows](https://www.ubuntu.com/download)

## Data Science Software

In total we will be setting up and utilizing the following packages, software, or libraries (based on MSAN requirements):

* [Python 2.7 and 3.6](): Our Bread and Butter for Deep Learning
* [R](): In our courses, utilized for statistics, regression and time series analysis
* [PySpark, Spark, Hadoop](): Distributed computing stuff
* Anaconda2 - Covered under the Python Installation Guide
* Git
* [PyTorch](): Deep Learning in Python
* [XGBoost](xgboost.md): Gradient Boosted Trees, with or without GPU acceleration
* Jeremy Howard's [FastAI Libraries](https://github.com/fastai/fastai)

I primarily work in Jupyter Notebooks with Anaconda Environments.  For Machine Learning or Deep Learning, I utilize the env created by [Jeremy Howard](http://course.fast.ai/) for his classes.  On top of the fast.ai environment, we will install GPU-accelerated XGBoost and cuda80, cudnn for PyTorch.

## My First Kaggle