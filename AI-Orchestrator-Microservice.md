# AI Orchestrator Microservice

## Table of Contents

1. Introduction
2. Technology Stack
3. API Swagger Specifications
5. Workspace Setup
6. Troubleshooting Steps

## 1. Introduction

The AI Orchestrator Microservice is esponsible for handling training and conversation features. It interfaces with the following services to full fill the training and conversation features

* Azure Cognitive Search
* Azure Cosmos MongoDB
* Form Recognizer
* OpenAI
* Microsoft Blob Storage


## 2. Technology Stack

The AI Orchestrator Microservice leverages cutting-edge technologies to deliver seamless chat and training features to end users:

- **Programming Language**: Python
- **Framework**: FastAPI
- **API Interface**: REST
- **API Security**: oAuth
- **Database**: MongoDB

## 3. Database Design

The microservice employs a NoSQL database to manage bot configuration, conversation history, and training data. MongoDB is the chosen database, providing flexibility and scalability for our requirements.

**Collections**:

1. `botconfig`: Stores user profiles with attributes like user ID, name, email, and preferences.
2. `userchathistories`: Manages conversation history with fields such as user ID, messages, timestamps, and contextual data.
3. `trainingdata`: Contains training datasets, associated metadata, and model versions.

<img width="1036" alt="Screenshot 2023-08-10 at 7 25 02 AM" src="https://github.com/rakbank-asharab/ai-labs-docs/assets/141010798/725fbe15-9e11-4dfa-9151-4a8f7d91c77b">


## 4. API Swagger Specifications

We are following Code First approach where API contracts are generated initially. FastAPI provides out-of-the-box support for document generation. Following are the Swagger endpoints

<img width="1434" alt="Screenshot 2023-08-10 at 7 34 18 AM" src="https://github.com/rakbank-asharab/ai-labs-docs/assets/141010798/2df975f7-3d0d-45fb-9ca7-8972695fdb9a">


## 5. Workspace Setup

To set up a development environment for the AI Orchestrator Microservice, follow these steps:

1. **Clone Repository**: Clone the AI Orchestrator Microservice repository from [GitHub](https://github.com/rakbank-asharab/ai-orchestrator).

2. **Install Dependencies**: Navigate to the project directory and install the required dependencies using `pip`:

   ```bash
   pip install -r requirements.txt
   ```

3. **Database Configuration**: Configure the MongoDB connection settings in the `config.yaml` file.

4. **Environment Variables**: Set the necessary environment variables for the microservice, such as API keys and database credentials by adding `.env` file. The sample values for dev available in network shared folder 2023/AI-labs.

5. **Start the Microservice**: Launch the microservice using FastAPI's development server:

   ```bash
   uvicorn main:app --reload
   ```
## 7. Language Models Used

* text-davinci-003 - Query fine tunining
* GPT 3.5 Turbo - Chat completion and response generation

`TODO > Add more details about the ChatGPT parameters`


## 7. Contributors

* Thasnee Iqbal
* Sharabdheen Aboobacker
* Raja Osama
