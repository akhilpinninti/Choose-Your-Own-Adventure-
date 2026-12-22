
# Choose Your Own Adventure AI

## 1. Project Overview

Choose Your Own Adventure AI is an interactive story-generation application powered by Generative AI.

Instead of reading a fixed story, the user becomes part of the story and decides how the adventure progresses by selecting different options.

An AI language model generates the story, characters, situations, choices and possible endings.

The project combines three major areas:

- Generative AI and Large Language Models.
- Backend development and database management.
- Frontend development and user interaction.

---

## 2. Problem Statement

Traditional stories follow a fixed sequence of events. Every reader experiences the same storyline and ending.

This project provides a personalized storytelling experience where users can make decisions and explore different story paths.

For example, a user enters the theme:

**A mysterious adventure inside an abandoned castle.**

The AI generates a story and presents choices such as:

- Enter the underground tunnel.
- Explore the castle library.
- Follow the mysterious stranger.

Each choice leads to a different part of the story.

The objective is to create an interactive storytelling system using AI-generated content.

---

## 3. Complete Project Flowchart

```mermaid
flowchart TD
    A[User Opens Application] --> B[Enter Story Theme]
    B --> C[Frontend Sends API Request]
    C --> D[Backend Receives Request]
    D --> E[Prepare Prompt]
    E --> F[Large Language Model]
    F --> G[Generate Story and Choices]
    G --> H[Process Generated Response]
    H --> I[Store Story Information]
    I --> J[Return API Response]
    J --> K[Frontend Displays Story]
    K --> L[User Selects a Choice]
    L --> M{Story Completed?}
    M -->|No| K
    M -->|Yes| N[Display Ending]
    N --> O[Start Another Adventure]
```

This is the conceptual application flow. The exact story-generation strategy and storage mechanism should be confirmed from the backend source code.

---

## 4. Project Structure

```text
project_p3/
|
|-- README.md
|
|-- backend/
|   |-- Backend application
|   |-- API logic
|   |-- Story generation logic
|   |-- Database-related code
|   |-- Python dependencies
|
|-- frontend/
    |-- User interface
    |-- Components
    |-- API communication
    |-- Styling
    |-- JavaScript dependencies
```

The backend and frontend directories are confirmed from the original repository. The descriptions above represent their functional responsibilities rather than verified individual filenames.

---

## 5. Understanding the Architecture

The application follows a client-server architecture.

```text
+------------------------+
|        USER            |
+------------------------+
            |
            v
+------------------------+
|       FRONTEND         |
| Story Input and Choices|
+------------------------+
            |
        HTTP / JSON
            |
            v
+------------------------+
|        BACKEND         |
| API and Story Logic    |
+------------------------+
       |           |
       v           v
+-----------+  +-----------+
|    LLM    |  | Database  |
| Generate  |  | Store     |
| Story     |  | Story     |
+-----------+  +-----------+
```

### Frontend

The frontend is the part of the application that users see and interact with.

It is responsible for collecting the story theme, displaying generated content, presenting available choices and showing the story ending.

### Backend

The backend handles the main application logic.

It receives requests, communicates with the AI model, processes generated content and returns information to the frontend.

### Large Language Model

The LLM generates the creative story content based on instructions provided by the backend.

### Database

The database layer is responsible for storing application information, such as generated stories and their relationships, where implemented.

---

## 6. Step 1 – User Provides a Story Theme

The process begins when the user enters a theme or idea.

Examples:

- A detective investigating a mysterious murder.
- A journey through an enchanted forest.
- A scientist travelling to another planet.
- A superhero trying to save a city.

The theme acts as the starting instruction for the AI.

The frontend collects the input and sends it to the backend through an API request.

An illustrative request could look like:

```json
{
  "theme": "An adventure inside an enchanted forest"
}
```

The actual request fields are defined in the backend API.

---

## 7. Step 2 – Frontend and Backend Communication

The frontend and backend communicate using HTTP requests.

An API acts as a bridge between them.

```text
User enters theme
        |
Frontend collects input
        |
HTTP request
        |
Backend processes request
        |
JSON response
        |
Frontend displays result
```

### GET Request

Generally used to retrieve existing information, such as a generated story.

### POST Request

Generally used to submit new information, such as a story-generation request.

### JSON

JSON stands for JavaScript Object Notation.

It is a common format for exchanging structured information between the frontend and backend.

The actual endpoint names and request methods should be checked in the backend routes.

---

## 8. Step 3 – Prompt Engineering

