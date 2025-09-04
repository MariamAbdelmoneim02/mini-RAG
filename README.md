# Mini - RAG Project

Minimal Implementation of RAG model for Q/A

## Requirements

- Python 3.8 or later

#### Install Python using Miniconda

1) Install Miniconda from [here](https://www.anaconda.com/docs/getting-started/miniconda/main)
2) Create and Activate new environment for the project:
```bash
$ conda create -n mini-rag-app python=3.8
```
```bash
$ conda activate mini-rag-app
```
### [Optional] Setup your command line to make it more readable
```bash
export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
```

## Installation

### Install the required packages

```bash
$ pip install -r requirements.txt
```

### Setup the environment variables

```bash
$ cp .env.example .env
```
Then, set you environment variables in the ```.env``` file, like ```OPENAI_API_KEY``` 