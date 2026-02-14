# Design Document: Bharat DevMentor AI

## Document Information
- **Project**: Bharat DevMentor AI
- **Version**: 1.0
- **Last Updated**: February 8, 2026
- **Status**: Design Phase

---

## 1. Executive Summary

Bharat DevMentor AI is a cloud-native, serverless AI platform built on AWS that provides intelligent mentorship for developers, students, and technology learners across India. The platform leverages Amazon Bedrock for AI capabilities, implements a modular MCP (Model Context Protocol) agent architecture, and provides multi-modal learning assistance in regional languages.

The system orchestrates specialized AI agents through AWS Step Functions, maintains user context through vector embeddings in OpenSearch, and delivers personalized learning experiences through adaptive content generation.

---

## 2. High-Level Architecture

### 2.1 Architecture Overview

The platform follows a serverless, event-driven architecture with the following layers:

**Presentation Layer**
- Web Application (React/Next.js hosted on S3 + CloudFront)
- Mobile-responsive UI
- Real-time chat interface

**API Layer**
- Amazon API Gateway (REST + WebSocket APIs)
- Request validation and throttling
- JWT token validation

**Orchestration Layer**
- AWS Step Functions (Agent orchestration)
- Lambda functions (Business logic)
- EventBridge (Event routing)

**AI/ML Layer**
- Amazon Bedrock (Claude 3.5 Sonnet for generation)
- Amazon Bedrock (Titan Embeddings for vectors)
- MCP Agent Framework (Modular AI agents)

**Data Layer**
- Amazon DynamoDB (User data, sessions, progress)
- Amazon OpenSearch (Vector embeddings, semantic search)
- Amazon S3 (Document storage, code repositories)

**Security Layer**
- Amazon Cognito (Authentication/Authorization)
- AWS IAM (Role-based access control)
- AWS Secrets Manager (API keys, credentials)

**Monitoring Layer**
- Amazon CloudWatch (Logs, metrics, alarms)
- AWS X-Ray (Distributed tracing)
- CloudWatch Dashboards (Real-time monitoring)

### 2.2 AWS Component Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                          │
│              (React App on S3 + CloudFront)                     │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AMAZON API GATEWAY                           │
│              (REST API + WebSocket API)                         │
│         - Authentication (Cognito Authorizer)                   │
│         - Rate Limiting & Throttling                            │
└────────────┬───────────────────────────┬────────────────────────┘
             │                           │
             ▼                           ▼
┌────────────────────────┐    ┌─────────────────────────────────┐
│   AMAZON COGNITO       │    │      AWS LAMBDA                 │
│   - User Pools         │    │   (API Handler Functions)       │
│   - Identity Pools     │    │   - Request Router              │
│   - MFA Support        │    │   - Input Validator             │
└────────────────────────┘    │   - Response Formatter          │
                              └──────────┬──────────────────────┘
                                         │
                                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   AWS STEP FUNCTIONS                            │
│              (MCP Agent Orchestration)                          │
│                                                                 │
│   ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐    │
│   │  Learning   │  │   Debug      │  │   Hackathon      │    │
│   │   Agent     │  │   Agent      │  │   Mentor Agent   │    │
│   └─────────────┘  └──────────────┘  └──────────────────┘    │
│                                                                 │
│   ┌─────────────┐  ┌──────────────┐  ┌──────────────────┐    │
│   │    Repo     │  │  Roadmap     │  │   Translation    │    │
│   │  Analyzer   │  │  Generator   │  │     Agent        │    │
│   └─────────────┘  └──────────────┘  └──────────────────┘    │
│                                                                 │
│   ┌─────────────────────────────────────────────────────┐     │
│   │         Knowledge Memory Agent                      │     │
│   └─────────────────────────────────────────────────────┘     │
└────────────┬────────────────────────────┬────────────────────┘
             │                            │
             ▼                            ▼
┌────────────────────────┐    ┌─────────────────────────────────┐
│   AMAZON BEDROCK       │    │      AWS LAMBDA                 │
│   - Claude 3.5 Sonnet  │    │   (MCP Agent Functions)         │
│   - Titan Embeddings   │    │   - Agent Logic                 │
│   - Model Invocation   │    │   - Context Management          │
└────────────────────────┘    │   - Response Processing         │
                              └──────────┬──────────────────────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
                    ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  AMAZON DYNAMODB │  │ AMAZON OPENSEARCH│  │    AMAZON S3     │
│  - User Profiles │  │ - Vector Store   │  │ - PDFs           │
│  - Sessions      │  │ - Embeddings     │  │ - Code Repos     │
│  - Progress      │  │ - Semantic Search│  │ - Documents      │
│  - Roadmaps      │  │ - RAG Context    │  │ - User Uploads   │
└──────────────────┘  └──────────────────┘  └──────────────────┘
                                │
                                ▼
                    ┌────────────────────────┐
                    │   AMAZON TEXTRACT      │
                    │   - PDF Parsing        │
                    │   - Text Extraction    │
                    └────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    MONITORING & SECURITY                        │
│                                                                 │
│  ┌──────────────────┐  ┌──────────────┐  ┌─────────────────┐ │
│  │ CLOUDWATCH       │  │  AWS X-RAY   │  │  AWS IAM        │ │
│  │ - Logs           │  │  - Tracing   │  │  - Roles        │ │
│  │ - Metrics        │  │  - Analytics │  │  - Policies     │ │
│  │ - Alarms         │  │              │  │                 │ │
│  └──────────────────┘  └──────────────┘  └─────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. MCP Agent Architecture

### 3.1 MCP Framework Overview

The Model Context Protocol (MCP) agent architecture enables modular, specialized AI agents that can be orchestrated independently. Each agent is a self-contained Lambda function with specific capabilities.