A Large Language Model needs instructions to understand what it should generate.

These instructions are called prompts.

Prompt engineering means designing instructions that guide the model toward a useful and consistent output.

For example, a conceptual prompt could be:

```text
Generate an interactive adventure story.

Theme: An enchanted forest.

Requirements:
- Create an interesting opening scene.
- Provide meaningful choices.
- Create different consequences for each choice.
- Include possible story endings.
- Return the story in a structured format.
```

This is an illustrative prompt, not the exact prompt copied from the source code.

Without proper instructions, the model might generate ordinary paragraphs instead of an interactive story that the application can process.

---

## 9. Step 4 – Large Language Model

LLM stands for Large Language Model.

An LLM is a neural network trained on large amounts of text to understand and generate language.

It can perform tasks such as:

- Text generation.
- Question answering.
- Summarization.
- Creative writing.
- Structured content generation.

In this project, the LLM is used for generating interactive stories.

### How an LLM Generates Text

```text
Input Prompt
      |
Tokenization
      |
Token Embeddings
      |
Transformer Layers
      |
Predict Next Token
      |
Repeat Token Generation
      |
Generated Story
```

### Tokenization

The input text is divided into smaller units called tokens.

### Embeddings

Tokens are converted into numerical representations that the model can process.

### Transformer

The transformer architecture processes relationships between tokens using attention mechanisms.

### Text Generation

The model repeatedly predicts the next token until the response is completed.

The exact LLM provider and model version used by this application must be checked in the backend configuration.

---

## 10. Step 5 – Structured Story Generation

A normal story is a sequence of paragraphs.

An interactive story needs multiple choices and different paths.

Therefore, the generated content must be represented in a way that the application can understand.

A simplified example is:

```json
{
  "title": "The Enchanted Forest",
  "content": "You discover a mysterious glowing tree.",
  "choices": [
    {
      "text": "Touch the tree",
      "next_node": 2
    },
    {
      "text": "Walk away",
      "next_node": 3
    }
  ]
}
```

This JSON structure is an example for understanding the concept. It is not the verified application schema.

Structured generation allows the application to separate story content, choices and possible next steps.

---

## 11. Step 6 – Story Tree Structure

The most important concept behind a choose-your-own-adventure application is a branching story.

Unlike a traditional linear story, an interactive story contains multiple possible paths.

```mermaid
flowchart TD
    A[Enter the Forest] --> B[Explore a Cave]
    A --> C[Follow the River]
    B --> D[Discover Treasure]
    B --> E[Encounter a Monster]
    C --> F[Find a Village]
    C --> G[Discover a Waterfall]
    D --> H[Happy Ending]
    E --> I[Dangerous Ending]
    F --> J[Peaceful Ending]
    G --> K[Mysterious Ending]
```

### Story Node

A story node represents one particular scene or situation.

A node can contain:

- Story content.
- Available choices.
- References to subsequent nodes.
- Information about whether the story has ended.

### Choice

A choice represents an action available to the user.

Selecting a choice moves the user to another story node.

### Ending Node

An ending node represents the completion of a story path.

### Important Concept

The application may generate the branching story in advance and allow the user to navigate through it.

Alternatively, an interactive AI system can generate new content after each choice.

These are different implementation strategies. The exact strategy used by this repository must be confirmed from its story-generation code.

---

## 12. Step 7 – Response Processing and Validation

The AI model generates a response based on the prompt.

However, the response must be processed before the frontend can use it.

For example, the application needs to identify:

- Story title.
- Story content.
- Available choices.
- Relationships between scenes.
- Ending conditions.

Validation helps ensure that the generated response contains the expected information.

If the model returns invalid or incomplete information, the backend should handle the error instead of allowing the application to crash.

---

## 13. Step 8 – Database and Story Storage

A database stores information so that it can be retrieved later.

In an interactive story application, a possible database design contains two main entities.

### Story

Stores general information about a generated adventure.

| Field | Purpose |
|---|---|
| Story ID | Uniquely identifies the story. |
| Title | Name of the adventure. |
| Theme | Original user-provided idea. |

### Story Node

Stores individual scenes belonging to a story.

| Field | Purpose |
|---|---|
| Node ID | Uniquely identifies a scene. |
| Story ID | Identifies the associated story. |
| Content | Text displayed to the user. |
| Choices | Available actions. |
| Ending status | Indicates whether the story has ended. |

These tables illustrate a possible relational design. The actual database engine, table names and fields must be confirmed from the backend models.

