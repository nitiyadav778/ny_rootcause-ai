# Design Document: RootCause AI

## Overview

RootCause AI is an AI-powered debugging assistant that helps developers understand the fundamental reasons behind code failures. The system architecture follows a layered approach with a web-based frontend, RESTful API gateway, AI reasoning engine, and cloud storage backend. The design emphasizes explanation-first behavior, structured reasoning, and learning-focused interactions rather than quick code fixes.

The system processes code submissions through multiple analysis stages: code parsing, intent inference, root cause identification, mental model detection, explanation generation, and prevention rule creation. Each stage builds upon the previous one to deliver comprehensive debugging insights.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WebUI[Web Application]
        IDE[IDE Extension]
    end
    
    subgraph "API Layer"
        Gateway[API Gateway]
        Auth[Authentication Service]
    end
    
    subgraph "Processing Layer"
        Analyzer[Code Analyzer]
        Reasoning[Reasoning Engine]
        Explainer[Explanation Generator]
        Learning[Learning Rule Engine]
    end
    
    subgraph "AI Layer"
        LLM[LLM Service]
        Classifier[Error Classifier]
    end
    
    subgraph "Data Layer"
        DB[(Database)]
        Storage[(Object Storage)]
    end
    
    WebUI --> Gateway
    IDE --> Gateway
    Gateway --> Auth
    Gateway --> Analyzer
    Analyzer --> Reasoning
    Reasoning --> LLM
    Reasoning --> Classifier
    Reasoning --> Explainer
    Explainer --> Learning
    Learning --> DB
    Analyzer --> Storage
    DB --> Gateway
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant FE as Frontend
    participant GW as API Gateway
    participant CA as Code Analyzer
    participant RE as Reasoning Engine
    participant EG as Explanation Generator
    participant LR as Learning Rule Engine
    participant DB as Database
    
    Dev->>FE: Submit code + error
    FE->>GW: POST /analyze
    GW->>CA: Parse code
    CA->>CA: Infer intent
    CA->>RE: Analyze error
    RE->>RE: Identify root cause
    RE->>RE: Detect mental model
    RE->>EG: Generate explanation
    EG->>LR: Create prevention rule
    LR->>DB: Store session
    DB->>GW: Return analysis
    GW->>FE: Return structured response
    FE->>Dev: Display explanation
```

## Components and Interfaces

### 1. Frontend Component

**Responsibilities:**
- Provide code editor interface for submission
- Display structured explanations with visual hierarchy
- Highlight relevant code lines during explanation
- Manage user navigation between analysis sections
- Handle user authentication and session management

**Key Interfaces:**
```typescript
interface CodeSubmission {
  code: string;
  errorMessage?: string;
  language: string;
  context?: string;
}

interface AnalysisResponse {
  sessionId: string;
  intent: DeveloperIntent;
  rootCause: RootCause;
  mentalModel: MentalModelAnalysis;
  explanation: StructuredExplanation;
  preventionRule: PreventionRule;
  timestamp: string;
}

interface DeveloperIntent {
  inferredGoal: string;
  expectedBehavior: string;
  actualBehavior: string;
  confidence: number;
}
```

### 2. API Gateway

**Responsibilities:**
- Route requests to appropriate backend services
- Authenticate and authorize requests
- Rate limiting and request validation
- Response formatting and error handling
- Request logging and monitoring

**Key Endpoints:**
```
POST   /api/v1/analyze          - Submit code for analysis
GET    /api/v1/sessions/:id     - Retrieve analysis session
GET    /api/v1/history          - Get user's debugging history
POST   /api/v1/rules/save       - Save prevention rule
GET    /api/v1/rules            - Retrieve saved rules
DELETE /api/v1/sessions/:id     - Delete session data
```

### 3. Code Analyzer

**Responsibilities:**
- Parse code according to language syntax
- Extract code structure and context
- Infer developer intent from code patterns
- Identify error locations and types
- Prepare analysis context for reasoning engine

**Key Interfaces:**
```typescript
interface CodeAnalysis {
  syntaxTree: AST;
  errorType: 'syntax' | 'runtime' | 'logic';
  errorLocation: CodeLocation;
  relevantContext: CodeContext;
  inferredIntent: DeveloperIntent;
}