### 3.2 Agent Definitions

#### 3.2.1 Learning Agent

**Purpose**: Adaptive learning assistance with multi-level explanations

**Capabilities**:
- Explain technical concepts at Beginner/Intermediate/Advanced levels
- Generate summaries of documentation
- Create quizzes and flashcards
- Provide analogies and examples
- Detect knowledge gaps

**Inputs**:
- User query
- User proficiency level
- Learning history context
- Topic domain

**Outputs**:
- Structured explanation
- Related concepts
- Practice questions
- Confidence score

**AWS Integration**:
- Lambda function: `learning-agent-handler`
- Bedrock model: Claude 3.5 Sonnet
- Context retrieval: OpenSearch vector search
- User context: DynamoDB query

**MCP Tools**:
- `explain_concept`: Generate adaptive explanations
- `generate_quiz`: Create assessment questions
- `create_flashcards`: Generate spaced repetition cards
- `summarize_docs`: Condense technical documentation

#### 3.2.2 Debug Agent

**Purpose**: Intelligent debugging and error resolution assistance

**Capabilities**:
- Analyze error messages and stack traces
- Suggest fixes with explanations
- Identify root causes
- Provide debugging strategies
- Generate test cases

**Inputs**:
- Error message/stack trace
- Code snippet
- Programming language
- Framework/library context

**Outputs**:
- Error explanation
- Root cause analysis
- Fix suggestions (ranked by likelihood)
- Prevention strategies

**AWS Integration**:
- Lambda function: `debug-agent-handler`
- Bedrock model: Claude 3.5 Sonnet
- Code storage: S3
- Error patterns: OpenSearch similarity search

**MCP Tools**:
- `analyze_error`: Parse and explain errors
- `suggest_fix`: Generate code fixes
- `explain_root_cause`: Deep analysis
- `generate_tests`: Create test cases

#### 3.2.3 Hackathon Mentor Agent

**Purpose**: End-to-end hackathon project guidance

**Capabilities**:
- Parse problem statement PDFs
- Recommend AWS architecture
- Suggest tech stack
- Generate folder structure
- Design database schema
- Create evaluation rubric
- Build implementation roadmap

**Inputs**:
- Problem statement (PDF via S3)
- Hackathon constraints (time, team size)
- Technology preferences
- Skill level

**Outputs**:
- AWS architecture diagram (textual)
- Tech stack recommendation
- Project structure
- Database schema (JSON)
- Implementation timeline
- Evaluation criteria

**AWS Integration**:
- Lambda function: `hackathon-mentor-handler`
- PDF parsing: Amazon Textract
- Document storage: S3
- Bedrock model: Claude 3.5 Sonnet
- Schema storage: DynamoDB

**MCP Tools**:
- `parse_problem_statement`: Extract requirements from PDF
- `recommend_architecture`: Generate AWS solution
- `suggest_tech_stack`: Technology recommendations
- `generate_folder_structure`: Project scaffolding
- `design_database_schema`: Data model creation
- `create_roadmap`: Implementation timeline

#### 3.2.4 Repo Analyzer Agent

**Purpose**: Codebase understanding and documentation

**Capabilities**:
- Analyze GitHub repositories
- Parse uploaded code archives
- Explain folder structure
- Identify architecture patterns
- Map data flow
- Summarize key modules

**Inputs**:
- GitHub repository URL
- Zip file upload (S3 path)
- Analysis depth preference

**Outputs**:
- Folder structure explanation
- Architecture pattern identification
- Data flow diagram (textual)
- Module summaries
- Technology stack detection
- Entry point identification

**AWS Integration**:
- Lambda function: `repo-analyzer-handler`
- Code storage: S3
- Bedrock model: Claude 3.5 Sonnet
- Analysis cache: DynamoDB
- Vector embeddings: OpenSearch

**MCP Tools**:
- `clone_repository`: Fetch GitHub repo
- `analyze_structure`: Parse folder hierarchy
- `identify_patterns`: Detect architecture
- `map_data_flow`: Trace execution paths
- `summarize_modules`: Generate module docs

#### 3.2.5 Roadmap Generator Agent

**Purpose**: Personalized learning path creation

**Capabilities**:
- Generate skill-based roadmaps
- Track learning progress
- Identify weak areas
- Suggest next steps
- Adapt to user pace

**Inputs**:
- Target skill/technology
- Current skill level
- Time availability
- Learning preferences
- Progress history

**Outputs**:
- Structured learning roadmap
- Milestone definitions
- Resource recommendations
- Time estimates
- Progress tracking metrics

**AWS Integration**:
- Lambda function: `roadmap-generator-handler`
- Bedrock model: Claude 3.5 Sonnet
- User progress: DynamoDB
- Roadmap templates: S3
- Skill graphs: OpenSearch

**MCP Tools**:
- `generate_roadmap`: Create learning path
- `track_progress`: Update completion status
- `identify_gaps`: Detect weak areas
- `recommend_resources`: Suggest materials
- `adjust_pace`: Adapt timeline

#### 3.2.6 Translation Agent

**Purpose**: Regional language support for code and concepts

**Capabilities**:
- Translate technical explanations
- Support Hindi, Telugu, Tamil, Marathi
- Maintain technical accuracy
- Preserve code syntax
- Context-aware translation

**Inputs**:
- Source text (English)
- Target language
- Technical domain
- Translation style (formal/casual)

**Outputs**:
- Translated content
- Glossary of technical terms
- Code comments in target language

**AWS Integration**:
- Lambda function: `translation-agent-handler`
- Bedrock model: Claude 3.5 Sonnet (multilingual)
- Translation cache: DynamoDB
- Terminology database: OpenSearch