### Relationship

```text
One Story
    |
    +-- Story Node 1
    +-- Story Node 2
    +-- Story Node 3
    +-- Story Node 4
```

A single story can contain multiple story nodes.

This is known as a one-to-many relationship.

---

## 14. Step 9 – Frontend Displays the Story

After receiving the generated story information, the frontend displays it to the user.

For example:

```text
THE ENCHANTED FOREST

You are standing near a mysterious glowing tree.

You hear a strange sound coming from a nearby cave.

What would you like to do?

[ Explore the cave ]

[ Touch the glowing tree ]
```

The frontend converts the information received from the backend into visible interface elements.

It also handles loading states and user interactions.

---

## 15. Step 10 – User Selects a Choice

When the user clicks a choice, the application identifies the corresponding next story node.

The current story content is replaced with the next scene.

```text
Current Story Node
        |
User Selects Choice
        |
Identify Next Node
        |
Display Next Scene
        |
Present New Choices
```

The process continues until the user reaches an ending.

The user can then start another adventure or explore a different path, depending on the application functionality.

---

## 16. Backend Concepts

The following concepts are important for understanding the backend implementation.

### Routing

Routing connects incoming HTTP requests to the appropriate backend functions.

### Request Validation

Checks whether the information provided by the frontend is valid.

### Business Logic

Contains the main application functionality, such as preparing prompts and processing generated stories.

### Database Models

Define how information is represented and stored.

### Database Session

Manages communication between the application and the database.

### ORM

ORM stands for Object-Relational Mapping.

It allows developers to interact with relational databases using programming-language objects instead of writing raw SQL for every operation.

### Error Handling

Handles situations such as invalid inputs, database failures or unavailable AI services.

### Environment Variables

Store configuration values and sensitive information such as API keys.

API keys should never be committed to GitHub.

---

## 17. Frontend Concepts

### Components

Components are reusable parts of the user interface.

For example, a story display, choice button or loading indicator can be implemented as a separate component.

### State

State represents information that changes while the application is running.

Examples include:

- Current story.
- Selected choice.
- Current story node.
- Loading status.
- Error message.

### Event Handling

Handles user actions such as clicking a button or submitting a form.

### API Integration

Allows the frontend to communicate with the backend and receive generated information.

### Asynchronous Operations

Story generation may take several seconds.

Asynchronous operations allow the application to wait for a response without unnecessarily blocking other operations.

---

## 18. Is This Project RAG?

RAG stands for Retrieval-Augmented Generation.

A typical RAG system works as follows:

```text
User Query
     |
Search External Knowledge
     |
Retrieve Relevant Documents
     |
Add Documents to Prompt
     |
LLM Generates Response
```

RAG normally requires a retrieval mechanism that supplies relevant external information to the language model.

Storing generated stories in a database does not automatically make an application a RAG system.

Similarly, using an LLM, LangChain or a structured prompt does not automatically mean RAG is implemented.

RAG functionality has not been verified in this repository.

Until a document-retrieval pipeline is confirmed in the source code, this project should be described as an **LLM-powered interactive story-generation application**, rather than a RAG application.

---

## 19. Does This Project Train an LLM?

The purpose of this application is to use a language model to generate stories.

This is different from training a language model from scratch.

### Model Training

```text
Large Text Dataset
       |
Neural Network Training
       |
Update Model Parameters
       |
Save Trained Model
```

### LLM Application

```text
User Input
     |
Prepare Prompt
     |
Use Existing LLM
     |
Receive Generated Output
```

An application that uses an existing hosted language model does not need to download the model's complete weights or train it locally.

Instead, it communicates with the model through an API.

The exact model access method must be verified from the backend dependencies and configuration.

---

## 20. Technologies and Their Responsibilities

| Technology or concept | Purpose |
|---|---|
| Python | Backend application development. |
| JavaScript | Frontend application development. |
| Large Language Model | Generates creative story content. |
| Prompt engineering | Guides AI-generated responses. |
| REST API | Frontend and backend communication. |
| JSON | Structured information exchange. |
| Database | Stores application information. |
| HTML and CSS | User interface structure and appearance. |
| Git | Version control. |

The exact frameworks, database engine, AI libraries and model provider should be identified from the repository's dependency files.

---

## 21. Local Environment Setup

The application contains separate frontend and backend directories.

They may require separate development servers.

### Backend Setup

Navigate to the backend folder:

```powershell
cd backend
```

Inspect the available files:

```powershell
tree /F /A
```

