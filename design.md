# Design Document: AI Government Scheme Assistant

## Overview

The AI Government Scheme Assistant is a multi-tier application that connects users (villagers and students) with relevant government schemes through an intelligent recommendation system. The architecture emphasizes accessibility, multi-language support, and ease of use for users with varying levels of digital literacy.

The system consists of:
- A conversational AI interface for natural language interaction
- A recommendation engine that matches user profiles with eligible schemes
- A scheme database with comprehensive government program information
- Multi-language support for regional accessibility
- Application tracking and guidance features

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[User Interface Layer]
    API[API Gateway]
    Auth[Authentication Service]
    Profile[Profile Service]
    Rec[Recommendation Engine]
    NLP[NLP Service]
    Scheme[Scheme Service]
    Track[Tracking Service]
    DB[(Database)]
    Cache[(Cache)]
    
    User --> API
    API --> Auth
    API --> Profile
    API --> Rec
    API --> NLP
    API --> Scheme
    API --> Track
    
    Profile --> DB
    Scheme --> DB
    Track --> DB
    Rec --> Cache
    Rec --> Scheme
    Rec --> Profile
    NLP --> Rec
    NLP --> Scheme
```

### Component Layers

1. **Presentation Layer**: Web and mobile interfaces with voice input support
2. **API Layer**: RESTful API gateway handling all client requests
3. **Service Layer**: Business logic components (Profile, Recommendation, NLP, Scheme, Tracking)
4. **Data Layer**: Database for persistent storage, cache for performance optimization
5. **Integration Layer**: External APIs for government portals (when available)

### Technology Considerations

- **Frontend**: Progressive Web App (PWA) for cross-platform compatibility without app installation
- **Backend**: Microservices architecture for scalability and maintainability
- **Database**: Relational database for structured scheme data, document store for user profiles
- **Cache**: Redis or similar for recommendation caching
- **NLP**: Pre-trained language models with fine-tuning for government scheme domain
- **Multi-language**: Translation service with localized content management

## Components and Interfaces

### 1. Profile Service

**Responsibility**: Manage user profile information and preferences

**Interface**:
```
createProfile(userId, profileData) -> Profile
updateProfile(userId, updates) -> Profile
getProfile(userId) -> Profile
deleteProfile(userId) -> Boolean
validateProfile(profileData) -> ValidationResult
```

**Data Model**:
```
Profile {
  userId: String
  age: Integer
  incomeLevel: Enum[BPL, APL, Middle, High]
  educationStatus: Enum[Primary, Secondary, Graduate, PostGraduate, Other]
  occupation: String
  location: {
    state: String
    district: String
    village: String
  }
  category: Enum[General, SC, ST, OBC, EWS]
  language: String
  createdAt: Timestamp
  updatedAt: Timestamp
}
```

### 2. Scheme Service

**Responsibility**: Manage government scheme information and queries

**Interface**:
```
getScheme(schemeId) -> Scheme
searchSchemes(query, filters) -> List[Scheme]
addScheme(schemeData) -> Scheme
updateScheme(schemeId, updates) -> Scheme
getActiveSchemes() -> List[Scheme]
checkEligibility(userId, schemeId) -> EligibilityResult
```

**Data Model**:
```
Scheme {
  schemeId: String
  name: Map[Language, String]
  description: Map[Language, String]
  category: Enum[Education, Health, Agriculture, Housing, Employment, Social_Welfare]
  benefits: Map[Language, String]
  eligibilityCriteria: {
    ageRange: {min: Integer, max: Integer}
    incomeLevel: List[Enum]
    educationLevel: List[Enum]
    category: List[Enum]
    location: {states: List[String], districts: List[String]}
    gender: Enum[Any, Male, Female, Other]
    customCriteria: List[Criterion]
  }
  requiredDocuments: List[Document]
  applicationProcess: Map[Language, List[Step]]
  applicationDeadline: Date
  issuingAuthority: Enum[Central, State]
  state: String (if state-level)
  officialLink: URL
  contactInfo: ContactDetails
  status: Enum[Active, Expired, Suspended]
  createdAt: Timestamp
  updatedAt: Timestamp
}