**MCP Tools**:
- `translate_explanation`: Convert technical content
- `translate_code_comments`: Localize code documentation
- `build_glossary`: Create term mappings
- `validate_translation`: Quality check

#### 3.2.7 Knowledge Memory Agent

**Purpose**: User context management and personalization

**Capabilities**:
- Store user interaction history
- Maintain conversation context
- Track learning progress
- Identify patterns in queries
- Provide personalized recommendations

**Inputs**:
- User ID
- Session data
- Interaction history
- Learning metrics

**Outputs**:
- User context summary
- Personalization parameters
- Progress analytics
- Recommendation signals

**AWS Integration**:
- Lambda function: `knowledge-memory-handler`
- User data: DynamoDB
- Vector embeddings: OpenSearch (Titan Embeddings)
- Session state: ElastiCache (optional)
- Bedrock model: Claude 3.5 Sonnet

**MCP Tools**:
- `store_interaction`: Save user activity
- `retrieve_context`: Fetch relevant history
- `analyze_patterns`: Identify learning trends
- `generate_embeddings`: Create vector representations
- `search_similar`: Find related past interactions

### 3.3 Agent Orchestration with Step Functions

**Orchestration Flow**:

1. **Request Reception**: API Gateway receives user request
2. **Authentication**: Cognito validates JWT token
3. **Request Routing**: Lambda determines required agent(s)
4. **Step Function Invocation**: Orchestrator state machine starts
5. **Agent Execution**: Sequential or parallel agent invocation
6. **Context Enrichment**: Knowledge Memory Agent adds user context
7. **Response Generation**: Primary agent generates output
8. **Translation (if needed)**: Translation Agent localizes content
9. **Response Delivery**: API Gateway returns result to user
10. **Logging**: CloudWatch captures execution trace

**Step Function State Machine Example** (Learning Request):

```json
{
  "Comment": "Learning Agent Orchestration",
  "StartAt": "RetrieveUserContext",
  "States": {
    "RetrieveUserContext": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:knowledge-memory-handler",
      "Parameters": {
        "action": "retrieve_context",
        "userId.$": "$.userId"
      },
      "ResultPath": "$.userContext",
      "Next": "InvokeLearningAgent"
    },
    "InvokeLearningAgent": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:learning-agent-handler",
      "Parameters": {
        "query.$": "$.query",
        "level.$": "$.level",
        "context.$": "$.userContext"
      },
      "ResultPath": "$.response",
      "Next": "CheckTranslationNeeded"
    },
    "CheckTranslationNeeded": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.targetLanguage",
          "StringEquals": "en",
          "Next": "StoreInteraction"
        }
      ],
      "Default": "TranslateResponse"
    },
    "TranslateResponse": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:translation-agent-handler",
      "Parameters": {
        "text.$": "$.response",
        "targetLanguage.$": "$.targetLanguage"
      },
      "ResultPath": "$.translatedResponse",
      "Next": "StoreInteraction"
    },
    "StoreInteraction": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:knowledge-memory-handler",
      "Parameters": {
        "action": "store_interaction",
        "userId.$": "$.userId",
        "interaction.$": "$"
      },
      "End": true
    }
  }
}
```

---

## 4. Data Flow Diagrams

### 4.1 Learning Assistant Flow

```
User Query → API Gateway → Lambda (Router)
                              ↓
                    Step Functions (Start)
                              ↓
                    Knowledge Memory Agent
                    (Retrieve user context)
                              ↓
                    Learning Agent
                    (Generate explanation)
                              ↓
                    Bedrock (Claude 3.5)
                    (LLM generation)
                              ↓
                    OpenSearch (Optional)
                    (RAG context retrieval)
                              ↓
                    Translation Agent (If needed)
                    (Localize to regional language)
                              ↓
                    Knowledge Memory Agent
                    (Store interaction)
                              ↓
                    DynamoDB (Save progress)
                              ↓
                    API Gateway → User Response
```

### 4.2 Hackathon Mentor Flow

```
PDF Upload → S3 Bucket → EventBridge
                              ↓
                    Lambda (PDF Processor)
                              ↓
                    Textract (Extract text)
                              ↓
                    Step Functions (Start)
                              ↓
                    Hackathon Mentor Agent
                    (Parse requirements)
                              ↓
                    Bedrock (Claude 3.5)
                    (Generate architecture)
                              ↓
                    Parallel Execution:
                    ├─ Tech Stack Generator
                    ├─ Folder Structure Generator
                    ├─ Database Schema Designer
                    └─ Roadmap Creator
                              ↓
                    DynamoDB (Store project plan)
                              ↓
                    S3 (Save generated artifacts)
                              ↓
                    API Gateway → User Response
```

### 4.3 Repo Analyzer Flow

```
GitHub URL → API Gateway → Lambda (Repo Fetcher)
                              ↓
                    S3 (Clone repository)
                              ↓
                    Step Functions (Start)
                              ↓
                    Repo Analyzer Agent
                    (Parse structure)
                              ↓
                    Lambda (File Parser)
                    (Extract code metadata)
                              ↓
                    Bedrock (Titan Embeddings)
                    (Generate code embeddings)
                              ↓
                    OpenSearch (Store vectors)
                              ↓
                    Bedrock (Claude 3.5)
                    (Generate analysis)
                              ↓
                    DynamoDB (Cache results)
                              ↓
                    API Gateway → User Response
```

### 4.4 Debug Assistant Flow

