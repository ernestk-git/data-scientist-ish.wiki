# Musings of a Data Science Student

This git contains lessons, best practices, projects, and other musings from my time as Data Scientist...so let's begin:

## Setting up a Data Science Rig

[Initial Set-Up on an Ubuntu Box](./Initial-Set-Up-on-Ubuntu): Here you'll find descriptions and guides on setting up your own desktop box based on my own experiences.  I personally work on a MacBook (2017) with an SSH connection to my home PC for when I need the extra oomph.

[Initial Set-Up on MacOS X](./Initial-Set-Up-on-MacOS-X):  I describe the initial software I installed on my MacBook to assist my workflow.

[Initial Set-Up on Windows](https://www.ubuntu.com/download)

## Data Science Software

In total we will be setting up and utilizing the following packages, software, or libraries (based on MSAN requirements):

* Python 2.7 and 3.6: Our Bread and Butter for Deep Learning
* R: In our courses, utilized for statistics, regression and time series analysis
* PySpark, Spark, Hadoop: Distributed computing stuff
* Git
* PyTorch: Deep Learning in Python
* XGBoost: Gradient Boosted Trees, with or without GPU acceleration
* Jeremy Howard's [FastAI Libraries](https://github.com/fastai/fastai)

I primarily work in Jupyter Notebooks with Anaconda Environments.  For Machine Learning or Deep Learning, I utilize the env created by [Jeremy Howard](http://course.fast.ai/) for his classes.  On top of the fast.ai environment, we will install GPU-accelerated XGBoost and cuda80, cudnn for PyTorch.

## My First Kaggle