Create a Python virtual environment:

```powershell
python -m venv .venv
```

Activate the environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

If a requirements.txt file is available, install the dependencies:

```powershell
python -m pip install -r requirements.txt
```

The backend startup command depends on its actual application entry point.

For example, a FastAPI application with an app object inside main.py can be started using:

```powershell
python -m uvicorn main:app --reload
```

Confirm the entry point before running this command.

### Frontend Setup

Open another terminal and navigate to the frontend folder.

```powershell
cd frontend
```

Inspect the package configuration:

```powershell
Get-Content package.json
```

Install the JavaScript dependencies:

```powershell
npm install
```

If the package defines a dev script, start the development server:

```powershell
npm run dev
```

Open the local URL displayed in the terminal.

### API Key Configuration

If the backend uses an external LLM provider, a valid API key may be required.

The correct environment variable name should be identified from the source code.

Store credentials locally and exclude them from Git tracking.

---

## 22. Checking the Project Without Running It

Check Python:

```powershell
python --version
```

Check Node.js:

```powershell
node --version
```

Check npm:

```powershell
npm --version
```

Display the project structure:

```powershell
tree /F /A
```

Check backend Python syntax:

```powershell
python -m compileall -q backend
```

Check backend imports:

```powershell
Get-ChildItem backend -Recurse -Filter *.py |
Select-String -Pattern "^import ","^from "
```

Check frontend dependencies:

```powershell
Get-Content frontend\package.json
```

These checks help identify the technologies and dependencies without generating stories or making paid AI API requests.

---

## 23. Project Evaluation

Unlike traditional classification projects, an interactive story-generation application is not primarily evaluated using accuracy or ROC-AUC.

Useful evaluation criteria include:

| Metric | Purpose |
|---|---|
| Story coherence | Whether the story remains logically consistent. |
| Theme relevance | Whether the generated story matches the user's input. |
| Choice quality | Whether the choices are meaningful. |
| Branch consistency | Whether choices lead to valid story scenes. |
| Response latency | Time required to generate a story. |
| Generation success rate | Percentage of requests completed successfully. |
| User experience | How easily users can interact with the application. |

No numerical evaluation results have been independently verified for this project.

---

## 24. Limitations

- AI-generated stories may contain inconsistencies.
- Story generation may depend on internet connectivity.
- External AI services may require API credits.
- Generated content may not always follow the expected format.
- Long stories may increase generation time and token usage.
- The quality of generated content depends on the model and prompt.
- The application needs appropriate validation and error handling.

---

## 25. Order to Study the Project

```text
Phase 1: Understand the Problem
             |
Phase 2: Understand Frontend and Backend
             |
Phase 3: Understand API Communication
             |
Phase 4: Understand LLM Integration
             |
Phase 5: Understand Prompt Engineering
             |
Phase 6: Understand Story Tree Generation
             |
Phase 7: Understand Database Storage
             |
Phase 8: Understand Frontend Story Navigation
             |
Phase 9: Understand Local Execution
```

The most important part is understanding how information moves through the entire application rather than memorizing individual definitions.

---

## 26. Interview Explanation

Choose Your Own Adventure AI is a full-stack Generative AI application that creates interactive adventure stories based on a user-provided theme.

The frontend collects the user's input and communicates with the backend through APIs. The backend prepares instructions for a Large Language Model and processes the generated story content.

The story is represented using branching scenes and choices, allowing users to explore different paths and reach different endings.

The project demonstrates how an existing language model can be integrated into an interactive software application using frontend development, backend APIs, structured data processing and story-generation logic.

---

## 27. Quick Revision Summary

| Concept | Remember it as |
|---|---|
| Frontend | What the user sees. |
| Backend | Where the application logic happens. |
| API | Bridge between frontend and backend. |
| LLM | Generates the story. |
| Prompt | Instructions given to the LLM. |
| JSON | Format used to exchange information. |
| Story node | One scene in the adventure. |
| Choice | A path to another scene. |
| Database | Stores information. |
| State | Current condition of the application. |
| Inference | Using an existing trained model. |
| RAG | Retrieving external knowledge before generation. |

### Entire Project in One Flow

```text
User Theme
    |
Frontend
    |
API Request
    |
Backend
    |
Prompt Engineering
    |
Large Language Model
    |
Structured Story
    |
Story Storage and Processing
    |
API Response
    |
Frontend Displays Story
    |
User Makes Choices
    |
Different Story Paths
    |
Story Ending
```

---