```
Error Message → API Gateway → Lambda (Router)
                              ↓
                    Step Functions (Start)
                              ↓
                    Debug Agent
                    (Analyze error)
                              ↓
                    OpenSearch (Search similar errors)
                    (Vector similarity search)
                              ↓
                    Bedrock (Claude 3.5)
                    (Generate fix suggestions)
                              ↓
                    Knowledge Memory Agent
                    (Store solution)
                              ↓
                    API Gateway → User Response
```

---

## 5. Database Schema

### 5.1 DynamoDB Tables

#### Table: Users

**Purpose**: Store user profiles and preferences

```json
{
  "TableName": "Users",
  "KeySchema": [
    {
      "AttributeName": "userId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "userId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "email",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "EmailIndex",
      "KeySchema": [
        {
          "AttributeName": "email",
          "KeyType": "HASH"
        }
      ]
    }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Attributes**:
- `userId` (String, PK): Unique user identifier
- `email` (String, GSI): User email address
- `name` (String): Full name
- `preferredLanguage` (String): Default language (en, hi, te, ta, mr)
- `skillLevel` (String): Beginner/Intermediate/Advanced
- `createdAt` (Number): Unix timestamp
- `lastActive` (Number): Unix timestamp
- `preferences` (Map): User settings
- `subscriptionTier` (String): Free/Pro/Enterprise

#### Table: Sessions

**Purpose**: Track user sessions and conversation context

```json
{
  "TableName": "Sessions",
  "KeySchema": [
    {
      "AttributeName": "sessionId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "sessionId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "userId",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "UserSessionsIndex",
      "KeySchema": [
        {
          "AttributeName": "userId",
          "KeyType": "HASH"
        },
        {
          "AttributeName": "createdAt",
          "KeyType": "RANGE"
        }
      ]
    }
  ],
  "TimeToLiveSpecification": {
    "AttributeName": "ttl",
    "Enabled": true
  },
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Attributes**:
- `sessionId` (String, PK): Unique session identifier
- `userId` (String, GSI): User reference
- `createdAt` (Number, GSI SK): Session start time
- `lastUpdated` (Number): Last activity timestamp
- `mode` (String): learning/debug/hackathon/repo
- `conversationHistory` (List): Message array
- `contextSummary` (String): Session summary
- `ttl` (Number): Auto-deletion timestamp (30 days)

#### Table: LearningProgress

**Purpose**: Track user learning journey and achievements

```json
{
  "TableName": "LearningProgress",
  "KeySchema": [
    {
      "AttributeName": "userId",
      "KeyType": "HASH"
    },
    {
      "AttributeName": "topicId",
      "KeyType": "RANGE"
    }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Attributes**:
- `userId` (String, PK): User reference
- `topicId` (String, SK): Topic/skill identifier
- `topicName` (String): Human-readable topic name
- `proficiencyLevel` (Number): 0-100 score
- `completedLessons` (List): Lesson IDs
- `quizScores` (List): Assessment results
- `lastPracticed` (Number): Unix timestamp
- `weakAreas` (List): Identified gaps
- `totalTimeSpent` (Number): Minutes
- `milestones` (List): Achievements

#### Table: Roadmaps

**Purpose**: Store personalized learning roadmaps

```json
{
  "TableName": "Roadmaps",
  "KeySchema": [
    {
      "AttributeName": "roadmapId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "roadmapId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "userId",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "UserRoadmapsIndex",
      "KeySchema": [
        {
          "AttributeName": "userId",
          "KeyType": "HASH"
        }
      ]
    }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Attributes**:
- `roadmapId` (String, PK): Unique roadmap identifier
- `userId` (String, GSI): User reference
- `title` (String): Roadmap name
- `targetSkill` (String): Goal technology/skill
- `currentLevel` (String): Starting proficiency
- `targetLevel` (String): Desired proficiency
- `estimatedDuration` (Number): Days
- `milestones` (List): Structured phases
- `resources` (List): Learning materials
- `progress` (Number): Completion percentage
- `createdAt` (Number): Unix timestamp
- `status` (String): active/completed/paused

#### Table: HackathonProjects

**Purpose**: Store hackathon project plans and artifacts

```json
{
  "TableName": "HackathonProjects",
  "KeySchema": [
    {
      "AttributeName": "projectId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "projectId",
      "AttributeType": "S"
    },
    {
      "AttributeName": "userId",
      "AttributeType": "S"
    }
  ],
  "GlobalSecondaryIndexes": [
    {
      "IndexName": "UserProjectsIndex",
      "KeySchema": [
        {
          "AttributeName": "userId",
          "KeyType": "HASH"
        }
      ]
    }
  ],
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Attributes**:
- `projectId` (String, PK): Unique project identifier
- `userId` (String, GSI): User reference
- `projectName` (String): Project title
- `problemStatementS3Key` (String): S3 path to PDF
- `architecture` (Map): AWS architecture details
- `techStack` (List): Technologies
- `folderStructure` (Map): Project structure
- `databaseSchema` (Map): Data model
- `roadmap` (List): Implementation timeline
- `evaluationRubric` (Map): Scoring criteria
- `createdAt` (Number): Unix timestamp

#### Table: RepositoryAnalysis

**Purpose**: Cache repository analysis results

```json
{
  "TableName": "RepositoryAnalysis",
  "KeySchema": [
    {
      "AttributeName": "repoId",
      "KeyType": "HASH"
    }
  ],
  "AttributeDefinitions": [
    {
      "AttributeName": "repoId",
      "AttributeType": "S"
    }
  ],
  "TimeToLiveSpecification": {
    "AttributeName": "ttl",
    "Enabled": true
  },
  "BillingMode": "PAY_PER_REQUEST"
}
```

**Attributes**:
- `repoId` (String, PK): Hash of repo URL
- `repoUrl` (String): GitHub URL
- `s3Path` (String): Cloned repo location
- `folderStructure` (Map): Directory tree
- `architecturePattern` (String): Detected pattern
- `techStack` (List): Technologies
- `dataFlow` (Map): Execution paths
- `moduleSummaries` (Map): Component descriptions
- `analyzedAt` (Number): Unix timestamp
- `ttl` (Number): Auto-deletion (7 days)

### 5.2 OpenSearch Index Schema

#### Index: user_interactions

**Purpose**: Vector embeddings of user queries and responses

```json
{
  "mappings": {
    "properties": {
      "interactionId": { "type": "keyword" },
      "userId": { "type": "keyword" },
      "sessionId": { "type": "keyword" },
      "query": { "type": "text" },
      "response": { "type": "text" },
      "mode": { "type": "keyword" },
      "timestamp": { "type": "date" },
      "queryEmbedding": {
        "type": "knn_vector",
        "dimension": 1536,
        "method": {
          "name": "hnsw",
          "space_type": "cosinesimil",
          "engine": "nmslib"
        }
      },
      "responseEmbedding": {
        "type": "knn_vector",
        "dimension": 1536
      }
    }
  }
}
```

#### Index: code_snippets

**Purpose**: Vector embeddings of code examples and solutions

```json
{
  "mappings": {
    "properties": {
      "snippetId": { "type": "keyword" },
      "language": { "type": "keyword" },
      "framework": { "type": "keyword" },
      "code": { "type": "text" },
      "description": { "type": "text" },
      "tags": { "type": "keyword" },
      "usageCount": { "type": "integer" },
      "codeEmbedding": {
        "type": "knn_vector",
        "dimension": 1536,
        "method": {
          "name": "hnsw",
          "space_type": "cosinesimil"
        }
      }
    }
  }
}
```

#### Index: error_solutions

**Purpose**: Vector embeddings of error patterns and fixes

```json
{
  "mappings": {
    "properties": {
      "errorId": { "type": "keyword" },
      "errorMessage": { "type": "text" },
      "stackTrace": { "type": "text" },
      "language": { "type": "keyword" },
      "framework": { "type": "keyword" },
      "rootCause": { "type": "text" },
      "solution": { "type": "text" },
      "successRate": { "type": "float" },
      "errorEmbedding": {
        "type": "knn_vector",
        "dimension": 1536
      }
    }
  }
}
```

---

## 6. API Endpoints

### 6.1 REST API Endpoints

**Base URL**: `https://api.bharatdevmentor.ai/v1`

#### Authentication Endpoints

**POST /auth/register**
- Description: Register new user
- Request Body:
  ```json
  {
    "email": "string",
    "password": "string",
    "name": "string",
    "preferredLanguage": "string"
  }
  ```
- Response: User object + JWT token

**POST /auth/login**
- Description: User login
- Request Body:
  ```json
  {
    "email": "string",
    "password": "string"
  }
  ```
- Response: JWT token + refresh token

**POST /auth/refresh**
- Description: Refresh access token
- Request Body:
  ```json
  {
    "refreshToken": "string"
  }
  ```
- Response: New JWT token

#### Learning Assistant Endpoints

**POST /learning/explain**
- Description: Get adaptive explanation
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "query": "string",
    "level": "beginner|intermediate|advanced",
    "language": "en|hi|te|ta|mr"
  }
  ```
- Response:
  ```json
  {
    "explanation": "string",
    "relatedConcepts": ["string"],
    "confidence": 0.95
  }
  ```

**POST /learning/quiz**
- Description: Generate quiz questions
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "topic": "string",
    "difficulty": "easy|medium|hard",
    "questionCount": 5
  }
  ```
- Response:
  ```json
  {
    "questions": [
      {
        "question": "string",
        "options": ["string"],
        "correctAnswer": "string",
        "explanation": "string"
      }
    ]
  }
  ```

**POST /learning/flashcards**
- Description: Create flashcards
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "topic": "string",
    "count": 10
  }
  ```
- Response: Array of flashcard objects

#### Debug Assistant Endpoints

**POST /debug/analyze**
- Description: Analyze error and suggest fixes
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "errorMessage": "string",
    "stackTrace": "string",
    "code": "string",
    "language": "string",
    "framework": "string"
  }
  ```
- Response:
  ```json
  {
    "errorExplanation": "string",
    "rootCause": "string",
    "fixes": [
      {
        "description": "string",
        "code": "string",
        "likelihood": 0.85
      }
    ]
  }
  ```

#### Hackathon Mentor Endpoints

**POST /hackathon/upload-problem**
- Description: Upload problem statement PDF
- Headers: `Authorization: Bearer <token>`
- Request: Multipart form data with PDF file
- Response:
  ```json
  {
    "projectId": "string",
    "s3Key": "string",
    "status": "processing"
  }
  ```

**GET /hackathon/project/{projectId}**
- Description: Get project plan
- Headers: `Authorization: Bearer <token>`
- Response:
  ```json
  {
    "projectId": "string",
    "architecture": {},
    "techStack": [],
    "folderStructure": {},
    "databaseSchema": {},
    "roadmap": [],
    "evaluationRubric": {}
  }
  ```

**POST /hackathon/generate-plan**
- Description: Generate complete hackathon plan
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "problemStatement": "string",
    "constraints": {
      "duration": "48 hours",
      "teamSize": 4
    },
    "preferences": {
      "cloudProvider": "AWS",
      "programmingLanguage": "Python"
    }
  }
  ```
- Response: Complete project plan

#### Repository Analyzer Endpoints

**POST /repo/analyze**
- Description: Analyze GitHub repository
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "repoUrl": "string",
    "analysisDepth": "quick|detailed"
  }
  ```