interface CodeLocation {
  file?: string;
  line: number;
  column: number;
  snippet: string;
}

interface CodeContext {
  variables: VariableState[];
  functionCalls: FunctionCall[];
  controlFlow: ControlFlowNode[];
}
```

### 4. Reasoning Engine

**Responsibilities:**
- Classify error types (syntax, runtime, logic)
- Identify root cause versus symptoms
- Detect incorrect mental models or assumptions
- Trace error propagation
- Coordinate with LLM service for deep analysis

**Key Interfaces:**
```typescript
interface RootCause {
  type: 'syntax' | 'runtime' | 'logic';
  primaryCause: string;
  location: CodeLocation;
  errorPropagation: PropagationTrace[];
  confidence: number;
}

interface MentalModelAnalysis {
  flawedAssumption: string;
  correctModel: string;
  partiallyCorrectAspects?: string[];
  whyItFailed: string;
}

interface PropagationTrace {
  step: number;
  location: CodeLocation;
  description: string;
}
```

### 5. Explanation Generator

**Responsibilities:**
- Structure explanations in sequential steps
- Present correct vs flawed mental models
- Highlight relevant code for each step
- Format explanations for readability
- Adapt language to developer level

**Key Interfaces:**
```typescript
interface StructuredExplanation {
  steps: ExplanationStep[];
  summary: string;
  codeHighlights: CodeHighlight[];
}

interface ExplanationStep {
  stepNumber: number;
  title: string;
  description: string;
  relatedCode?: CodeLocation;
  visualAid?: string;
}

interface CodeHighlight {
  location: CodeLocation;
  reason: string;
  highlightType: 'error' | 'relevant' | 'correct';
}
```

### 6. Learning Rule Engine

**Responsibilities:**
- Generate prevention rules from error analysis
- Categorize rules by error type and concept
- Format rules as actionable guidelines
- Make rules generalizable beyond specific examples
- Store and retrieve saved rules

**Key Interfaces:**
```typescript
interface PreventionRule {
  id: string;
  title: string;
  description: string;
  category: string;
  errorType: string;
  programmingConcept: string;
  actionableGuideline: string;
  relatedToSession: string;
}
```

## Data Models

### Database Schema

```typescript
// User Account
interface User {
  userId: string;
  email: string;
  createdAt: Date;
  subscription: 'free' | 'pro' | 'enterprise';
  preferences: UserPreferences;
}

interface UserPreferences {
  defaultLanguage: string;
  explanationDetail: 'concise' | 'detailed';
  theme: 'light' | 'dark';
}

// Debugging Session
interface DebuggingSession {
  sessionId: string;
  userId: string;
  submittedAt: Date;
  codeSubmission: CodeSubmission;
  analysis: CodeAnalysis;
  rootCause: RootCause;
  mentalModel: MentalModelAnalysis;
  explanation: StructuredExplanation;
  preventionRule: PreventionRule;
  userFeedback?: SessionFeedback;
}

interface SessionFeedback {
  helpful: boolean;
  accurateRootCause: boolean;
  comments?: string;
  rating: number; // 1-5
}

// Saved Prevention Rules
interface SavedRule {
  ruleId: string;
  userId: string;
  preventionRule: PreventionRule;
  savedAt: Date;
  timesReviewed: number;
  lastReviewedAt?: Date;
}