Document {
  name: Map[Language, String]
  description: Map[Language, String]
  format: String
  isMandatory: Boolean
}

Step {
  stepNumber: Integer
  description: String
  estimatedTime: String
}
```

### 3. Recommendation Engine

**Responsibility**: Match users with relevant schemes based on eligibility

**Interface**:
```
getRecommendations(userId) -> List[ScoredScheme]
calculateRelevanceScore(profile, scheme) -> Float
rankSchemes(schemes, profile) -> List[ScoredScheme]
```

**Algorithm**:
1. Fetch user profile
2. Retrieve all active schemes
3. Filter schemes by hard eligibility criteria (age, income, location, category)
4. Calculate relevance score for each eligible scheme:
   - Base score: 100 points for meeting all criteria
   - Bonus points for:
     - Exact category match: +20
     - Education level match: +15
     - Location specificity (district/village): +10
     - Deadline urgency (within 30 days): +10
5. Sort schemes by relevance score (descending)
6. Cache results for 24 hours

**Data Model**:
```
ScoredScheme {
  scheme: Scheme
  relevanceScore: Float
  matchedCriteria: List[String]
  missingCriteria: List[String]
}

EligibilityResult {
  isEligible: Boolean
  matchedCriteria: List[String]
  failedCriteria: List[String]
  suggestions: List[String]
}
```

### 4. NLP Service

**Responsibility**: Process natural language queries and provide conversational interface

**Interface**:
```
processQuery(userId, query, language) -> Response
extractIntent(query) -> Intent
extractEntities(query) -> List[Entity]
generateResponse(intent, entities, context) -> String
maintainContext(userId, conversationHistory) -> Context
```

**Supported Intents**:
- `find_schemes`: User wants to discover schemes
- `check_eligibility`: User wants to know if they qualify
- `get_documents`: User wants to know required documents
- `application_process`: User wants application guidance
- `track_application`: User wants to check application status

**Data Model**:
```
Intent {
  type: Enum[find_schemes, check_eligibility, get_documents, application_process, track_application]
  confidence: Float
}

Entity {
  type: Enum[scheme_name, category, document_type, location]
  value: String
  confidence: Float
}

Context {
  userId: String
  conversationHistory: List[Exchange]
  currentScheme: String (optional)
  lastIntent: Intent
}

Exchange {
  userQuery: String
  systemResponse: String
  timestamp: Timestamp
}
```

### 5. Tracking Service

**Responsibility**: Track user application submissions and status

**Interface**:
```
addApplication(userId, schemeId, referenceNumber) -> Application
updateApplicationStatus(applicationId, status) -> Application
getApplications(userId) -> List[Application]
fetchStatusFromAPI(referenceNumber, portal) -> Status (where available)
```

**Data Model**:
```
Application {
  applicationId: String
  userId: String
  schemeId: String
  referenceNumber: String
  submittedDate: Date
  status: Enum[Submitted, Under_Review, Approved, Rejected, Pending_Documents]
  lastUpdated: Timestamp
  notes: String
}
```

### 6. Translation Service

**Responsibility**: Provide multi-language support for content

**Interface**:
```
translate(text, fromLanguage, toLanguage) -> String
getLocalizedContent(contentId, language) -> String
detectLanguage(text) -> Language
```

## Data Models

### Core Entities

All core data models are defined in the Components section above:
- Profile
- Scheme
- ScoredScheme
- EligibilityResult
- Application
- Intent, Entity, Context (for NLP)

### Database Schema Considerations

**Users Table**:
- Primary key: userId
- Indexes: location (state, district), category, incomeLevel

**Schemes Table**:
- Primary key: schemeId
- Indexes: status, category, issuingAuthority, applicationDeadline
- Full-text search index on name and description

**Applications Table**:
- Primary key: applicationId
- Foreign keys: userId, schemeId
- Indexes: userId, status, submittedDate

**Localized Content Table**:
- Composite key: (contentId, language)
- Stores translations for scheme names, descriptions, and UI elements