- Response:
  ```json
  {
    "repoId": "string",
    "folderStructure": {},
    "architecturePattern": "string",
    "techStack": [],
    "dataFlow": {},
    "moduleSummaries": {}
  }
  ```

**POST /repo/upload**
- Description: Upload code archive for analysis
- Headers: `Authorization: Bearer <token>`
- Request: Multipart form data with ZIP file
- Response: Analysis result

#### Roadmap Endpoints

**POST /roadmap/generate**
- Description: Create learning roadmap
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "targetSkill": "string",
    "currentLevel": "beginner|intermediate|advanced",
    "timeAvailable": "hours per week",
    "preferences": {}
  }
  ```
- Response: Roadmap object

**GET /roadmap/{roadmapId}**
- Description: Get roadmap details
- Headers: `Authorization: Bearer <token>`
- Response: Roadmap object with progress

**PUT /roadmap/{roadmapId}/progress**
- Description: Update roadmap progress
- Headers: `Authorization: Bearer <token>`
- Request Body:
  ```json
  {
    "milestoneId": "string",
    "completed": true
  }
  ```
- Response: Updated roadmap

#### User Progress Endpoints

**GET /progress/overview**
- Description: Get user learning overview
- Headers: `Authorization: Bearer <token>`
- Response:
  ```json
  {
    "totalTopics": 15,
    "completedTopics": 8,
    "averageProficiency": 72,
    "weakAreas": [],
    "recentActivity": []
  }
  ```

**GET /progress/topic/{topicId}**
- Description: Get topic-specific progress
- Headers: `Authorization: Bearer <token>`
- Response: Detailed progress metrics

### 6.2 WebSocket API Endpoints

**Base URL**: `wss://ws.bharatdevmentor.ai`