// Error Classification
interface ErrorClassification {
  errorSignature: string;
  errorType: string;
  commonCauses: string[];
  frequency: number;
  lastSeen: Date;
}
```

### Storage Structure

**Object Storage (S3):**
- `/code-submissions/{userId}/{sessionId}/code.txt` - Original submitted code
- `/code-submissions/{userId}/{sessionId}/error.txt` - Error message
- `/analysis-cache/{sessionId}/analysis.json` - Cached analysis results

**Database Tables:**
- `users` - User accounts and preferences
- `debugging_sessions` - Complete debugging session records
- `saved_rules` - User-saved prevention rules
- `error_classifications` - Error pattern catalog
- `session_feedback` - User feedback on analyses

## AI Processing Flow

### Stage 1: Code Parsing and Intent Inference

```mermaid
graph LR
    A[Code Input] --> B[Language Detection]
    B --> C[Syntax Parsing]
    C --> D[AST Generation]
    D --> E[Context Extraction]
    E --> F[Intent Inference]
    F --> G[Analysis Context]
```

**Process:**
1. Detect programming language from submission
2. Parse code using language-specific parser
3. Generate Abstract Syntax Tree (AST)
4. Extract variables, functions, control flow
5. Infer developer intent from patterns:
   - Function names and signatures
   - Variable naming conventions
   - Code comments
   - Control flow structure
6. Prepare context for reasoning engine

### Stage 2: Root Cause Analysis

```mermaid
graph TB
    A[Analysis Context] --> B{Error Type?}
    B -->|Syntax| C[Syntax Analysis]
    B -->|Runtime| D[Runtime Analysis]
    B -->|Logic| E[Logic Analysis]
    C --> F[Identify Primary Cause]
    D --> F
    E --> F
    F --> G[Trace Propagation]
    G --> H[Root Cause Result]
```

**Process:**
1. Classify error as syntax, runtime, or logic
2. For syntax errors: Identify malformed constructs
3. For runtime errors: Analyze execution context and state
4. For logic errors: Compare intended vs actual behavior
5. Distinguish symptoms from root causes
6. Trace error propagation from origin to manifestation
7. Assign confidence level to root cause identification

### Stage 3: Mental Model Detection

**LLM Prompt Strategy:**
```
Given:
- Developer's code: {code}
- Inferred intent: {intent}
- Root cause: {rootCause}

Analyze:
1. What assumption did the developer make about how the code would work?
2. Why is this assumption incorrect?
3. What is the correct mental model?
4. Which aspects of their understanding were correct?

