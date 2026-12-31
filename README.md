# Spam Detection

Spam is an issue that has persisted since the beginning of email. It makes up a great deal of email flows and causes a great deal of disruption each year. For example, each year millions of users fall victim to scams which are delivered through mass spam emails. Furthermore, spam often causes disruption to computer systems, which damages property and hinders productivity. It is for reasons such as this that companies invest time and money into sophisticated spam-filtering systems. For this project, I will be attempting to create an SMS spam-filtering model using machine learning. 

## Project outline

> 1. Explore and preprocess the data with `Pandas, Matplotlib and Seaborn`
> 2. Train and evaluate multiple models, identifying the most suitable one using `Scikit-Learn`
> 3. Export the model using `Pickle`
> 4. Contain the model in a virtual environment using `Poetry`
> 5. Create a `Docker` image and push to `AWS - Elastic Container Registry (ECR)`
> 6. Create an `AWS - Lambda Function` from said image and expose using a `Rest API` with `AWS - API Gateway`.

## Notebook Summary

> 1. Importing and understanding the data
> 2. Exploratory Data Analysis (EDA)
> 3. Preprocessing the language data
> 4. Training and evaluating models
> 5. Model fine-tuning

# Managing dependencies with Poetry

Generate a poetry project file (**`pyproject.toml`**) using `poetry new <name>`, or `poetry init` inside a folder that already exists. 

Dependencies can be specified by manually updating the `[tool.poetry.dependencies]` in the project file or by running `poetry add <dependency names here>`.

Example:

```
> poetry new spam-detection
> poetry add numpy pandas scikit-learn matplotlib
```

### Using Poetry virtualenv in VSCode

1. Localize virtual environment

```
> poetry config virtualenvs.in-project true
> poetry env list
> poetry env remove <venv name>
> poetry install 
```
A `.venv` folder should now appear in the project directory.

2. Activate virtual environment using `poetry shell` (newer versions of Poetry need the plugin `poetry-plugin-shell` for this command)
3. In the shell, initialise a Jupyter instance with `poetry run jupyter notebook` 
```
> poetry shell
> poetry run jupyter notebook
```
A localhost Jupyter server should now be running - connecting to this within VSCode can be done via `Select Interpreter > Existing Jupyter Server > ...`.

# NLTK Dependencies


> **Note:** Due to technical difficulties with using `nltk.download`, I have manually sourced the NLTK `WordNet`, `punkt` and `stopwords` dependencies. If you want to use these files, instead of `nltk.download`, be sure to first run `nltk.data.path.append('nltk_data')`, as `model.py` does. The stopwords also sit one folder too deep for `nltk` to find, so move the files in `nltk_data/corpora/stopwords/stopwords` up into `nltk_data/corpora/stopwords`.

# Training the Model

`model.py` cleans the messages, trains the final model and saves it as `model.bin`, which the Docker image needs. This repository already holds a trained `model.bin`, so this step is only needed to train the model again:

```
> poetry run python model.py
```

# Docker

To build and run the Dockerfile, type the following into a terminal:

```
> docker build -t spam-detection .
> docker run -it --rm -p 8080:8080 spam-detection:latest
```

While the container is running, open a second terminal and run `poetry run python test.py` to send it a test message.

The Dockerfile does two key things:

> 1. Installs Poetry and fetches dependencies from lock file
> 2. Copies the `model.bin` and `lambda_function.py` which are the machine learning model and lambda_function with lambda_handler, respectively.

The lambda_function is integral to deploying the model to AWS Lambda.


# Deployment on AWS

> **Note:** The service is no longer online. This section records how it was deployed in December 2023 and is not a set of instructions.

## ECR

We first pushed the Docker image to a new private repository in `AWS - Elastic Container Registry (ECR)`.

![ECR Dashboard](images/ECR-dash.png "ECR Dashboard")

Figure 1. ECR dashboard with newly-created repository.

## Lambda Function

With the image in ECR, we created our Lambda function using the `Container image` option.

![Creating Lambda Function](images/Create-Lambda.png "Creating a Lambda Function")

Figure 2. Initialising the Lambda function, calling the container image we previously pushed.

We then tested the function with a custom test case, "Hello, my name is Connor!". The message goes in a field named `url`, and the reply is 0 for not spam or 1 for spam.

![Lambda Function Dashboard](images/Lambda-function.png "Created Lambda Function")

Figure 3. The Lambda function.

![Lambda Test Success](images/Lambda-test-success.png "Successfully using Lambda Function")

Figure 4. Successfully testing the Lambda function using "Hello, my name is Connor!"

## REST API

To call the function from our local machine, we exposed it through a REST API in `AWS - API Gateway`, with a `/predict` resource, a POST method, and our Lambda function as its integration.

![REST API LAMBDA](images/API-dash.png "New REST API for Lambda function")

Figure 5. REST API using the POST method and communicating with our Lambda function.

Running `aws-api-test.py` then called the Lambda function through the API (NOTE: The address in that file no longer works)...

![API Success](images/API-success.png "Successfully calling the Lambda function using the REST API")

Figure 6. Successfully calling the Lambda function using the REST API.

...and success!