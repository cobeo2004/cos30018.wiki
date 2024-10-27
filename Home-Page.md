# Stock Price Prediction System - COS30019 Option B

## Overview
### This project aims to develop a stock price prediction model using `Python` and `Tensorflow`. This system will handle **fetching data** from stocks, **clean** it and **create** a predictive model that could be used for **predicting** the stock price and **visualing** the graph.

## Author
### - Simon Nguyen.

##  Weekly Tasks
### Here are the weekly tasks that will get upgrade every single week
- `W3 - Task B.1: Set Up`:
    - Source code for [`v0.1`](https://github.com/cobeo2004/cos30018/tree/main/Week1/v0.1).
    - Source code for [`P1`](https://github.com/cobeo2004/cos30018/tree/main/Week1/P1).
    - Source code for [`P2`](https://github.com/cobeo2004/cos30018/tree/main/Week1/P2).
    - [`Weekly Report`](https://github.com/cobeo2004/cos30018/blob/main/Week1/Week%201%20Report.pdf)
- `W4 - Task B.2: Data Processing I`:
    - Source code for [`v0.2`](https://github.com/cobeo2004/cos30018/tree/main/Week2/v0.2).
    - [`Weekly Report`](https://github.com/cobeo2004/cos30018/blob/main/Week2/Report/Week%202%20Report.pdf)
- `W5 - Task B.3: Data Processing II`:
    - Source code for [`v0.2`](https://github.com/cobeo2004/cos30018/tree/main/Week3/v0.2).
    - [`Weekly Report`](https://github.com/cobeo2004/cos30018/blob/main/Week3/Report/Week%203%20Report.pdf)
- `W6 - Task B.4: Machine Learning I`:
    - Source code for [`v0.3`](https://github.com/cobeo2004/cos30018/tree/main/Week4/v0.2).
    - [`Weekly Report`](https://github.com/cobeo2004/cos30018/blob/main/Week4/Report/Week%204%20Report.pdf)
- `W7 - Task B.5: Machine Learning II`:
    - Source code for [`v0.4`](https://github.com/cobeo2004/cos30018/tree/main/Week5/v0.4).
    - [`Weekly Report`](https://github.com/cobeo2004/cos30018/blob/main/Week5/Report/Week%205%20Report.pdf)
- `W9 - Task B.6: Machine Learning III`:
    - Source code for [`v0.5`](https://github.com/cobeo2004/cos30018/tree/main/Week6/v0.5).
    - [`Weekly Report`](https://github.com/cobeo2004/cos30018/blob/main/Week6/Report/Week%206%20Report.pdf)
- `W12 - Task B.7: Machine Learning IV - Extension`:
    - Source code for [`v0.6`](https://github.com/cobeo2004/cos30018/tree/main/Week6/v0.6).
    - [`Weekly Report`](https://github.com/cobeo2004/cos30018/blob/main/Week6/Report/report.pdf)

## Technology
- [`Python V3.11+`](https://www.python.org/) as the main **programming langauge**.
- [`Anaconda`](https://www.anaconda.com/) as the main **virtual environment and distributor**.
- [`Tensorflow`](https://www.tensorflow.org/?hl=en) as the main framework for **creating neural network**.
- [`Scikit-learn`](https://scikit-learn.org/stable/) as them main library for **classifying, regressing and clustering**.
- [`Numpy`](https://numpy.org/) for handling **multiple-dimension arrays.**

## Initial setup
### Here is the initial setup procedure for creating an virtual environment using `Anaconda`.
- Refer to [`Anaconda`](https://www.anaconda.com/) for downloading procedure for the `CLI` and the `GUI` version.
- Once the `Anaconda` is installed, using the below command to create an `Python v3.11` with the name `test-env`:
    ```sh
    conda create -n test-env python=3.11
    ```
- Once the `conda` environment is created, you can check if your env is existed or not by typing the following command:
    ```sh
    conda env list
    # OUTPUT:

    # conda environments:
    #
    base                  *  /Users/<name>/miniconda3
    test-env              * /Users/<name>/miniconda3/test-env

    ```
- To **activate** the `conda` environment, type the command below to **activate** the environment:
    ```
    conda activate test-env
    ```
- To **check** if the environment is successfully created, simply check `Python` version by using:
    ```
    python --version # Or python -V
    ```
### With each sub-folder, there should be a `requirements.txt` file that indicates the required libraries. Make sure that you have created a virtual environment, then simply use this command to install all libraries in one:

    pip install -U -r requirements.txt