Format response as structured JSON.
```

**Process:**
1. Send context to LLM with structured prompt
2. Parse LLM response for mental model analysis
3. Validate that flawed assumption explains the error
4. Identify partially correct aspects
5. Formulate correct mental model explanation

### Stage 4: Explanation Generation

**Structure:**
1. **Introduction**: Brief summary of what went wrong
2. **Root Cause**: Technical explanation of the primary cause
3. **Mental Model Comparison**: Flawed vs correct understanding
4. **Step-by-Step Reasoning**: Sequential explanation of why error occurred
5. **Code Walkthrough**: Highlighted code with annotations
6. **Key Takeaway**: Main lesson from this error

**Formatting Rules:**
- Use numbered steps for sequential reasoning
- Highlight code inline with explanations
- Use visual indicators (✓ correct, ✗ incorrect)
- Keep language clear and technical but accessible
- Provide code examples only to illustrate concepts

### Stage 5: Prevention Rule Generation

**Rule Template:**
```
Title: [Concise description of the mistake pattern]
Category: [Error type / Programming concept]
Rule: [Actionable guideline in imperative form]
Why: [Brief explanation of why this prevents the error]
Example: [Minimal code example showing correct approach]
```

**Generation Process:**
1. Extract generalizable pattern from specific error
2. Formulate as actionable "do this" or "avoid this" guideline
3. Categorize by error type and programming concept
4. Add brief rationale
5. Include minimal illustrative example


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, several properties can be consolidated to avoid redundancy:
- Properties 1.1 and 1.2 both test submission acceptance and can be combined into one property about accepting valid submissions
- Properties 7.1 and 7.4 both test that code isn't auto-provided without explanation
- Properties 10.1 and 10.2 both test session persistence and retrieval (round-trip property)
- Properties 10.4 and 6.3 both test prevention rule persistence (round-trip property)
- Properties related to field presence (2.1, 3.1, 3.4, 4.1, 5.1, 6.1) can be combined into structural validation properties

### Core System Properties

**Property 1: Submission acceptance**
*For any* valid code submission (with or without error message), the system should accept it and return a session ID indicating analysis has been initiated.
**Validates: Requirements 1.1, 1.2**

**Property 2: Input validation**
*For any* submission, if the input format is invalid, the system should reject it with a descriptive error; if valid, it should be accepted.
**Validates: Requirements 1.4**

**Property 3: Multi-language support**
*For any* supported programming language, submitting valid code in that language should result in successful analysis.
**Validates: Requirements 1.5**

**Property 4: Intent inference presence**
*For any* code submission, the analysis response should include an inferred intent with expected and actual behavior fields.
**Validates: Requirements 2.1, 2.4**

**Property 5: Intent influenced by code features**
*For any* code submission, modifying variable names or function signatures should result in a different inferred intent.
**Validates: Requirements 2.2**

**Property 6: Comments influence intent**
*For any* code submission, adding descriptive comments should result in an intent inference that reflects the comment content.
**Validates: Requirements 2.3**

**Property 7: Error classification completeness**
*For any* error analysis, the root cause should be classified as exactly one of: syntax, runtime, or logic error.
**Validates: Requirements 3.1**

**Property 8: Primary cause identification**
*For any* error analysis, the response should include a primary root cause even when multiple potential causes exist.
**Validates: Requirements 3.2**

**Property 9: Root cause location**
*For any* identified root cause, the response should include specific code location information (line, column, snippet).
**Validates: Requirements 3.4**

**Property 10: Error propagation trace**
*For any* root cause analysis, the response should include a propagation trace with sequential steps from origin to manifestation.
**Validates: Requirements 3.5**

**Property 11: Mental model analysis presence**
*For any* root cause identification, the response should include mental model analysis with flawed assumption and correct model fields.
**Validates: Requirements 4.1**

**Property 12: Partial correctness identification**
*For any* mental model analysis where the developer's understanding was partially correct, the response should identify which aspects were correct.
**Validates: Requirements 4.3**

**Property 13: Causality explanation**
*For any* mental model analysis, the response should include an explanation of why the incorrect model led to the observed error.
**Validates: Requirements 4.4**

**Property 14: Sequential explanation structure**
*For any* generated explanation, it should be structured as numbered sequential steps with each step having a title and description.
**Validates: Requirements 5.1**

**Property 15: Mental model comparison**
*For any* explanation, it should present both the flawed mental model and the correct mental model.
**Validates: Requirements 5.2**

**Property 16: Code highlights association**
*For any* explanation with code highlights, each highlight should reference a valid code location and be associated with a reasoning step.
**Validates: Requirements 5.4**

**Property 17: Prevention rule generation**
*For any* completed analysis, the response should include a generated prevention rule with title, description, and category fields.
**Validates: Requirements 6.1**

**Property 18: Actionable rule format**
*For any* prevention rule, the description should be formatted as an actionable guideline using imperative language.
**Validates: Requirements 6.2**

**Property 19: Prevention rule persistence round-trip**
*For any* prevention rule, saving it and then retrieving it should return an equivalent rule with the same content.
**Validates: Requirements 6.3, 10.4**

**Property 20: Rule categorization**
*For any* prevention rule, it should include both error type and programming concept category fields.
**Validates: Requirements 6.5**

**Property 21: No auto-fix without explanation**
*For any* analysis response, corrected code should not be provided automatically without an accompanying explanation.
**Validates: Requirements 7.1, 7.4**

**Property 22: Explanation prioritization**
*For any* analysis response, the explanation section should appear before any code fix suggestions in the response structure.
**Validates: Requirements 7.2**

**Property 23: Conditional fix provision**
*For any* explicit fix request, the response should include the explanation before providing the code fix.
**Validates: Requirements 7.3**

**Property 24: Language-specific parsing**
*For any* code submission in a supported language, the parser should successfully parse valid code according to that language's syntax rules.
**Validates: Requirements 8.1**

**Property 25: Error type detection**
*For any* code with known syntax, runtime, or logic errors, the analyzer should correctly identify the error type.
**Validates: Requirements 8.2**

**Property 26: Error-location correlation**
*For any* code submission with an error message, the analysis should correlate the error with specific code locations.
**Validates: Requirements 8.3**

**Property 27: Context extraction completeness**
*For any* code analysis, the extracted context should include variable states and execution flow information.
**Validates: Requirements 8.4**

**Property 28: Analysis persistence round-trip**
*For any* completed analysis, storing it and then retrieving it should return an equivalent analysis with all fields intact.
**Validates: Requirements 8.5, 10.1**

**Property 29: Code highlighting application**
*For any* explanation with specified code highlights, the UI should apply highlighting to the specified line numbers.
**Validates: Requirements 9.4**

**Property 30: Session history retrieval**
*For any* user with completed debugging sessions, retrieving their history should return all sessions associated with their account.
**Validates: Requirements 10.2**

**Property 31: Data ownership**
*For any* stored session, retrieving it should only succeed if the requester is the session owner.
**Validates: Requirements 10.3**

**Property 32: Authentication enforcement**
*For any* API request without valid authentication, the system should reject it with an unauthorized error.
**Validates: Requirements 11.4**

**Property 33: JSON response format**
*For any* API response, it should be valid JSON that can be parsed without errors.
**Validates: Requirements 11.5**

**Property 34: Confidence level inclusion**
*For any* analysis where confidence can be determined, the response should include confidence values in the range [0, 1].
**Validates: Requirements 12.3**

**Property 35: Data isolation**
*For any* user, they should not be able to access or retrieve another user's debugging sessions or saved rules.
**Validates: Requirements 14.3, 14.4**

**Property 36: Data deletion**
*For any* session or rule, after deletion, attempting to retrieve it should return a not-found error.
**Validates: Requirements 14.5**

**Property 37: Error handling with user-friendly messages**
*For any* internal system error, the response should include a user-friendly error message rather than exposing internal details.
**Validates: Requirements 15.1**

**Property 38: HTTP status code correctness**
*For any* API error, the response should include an appropriate HTTP status code (4xx for client errors, 5xx for server errors).
**Validates: Requirements 15.2**

**Property 39: Retry logic for transient failures**
*For any* transient failure (network timeout, temporary service unavailability), the system should automatically retry the operation.
**Validates: Requirements 15.3**

## Error Handling

### Error Categories

**Client Errors (4xx):**
- 400 Bad Request: Invalid code format, missing required fields
- 401 Unauthorized: Missing or invalid authentication token
- 403 Forbidden: Attempting to access another user's data
- 404 Not Found: Session or rule does not exist
- 413 Payload Too Large: Code submission exceeds size limit
- 429 Too Many Requests: Rate limit exceeded

**Server Errors (5xx):**
- 500 Internal Server Error: Unexpected system failure
- 502 Bad Gateway: LLM service unavailable
- 503 Service Unavailable: System overloaded, request queued
- 504 Gateway Timeout: Analysis took longer than timeout threshold

### Error Handling Strategies

**Graceful Degradation:**
- If LLM service is unavailable, queue request and notify user
- If intent inference fails, proceed with root cause analysis using error message alone
- If mental model detection has low confidence, focus on technical root cause
- If prevention rule generation fails, still return analysis and explanation

**Retry Logic:**
- Transient network failures: Retry up to 3 times with exponential backoff
- LLM API rate limits: Implement token bucket algorithm for request throttling
- Database connection failures: Retry with circuit breaker pattern

**User Communication:**
- All errors return structured JSON with error code, message, and suggested action
- Internal errors are logged with full stack trace but return sanitized messages to users
- Timeout errors include estimated queue position and wait time

**Validation:**
- Input validation occurs at API Gateway before processing
- Code size limits enforced before parsing (default: 10,000 lines)
- Language detection validates against supported languages list
- Authentication tokens validated on every request

## Testing Strategy

### Dual Testing Approach

The system requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples demonstrating correct behavior
- Edge cases (oversized submissions, low-confidence scenarios, service unavailability)
- Integration points between components
- Error conditions and boundary cases

**Property-Based Tests** focus on:
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained across operations
- Round-trip properties (save/retrieve, serialize/deserialize)

### Property-Based Testing Configuration

**Library Selection:**
- JavaScript/TypeScript: fast-check
- Python: Hypothesis
- Java: jqwik

**Test Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: rootcause-ai, Property {number}: {property_text}**
- Generators for: code strings, error messages, user IDs, session data
- Shrinking enabled to find minimal failing examples

**Example Property Test Structure:**
```typescript
import fc from 'fast-check';