#### Connection

**WS /chat**
- Description: Real-time chat interface
- Authentication: Query parameter `?token=<jwt>`
- Message Format:
  ```json
  {
    "action": "sendMessage",
    "sessionId": "string",
    "message": "string",
    "mode": "learning|debug|hackathon|repo"
  }
  ```
- Response Format:
  ```json
  {
    "type": "response|status|error",
    "content": "string",
    "metadata": {}
  }
  ```

---

## 7. Security Model

### 7.1 Authentication & Authorization

**Amazon Cognito User Pools**:
- Email/password authentication
- MFA support (optional)
- Social login (Google, GitHub)
- JWT token-based sessions
- Token expiration: 1 hour (access), 30 days (refresh)

**Authorization Levels**:
- **Free Tier**: Basic features, rate-limited
- **Pro Tier**: Advanced features, higher limits
- **Enterprise Tier**: Custom limits, priority support

### 7.2 IAM Roles & Policies

**Lambda Execution Role**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:UpdateItem",
        "dynamodb:Query"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": "arn:aws:bedrock:*:*:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::bharat-devmentor-*/*"
    }
  ]
}
```

**Step Functions Execution Role**:
- Invoke Lambda functions
- Pass execution role to Lambda
- Publish to EventBridge

### 7.3 Data Security

**Encryption**:
- At Rest: S3 (SSE-S3), DynamoDB (AWS managed keys)
- In Transit: TLS 1.3 for all API calls
- Secrets: AWS Secrets Manager for API keys

**Data Privacy**:
- User data isolation by userId
- No cross-user data access
- GDPR-compliant data deletion
- Audit logging via CloudTrail

### 7.4 API Security

**Rate Limiting**:
- Free Tier: 100 requests/hour
- Pro Tier: 1000 requests/hour
- Enterprise: Custom limits

**Throttling**:
- API Gateway: 10,000 requests/second burst
- Steady state: 5,000 requests/second

**Input Validation**:
- Schema validation at API Gateway
- Sanitization in Lambda functions
- SQL injection prevention
- XSS protection

---

## 8. Deployment Strategy

### 8.1 Infrastructure as Code

**AWS CDK (TypeScript)**:

```typescript
import * as cdk from 'aws-cdk-lib';
import * as lambda from 'aws-cdk-lib/aws-lambda';
import * as apigateway from 'aws-cdk-lib/aws-apigateway';
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as cognito from 'aws-cdk-lib/aws-cognito';
import * as stepfunctions from 'aws-cdk-lib/aws-stepfunctions';

export class BharatDevMentorStack extends cdk.Stack {
  constructor(scope: cdk.App, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // Cognito User Pool
    const userPool = new cognito.UserPool(this, 'UserPool', {
      selfSignUpEnabled: true,
      signInAliases: { email: true },
      passwordPolicy: {
        minLength: 8,
        requireUppercase: true,
        requireDigits: true
      }
    });

    // DynamoDB Tables
    const usersTable = new dynamodb.Table(this, 'Users', {
      partitionKey: { name: 'userId', type: dynamodb.AttributeType.STRING },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST
    });

    // S3 Buckets
    const documentBucket = new s3.Bucket(this, 'Documents', {
      encryption: s3.BucketEncryption.S3_MANAGED,
      versioned: true
    });

    // Lambda Functions
    const learningAgentFn = new lambda.Function(this, 'LearningAgent', {
      runtime: lambda.Runtime.PYTHON_3_11,
      handler: 'index.handler',
      code: lambda.Code.fromAsset('lambda/learning-agent'),
      timeout: cdk.Duration.seconds(30),
      memorySize: 1024
    });

    // API Gateway
    const api = new apigateway.RestApi(this, 'API', {
      restApiName: 'Bharat DevMentor API',
      deployOptions: {
        stageName: 'prod',
        throttlingRateLimit: 5000,
        throttlingBurstLimit: 10000
      }
    });

    // Step Functions State Machine
    const stateMachine = new stepfunctions.StateMachine(this, 'Orchestrator', {
      definition: /* state machine definition */,
      timeout: cdk.Duration.minutes(5)
    });
  }
}
```

### 8.2 CI/CD Pipeline

**GitHub Actions Workflow**:

```yaml
name: Deploy Bharat DevMentor AI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run tests
        run: npm test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-south-1
      - name: Deploy CDK stack
        run: |
          npm install
          npm run cdk deploy --all
