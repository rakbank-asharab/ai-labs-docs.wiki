# AI Knowledge Base

## Table of Contents

1. Introduction
2. Solution Design
3. Design Considerations
4. Technology Stack
5. Low-Level Design
6. Sample Snippets
7. Conclusion

## 1. Introduction

The AI Knowledge Base project is a solution aimed at harnessing the power of artificial intelligence to create a robust knowledge base system for internal users. This system is designed to provide a platform for train various internal documentation which is used to serve the staff of various departments to enquire in a conversation manner.

## 2. Features

The AI Knowledge Base project is architected as a multi-tiered solution comprising following key features:

- **Training**: This module is responsible for collecting documentation, converting to text content using OCR technology and the resultant data is used for indexing and training. The document formats currently supported are text and PDF formats.

- **Conversation**: End users can query in a conversation manner about various aspect related to their work, various domains, details about regulations, legal clauses, productivity tips, general information, etc. With the power and creativity of Generative AI, the information can be summarised, elaborated or formulated to any forms the user wants. Also, the relevent citation links are provided to the end users who wish to have a formal reference the information they sought.

- **User Management & Access Control**: End users can query in a conversation manner about various aspect related to their work, various domains, details about regulations, legal clauses, productivity tips, general information, etc. With the power and creativity of Generative AI, the information can be summarised, elaborated or formulated to any forms the user wants.  

- **Single Sign On**: This module is responsible for collecting documentation, converting to text content using OCR technology and the resultant data is used for indexing and training. The document formats currently supported are text and PDF formats.


## 2. Solution Design

The AI Knowledge Base project is a completely hosted on Azure Cloud, which comprises of the the following components:

<img width="1183" alt="Screenshot 2023-08-09 at 10 22 36 PM" src="https://github.com/rakbank-asharab/ai-labs-docs/assets/141010798/ee4dad4b-85b2-4389-9b52-08516cf70019">

The below are the internally developed modules that are hosted on Azure App Services.

- **React App**: Provides rich responsive web user interface to end users of various roles including training, conversation, user management and cost control

- **User Central Microservice**: Manages user authentication, access control, and cost control

- **AI Orchestrator Microservice**: Responsible for handling training and conversation features.

This project also leverages the below solutions for various purposes:

- **Azure Active Directory**: Azure Active Directory (Azure AD) is Microsoft's cloud-based identity and access management service that provides secure and centralized authentication and authorization for users. It serves as a foundation for managing user identities, enforcing security policies, and facilitating single sign-on experiences. The end users can seamlessly sign in to the application using SSO or using their network credentials.

- **Azure Cosmos DB**: Azure Cosmos DB's MongoDB provides flexbile schema-less database model while leveraging the global distribution, scalability, and low-latency capabilities of Cosmos DB. This Cosmos DB's MongoDB provides features like automatic indexing, built-in multi-region replication, and comprehensive monitoring and management tools.

- **Microsoft Form Recognizer**: It is a cognitive service that uses machine learning to extract key information from forms and documents, such as compliance documents, legal agreements & contracts, OPs, etc. The outcome of the form recognizer is stored in Azure Congnitive Search Storage for indexing and searching.

- **Microsoft Blob Storage**: is a scalable cloud storage service designed to store and manage unstructured data. The training documents are converted to chunks (pages) and stored on Blog storage, which is then used for citation to end users.

- **Azure Cognitive Search**: uses AI-powered algorithms to index and search through large amounts of unstructured and structured data. The role of this module is provide query knowledge based on the training done. The end user prompts are queried across the large set of training data using Cognitive Search SDK. It returns top N search results which is further fed into OpenAI for response generation.

- **OpenAI**: This is an Azure hosted service that provides Generate AI capabilities to the project. There are 2 purposes: First the user search query is fine tuned before sending to Cognitive Search services. This yields better search accuracy and relevant content retrieval. Second, the raw content from the Cognitive Search results are converted to creative and diverse responses before presenting to the end users.

## 3. Design Considerations

When designing the AI Knowledge Base project, several critical considerations were taken into account:


- **Scalability**: The solution is designed to handle increasing data volumes and user requests without compromising performance. Horizontal scaling strategies are employed to ensure responsiveness.

- **Modularity**: The various components in the design are broken down into maintainable and extendable modules. The backend modules follow Microservices Architecture which handles specific set of features, such as training, conversation, or user management

- **Data Residency and Compliance**: The solution ensure that data at all levels remains within the UAE region and complies with local regulations.

- **Security**: Robust security mechanisms are implemented to protect API endpoints, enforce RBAC, cost control and data encryption.

- **Performance**: The solution supports integration with existing systems and tools, allowing seamless data exchange and collaboration across different platforms.

- **User Experience**: The front end module is designed to have an intuitive UI with seamless SSO login and easy to use chat and administrative interfaces.

## 4. Technology Stack

The AI Knowledge Base project utilizes a diverse technology stack to achieve its objectives:

- **Programming Languages**: Python, JavaScript
- **Frameworks**: FastAPI, React
- **Database**: MongoDB
- **Azure Libraries**: azure-identity, azure-search-documents, azure-ai-formrecognizer, azure-storage-blob
- **Other Python Libraries**: pypdf, python-dotenv
- **Web Technologies**: REST APIs
- **CI/CD**: Github Actions
- **Monitoring & Observability**: TODO

## 5. Low-Level Design


The section covers the low-level design of the AI Knowledge Base project involves the following components:

- **Data Flow Diagram**: Illustrates the flow of data from training to conversation, security and token management.

<img width="944" alt="Screenshot 2023-08-10 at 6 25 03 AM" src="https://github.com/rakbank-asharab/ai-labs-docs/assets/141010798/7ce7a107-7e89-4c05-8daa-913bb97c2020">
<img width="1013" alt="Screenshot 2023-08-10 at 6 22 50 AM" src="https://github.com/rakbank-asharab/ai-labs-docs/assets/141010798/ab90bb04-1705-4116-beab-f926cbecb055">

- **Database Schema**: The collections are spanned across 2 databases - _usercentraldb_ and _aiorchestratordb_. _botconfig_ holds the configurations for various bots where the _userprofile_ holds the information related the end user 

<img width="1036" alt="Screenshot 2023-08-10 at 7 25 02 AM" src="https://github.com/rakbank-asharab/ai-labs-docs/assets/141010798/f20ec64b-36dd-4531-88ad-4b3fdab5731d">

- **API Definitions**: We are following Code First approach where API contracts are generated initially. FastAPI provides out-of-the-box support for document generation. Following are the Swagger endpoints: 

[AI Orchestrator API Specifications](http://localhost:8001/docs)

[User-Central API Specifications](http://localhost:8000/docs)


- **Component Interaction**: Details how different components interact and communicate within the system architecture.

## 6. Sample Snippets

### Data Ingestion API

```python

POST /api/ingest
{
    "document_type": "article",
    "title": "Introduction to AI Knowledge Base",
    "content": "This article provides an overview of the AI Knowledge Base project..."
    // Other metadata
}
```

### Text Classification Model

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.naive_bayes import MultinomialNB

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(training_data)
classifier = MultinomialNB()
classifier.fit(X, labels)
```

## 7. Conclusion

The AI Knowledge Base project is a sophisticated solution designed to empower developers, solution architects, and support teams with advanced AI-driven capabilities for knowledge management. By harnessing the power of natural language processing and machine learning, the project offers a scalable, secure, and customizable platform for efficient information retrieval and analysis. Its thoughtful design considerations and technology stack ensure a robust foundation for organizations seeking to build an intelligent knowledge base system.