// Feature: rootcause-ai, Property 1: Submission acceptance
test('accepts valid code submissions with or without error messages', () => {
  fc.assert(
    fc.property(
      fc.string(), // code
      fc.option(fc.string()), // optional error message
      fc.constantFrom('javascript', 'python', 'java'), // language
      async (code, errorMessage, language) => {
        const submission = { code, errorMessage, language };
        const response = await submitCode(submission);
        expect(response.sessionId).toBeDefined();
        expect(typeof response.sessionId).toBe('string');
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Test Coverage

**Component-Level Tests:**
- Code Analyzer: Test parsing for each supported language
- Reasoning Engine: Test error classification logic
- Explanation Generator: Test step formatting and structure
- Learning Rule Engine: Test rule generation and categorization
- API Gateway: Test endpoint routing and authentication

**Integration Tests:**
- End-to-end flow from submission to analysis response
- Database persistence and retrieval
- LLM service integration with mock responses
- Authentication and authorization flows

**Edge Case Tests:**
- Empty code submissions
- Extremely large code submissions (size limit testing)
- Malformed code that cannot be parsed
- Low-confidence intent inference scenarios
- Service unavailability and timeout scenarios
- Concurrent request handling

### Test Data Management

**Fixtures:**
- Sample code submissions in multiple languages
- Known error patterns with expected classifications
- Mock LLM responses for consistent testing
- User account data for authentication tests

**Generators:**
- Random code string generator (valid and invalid syntax)
- Error message generator
- Session data generator
- Prevention rule generator

### Continuous Testing

**Pre-commit:**
- Run unit tests for changed components
- Lint and format checks

**CI Pipeline:**
- Full unit test suite
- Property-based tests (100 iterations)
- Integration tests
- Code coverage reporting (target: >80%)

**Staging Environment:**
- End-to-end tests with real LLM service
- Load testing with concurrent users
- Security scanning

## Security Design

### Authentication and Authorization

**Authentication:**
- JWT-based authentication with RS256 signing
- Token expiration: 24 hours
- Refresh token rotation for extended sessions
- API keys for IDE extension integration

**Authorization:**
- Role-based access control (RBAC): free, pro, enterprise
- Session ownership validation on all data access
- Rate limiting per user tier

### Data Protection

**Encryption:**
- TLS 1.3 for all data in transit
- AES-256 encryption for data at rest
- Encrypted database connections
- Secure key management using AWS KMS

**Data Privacy:**
- Code submissions isolated by user account
- No cross-user data access
- Automatic data retention policies (configurable per tier)
- GDPR-compliant data deletion on request

**Input Sanitization:**
- Code submissions sanitized to prevent injection attacks
- Error messages validated and escaped
- User input validated against schemas
- File upload restrictions (code only, no executables)

### Security Monitoring

**Logging:**
- All API requests logged with user ID, timestamp, endpoint
- Failed authentication attempts tracked
- Suspicious activity patterns detected (unusual request volumes, access patterns)
- PII excluded from logs

**Alerting:**
- Failed authentication threshold alerts
- Rate limit violation alerts
- Unusual error rate spikes
- Service health degradation

## Scalability Considerations

### Horizontal Scaling

**Stateless Services:**
- API Gateway: Multiple instances behind load balancer
- Code Analyzer: Worker pool for parallel processing
- Reasoning Engine: Distributed processing with message queue

**Load Balancing:**
- Application Load Balancer (ALB) for API Gateway
- Round-robin distribution for stateless services
- Session affinity not required (stateless design)

### Caching Strategy

**Response Caching:**
- Cache analysis results by code hash + error message hash
- TTL: 24 hours for cached analyses
- Cache invalidation on user feedback updates

**Static Asset Caching:**
- Frontend assets served via CloudFront CDN
- Cache-Control headers for optimal browser caching

### Database Scaling

**Read Replicas:**
- Read-heavy operations (history retrieval) use replicas
- Write operations go to primary database
- Eventual consistency acceptable for history views

**Partitioning:**
- Sessions partitioned by user ID
- Prevention rules partitioned by user ID
- Time-based partitioning for historical data

### Queue Management

**Asynchronous Processing:**
- Code submissions queued for analysis during high load
- Background workers process queue with priority levels
- WebSocket notifications for analysis completion

**Rate Limiting:**
- Token bucket algorithm per user tier
- Free tier: 10 requests/hour
- Pro tier: 100 requests/hour
- Enterprise tier: Unlimited with fair use policy

## Deployment Architecture

### Infrastructure Components

**AWS Services:**
- **Compute**: ECS Fargate for containerized services
- **API**: API Gateway for REST endpoints
- **Storage**: S3 for code submissions, RDS PostgreSQL for structured data
- **Cache**: ElastiCache Redis for response caching
- **Queue**: SQS for asynchronous processing
- **CDN**: CloudFront for frontend delivery
- **Monitoring**: CloudWatch for logs and metrics
- **Secrets**: AWS Secrets Manager for API keys and credentials

### Deployment Pipeline

**Environments:**
- Development: Local Docker Compose setup
- Staging: AWS environment with production-like configuration
- Production: Multi-AZ deployment for high availability

**CI/CD:**
- GitHub Actions for automated testing and deployment
- Docker images built and pushed to ECR
- Blue-green deployment for zero-downtime updates
- Automated rollback on health check failures

### Monitoring and Observability

**Metrics:**
- Request rate, error rate, latency (p50, p95, p99)
- Analysis completion time
- LLM API usage and costs
- Database query performance
- Cache hit rates

**Dashboards:**
- Real-time system health dashboard
- User activity and engagement metrics
- Cost monitoring and optimization
- Error tracking and alerting

**Distributed Tracing:**
- OpenTelemetry instrumentation
- Request tracing across services
- Performance bottleneck identification

## Future Enhancements

### Phase 2 Features

**Interactive Debugging:**
- Allow developers to ask follow-up questions about explanations
- Conversational interface for deeper exploration
- "Why?" button on any explanation step for more detail

**Team Learning:**
- Share prevention rules across team members
- Team-wide error pattern analytics
- Collaborative debugging sessions

**IDE Integration:**
- Real-time analysis as code is written
- Inline explanations in code editor
- Proactive error detection before running code

### Phase 3 Features

**Advanced Analytics:**
- Personal debugging skill progression tracking
- Common mistake patterns identification
- Personalized learning recommendations

**Multi-Language Expansion:**
- Support for 20+ programming languages
- Language-specific mental model libraries
- Cross-language error pattern recognition

**Enterprise Features:**
- Custom LLM fine-tuning on company codebase
- Private deployment options
- Advanced team analytics and reporting
- Integration with existing development tools (Jira, Slack)

### Research Directions

**Improved Mental Model Detection:**
- Fine-tune LLMs specifically for mental model inference
- Build corpus of common programming misconceptions
- Develop better confidence scoring for mental model analysis

**Automated Prevention Rule Application:**
- Suggest code improvements based on saved prevention rules
- Proactive warnings when code matches known error patterns
- Integration with linters and static analysis tools

**Learning Effectiveness Measurement:**
- A/B testing of explanation formats
- Measure long-term skill improvement
- Optimize explanation generation based on user feedback