```

### 8.3 Environment Strategy

**Environments**:
- **Development**: Feature testing, isolated resources
- **Staging**: Pre-production validation
- **Production**: Live user traffic

**Environment Variables**:
```bash
# Development
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0
OPENSEARCH_ENDPOINT=https://dev-search.example.com
DYNAMODB_TABLE_PREFIX=dev-

# Production
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0
OPENSEARCH_ENDPOINT=https://prod-search.example.com
DYNAMODB_TABLE_PREFIX=prod-
```

### 8.4 Rollback Strategy

**Automated Rollback Triggers**:
- Error rate > 5%
- Latency p99 > 3 seconds
- Lambda throttling > 10%

**Rollback Process**:
1. CloudWatch Alarm triggers
2. EventBridge rule invokes rollback Lambda
3. CDK reverts to previous stack version
4. API Gateway switches to previous stage
5. Notification sent to ops team

---

## 9. Scalability Plan

### 9.1 Horizontal Scaling

**Lambda Concurrency**:
- Reserved concurrency per function: 100
- Burst concurrency: 1000
- Auto-scaling based on invocation rate

**DynamoDB Capacity**:
- On-demand billing mode
- Auto-scaling for provisioned mode (if needed)
- Global tables for multi-region (future)

**OpenSearch Cluster**:
- Initial: 2 data nodes (t3.medium.search)
- Scale to: 6 data nodes under load
- Auto-scaling based on CPU/memory

### 9.2 Caching Strategy

**API Gateway Cache**:
- TTL: 5 minutes for static content
- Cache key: Request path + query parameters

**Lambda Layer Caching**:
- Shared dependencies in Lambda layers
- Bedrock SDK, common utilities

**Application-Level Cache**:
- ElastiCache Redis (optional)
- Session state caching
- Frequently accessed user data

### 9.3 Performance Optimization

**Lambda Optimization**:
- Provisioned concurrency for critical functions
- ARM64 architecture (Graviton2)
- Connection pooling for DynamoDB

**Bedrock Optimization**:
- Prompt caching for repeated queries
- Streaming responses for long outputs
- Batch processing for embeddings

**Database Optimization**:
- DynamoDB single-table design
- Composite sort keys for efficient queries
- GSI for access patterns

### 9.4 Load Testing

**Target Metrics**:
- 10,000 concurrent users
- 50,000 requests/minute
- p99 latency < 2 seconds

**Testing Tools**:
- Artillery for load generation
- CloudWatch for monitoring
- X-Ray for bottleneck identification

---

## 10. Monitoring Strategy

### 10.1 CloudWatch Metrics

**Lambda Metrics**:
- Invocations
- Duration
- Errors
- Throttles
- Concurrent executions

**API Gateway Metrics**:
- Request count
- Latency (p50, p90, p99)
- 4xx/5xx errors
- Cache hit rate

**DynamoDB Metrics**:
- Read/write capacity units
- Throttled requests
- Latency

**Bedrock Metrics**:
- Model invocations
- Token usage
- Latency
- Errors

### 10.2 CloudWatch Alarms

**Critical Alarms**:
```json
{
  "AlarmName": "HighErrorRate",
  "MetricName": "Errors",
  "Threshold": 5,
  "ComparisonOperator": "GreaterThanThreshold",
  "EvaluationPeriods": 2,
  "Period": 60,
  "Statistic": "Sum",
  "ActionsEnabled": true,
  "AlarmActions": ["arn:aws:sns:region:account:ops-alerts"]
}
```

**Warning Alarms**:
- Lambda duration > 25 seconds
- DynamoDB throttling > 0
- API Gateway latency p99 > 2 seconds

### 10.3 Logging Strategy

**Log Levels**:
- ERROR: Critical failures
- WARN: Degraded performance
- INFO: Normal operations
- DEBUG: Detailed troubleshooting (dev only)

**Structured Logging**:
```json
{
  "timestamp": "2026-02-08T10:30:00Z",
  "level": "INFO",
  "service": "learning-agent",
  "userId": "user123",
  "sessionId": "session456",
  "action": "explain_concept",
  "duration": 1250,
  "status": "success"
}
```

**Log Retention**:
- Production: 30 days
- Development: 7 days
- Archived to S3 for compliance

### 10.4 Distributed Tracing

**AWS X-Ray Integration**:
- Trace all Lambda invocations
- Track Step Functions execution
- Monitor Bedrock API calls
- Identify bottlenecks

**Trace Analysis**:
- Service map visualization
- Latency distribution
- Error analysis
- Dependency tracking

### 10.5 Dashboards

**Operations Dashboard**:
- Real-time request rate
- Error rate by service
- Latency percentiles
- Active users

**Business Dashboard**:
- Daily active users
- Feature usage breakdown
- Learning progress metrics
- Cost per user

---

## 11. Cost Optimization Plan

### 11.1 Cost Breakdown Estimate

**Monthly Cost Projection** (1000 active users):

| Service | Usage | Cost |
|---------|-------|------|
| Lambda | 10M invocations, 512MB, 5s avg | $50 |
| Bedrock | 5M tokens/month | $150 |
| DynamoDB | 10M reads, 5M writes | $30 |
| OpenSearch | 2 t3.medium nodes | $140 |
| S3 | 100GB storage, 1M requests | $5 |
| API Gateway | 10M requests | $35 |
| Cognito | 1000 MAU | $5 |
| CloudWatch | Logs + metrics | $20 |
| **Total** | | **$435/month** |

### 11.2 Cost Optimization Strategies

**Lambda Optimization**:
- Right-size memory allocation
- Use ARM64 for 20% cost savings
- Reduce cold starts with provisioned concurrency (critical paths only)

**Bedrock Optimization**:
- Implement prompt caching
- Use smaller models for simple tasks
- Batch embedding generation

**Storage Optimization**:
- S3 Intelligent-Tiering for documents
- DynamoDB TTL for temporary data
- Compress large objects

**Network Optimization**:
- VPC endpoints for AWS service calls
- CloudFront for static content
- Reduce inter-region data transfer

### 11.3 Cost Monitoring

**AWS Cost Explorer**:
- Daily cost tracking
- Service-level breakdown
- Anomaly detection

**Budget Alerts**:
- Alert at 80% of monthly budget
- Forecast-based alerts
- Per-service budgets

### 11.4 Reserved Capacity

**OpenSearch Reserved Instances**:
- 1-year commitment: 30% savings
- 3-year commitment: 50% savings

**Savings Plans**:
- Compute Savings Plan for Lambda
- 1-year commitment for predictable workloads

---

## 12. Disaster Recovery

### 12.1 Backup Strategy

**DynamoDB Backups**:
- Point-in-time recovery enabled
- Daily automated backups
- 35-day retention

**S3 Versioning**:
- Enabled on all buckets
- Lifecycle policy: Archive to Glacier after 90 days

**Configuration Backups**:
- CDK code in Git
- Infrastructure state in S3

### 12.2 Recovery Objectives

**RTO (Recovery Time Objective)**: 1 hour
**RPO (Recovery Point Objective)**: 5 minutes

### 12.3 Multi-Region Strategy (Future)

**Active-Passive Setup**:
- Primary: ap-south-1 (Mumbai)
- Secondary: ap-southeast-1 (Singapore)
- Route53 health checks for failover

---

## 13. Compliance & Governance

### 13.1 Data Residency

- All data stored in India region (ap-south-1)
- Compliance with Indian data protection laws
- User consent for data processing

### 13.2 Audit Logging

**AWS CloudTrail**:
- All API calls logged
- 90-day retention
- Archived to S3 for compliance

### 13.3 Access Control

**Principle of Least Privilege**:
- IAM roles with minimal permissions
- Service-specific roles
- Regular access reviews

---

## 14. Testing Strategy

### 14.1 Unit Testing

**Lambda Functions**:
- Python: pytest
- Coverage target: 80%
- Mock Bedrock/DynamoDB calls

### 14.2 Integration Testing

**API Testing**:
- Postman collections
- Automated via CI/CD
- Test all endpoints

### 14.3 End-to-End Testing

**User Flows**:
- Registration → Learning → Progress tracking
- Problem upload → Architecture generation
- Repository analysis → Documentation

### 14.4 Load Testing

**Artillery Scripts**:
```yaml
config:
  target: 'https://api.bharatdevmentor.ai'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up"
    - duration: 300
      arrivalRate: 50
      name: "Sustained load"
scenarios:
  - name: "Learning flow"
    flow:
      - post:
          url: "/v1/learning/explain"
          json:
            query: "Explain AWS Lambda"
            level: "beginner"
```

---

## 15. Future Enhancements

### 15.1 Phase 2 Features

- Voice-based interaction (Amazon Polly)
- Video tutorial generation
- Collaborative learning rooms
- Gamification and leaderboards

### 15.2 Advanced AI Features

- Fine-tuned models for Indian context
- Multi-modal learning (images, diagrams)
- Personalized learning paths with RL
- Automated code review

### 15.3 Platform Expansion

- Mobile apps (iOS/Android)
- VS Code extension
- Slack/Discord integration
- API marketplace for third-party integrations

---

## 16. Success Metrics

### 16.1 Technical Metrics

- API availability: 99.9%
- p99 latency: < 2 seconds
- Error rate: < 0.1%
- Cold start rate: < 5%

### 16.2 Business Metrics

- Monthly active users: 10,000 (6 months)
- User retention: 60% (30-day)
- Average session duration: 15 minutes
- Feature adoption: 70% use 3+ modes

### 16.3 Learning Metrics

- Average proficiency improvement: 25%
- Quiz pass rate: 75%
- Roadmap completion: 40%
- User satisfaction: 4.5/5

---

## Appendix A: Technology Stack Summary

**Frontend**:
- React 18
- Next.js 14
- TailwindCSS
- WebSocket client

**Backend**:
- AWS Lambda (Python 3.11)
- AWS Step Functions
- Amazon Bedrock
- Amazon OpenSearch

**Infrastructure**:
- AWS CDK (TypeScript)
- GitHub Actions
- AWS CloudFormation

**AI/ML**:
- Claude 3.5 Sonnet (generation)
- Titan Embeddings (vectors)
- MCP agent framework

**Monitoring**:
- CloudWatch
- X-Ray
- CloudTrail

---

## Appendix B: Glossary

- **MCP**: Model Context Protocol - Framework for modular AI agents
- **RAG**: Retrieval-Augmented Generation - Context-enhanced LLM responses
- **Embedding**: Vector representation of text for semantic search
- **Step Functions**: AWS service for workflow orchestration
- **Bedrock**: AWS managed service for foundation models
- **OpenSearch**: Distributed search and analytics engine

---

**End of Design Document**
