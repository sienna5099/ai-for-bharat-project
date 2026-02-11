# Design Document: Signal, Not Noise

## System Overview

Signal, Not Noise is designed as a simple, modular, and student-focused system. It follows a clear flow where information moves step-by-step from input to output, without unnecessary complexity.

The system focuses on:
- Text-based processing
- Clear filtering of information
- Action-oriented results

## High-Level Process Flow

1. **Student Uploads or Pastes Content**
   - PDF or plain text (notice, scholarship, internship, syllabus, etc.)

2. **Student Profile Input**
   - Academic year
   - Stream
   - Category (if required)

3. **AI Analysis & Processing**
   - Checks relevance of the content for the student
   - Identifies eligibility rules
   - Extracts deadlines and important dates
   - Finds required documents

4. **Filtered Output Generation**
   - Shows only relevant information
   - Removes unnecessary or non-applicable content

5. **Clear Actionable Output**
   - Eligibility result (Yes / No with reason)
   - Deadline countdown
   - Document checklist
   - Step-by-step next actions

## Architecture Design

The system follows a client–server architecture:

### Frontend Layer
**Built using React.js**
- Simple and clean interface for students
- Allows:
  - Uploading or pasting notices
  - Entering student profile details
  - Viewing results in an easy format

### Backend Layer
**Built using Node.js and Express**
- Handles:
  - File uploads and text input
  - API communication
  - Logic for filtering and structuring data

### AI Processing Layer
**Powered by AWS Bedrock (LLM)**
- Responsible for:
  - Understanding unstructured text
  - Checking relevance based on student profile
  - Extracting eligibility, deadlines, and documents
  - Generating clear, student-friendly outputs

### OCR Layer (Optional)
**Uses Amazon Textract**
- Converts scanned PDFs or images into readable text
- Helps handle government PDFs that are not text-based

### Storage Layer
**AWS S3**
- Stores:
  - Uploaded documents
  - Processed content (if required)

### Database Layer
**MySQL / PostgreSQL**
- Stores:
  - Student profiles
  - Saved results
  - Reminder-related data (future enhancement)

### Hosting & Deployment
**AWS Amplify / EC2**
- Ensures:
  - Scalability
  - Reliable access
  - Secure deployment

## Component Architecture

The system follows a modular design with four core components:

1. **Content_Parser**: Extracts structured data from unstructured input
2. **Profile_Matcher**: Determines content relevance based on student profiles
3. **Eligibility_Analysis**: AI-powered relevance determination
4. **Action_Plan**: Generates step-by-step guidance

## Component Design

### 1. Content_Parser (Node.js Backend)

**Purpose**: Extract structured information from unstructured academic content

**Input**: Raw text content (from PDF extraction or direct paste)
**Output**: Structured content object with extracted entities

```javascript
class ContentParser {
    async parseContent(rawContent) {
        /**
         * Extract structured information from raw content
         */
    }
    
    async extractDeadlines(content) {
        /**
         * Identify and extract all date-related information
         */
    }
    
    async extractRequirements(content) {
        /**
         * Extract document and eligibility requirements
         */
    }
    
    async validateContent(content) {
        /**
         * Ensure content contains sufficient information for analysis
         */
    }
}
```

**Key Responsibilities**:
- PDF text extraction using Amazon Textract (for scanned PDFs)
- Deadline identification and standardization
- Document requirement extraction
- Content validation and error handling
- Entity recognition (dates, requirements, contact info)

### 2. Profile_Matcher (Node.js Backend)

**Purpose**: Compare content requirements against student profile attributes

**Input**: ParsedContent + StudentProfile
**Output**: MatchResult with relevance scoring

```javascript
class ProfileMatcher {
    async matchProfile(content, profile) {
        /**
         * Determine content relevance based on student profile
         */
    }
    
    calculateConfidence(matches) {
        /**
         * Generate confidence score for eligibility determination
         */
    }
    
    identifyMissingInfo(content, profile) {
        /**
         * Identify missing profile information needed for analysis
         */
    }
}
```

**Key Responsibilities**:
- Profile attribute matching (year, stream, category)
- Confidence score calculation
- Missing information identification
- Borderline case handling

### 3. Eligibility_Analysis (AWS Bedrock Integration)

**Purpose**: AI-powered determination of content relevance and applicability

**Input**: MatchResult + ParsedContent + StudentProfile
**Output**: EligibilityResult with reasoning

```javascript
class EligibilityAnalysis {
    async analyzeEligibility(matchResult, content, profile) {
        /**
         * Perform AI-powered eligibility analysis using AWS Bedrock
         */
    }
    
    generateReasoning(result) {
        /**
         * Provide clear explanation for eligibility determination
         */
    }
    
    handleUncertainty(result) {
        /**
         * Handle borderline or uncertain cases
         */
    }
}
```

**Key Responsibilities**:
- AWS Bedrock LLM integration for content analysis
- Clear Yes/No decisions with reasoning
- Uncertainty handling and explanation
- Context-aware analysis

### 4. Action_Plan (Node.js Backend)

**Purpose**: Generate prioritized, step-by-step guidance for eligible opportunities

**Input**: EligibilityResult + ParsedContent
**Output**: ActionPlan with sequenced steps

```javascript
class ActionPlan {
    generatePlan(eligibility, content) {
        /**
         * Create prioritized action plan for eligible content
         */
    }
    
    sequenceActions(actions) {
        /**
         * Order actions logically with dependencies
         */
    }
    
    estimateTimeRequirements(actions) {
        /**
         * Provide time estimates for each action
         */
    }
}
```

**Key Responsibilities**:
- Step-by-step guidance generation
- Action prioritization and sequencing
- Time estimation
- Checkpoint and reminder creation

## Data Models

### StudentProfile (MySQL/PostgreSQL)

```javascript
// Database Schema
const StudentProfile = {
    id: 'UUID PRIMARY KEY',
    
    // Core academic information
    academic_year: 'INTEGER', // 1, 2, 3, 4, etc.
    stream: 'VARCHAR(100)', // Engineering, Arts, Commerce, Science, etc.
    specialization: 'VARCHAR(100)', // Computer Science, Mechanical, etc.
    
    // Demographic information
    category: 'VARCHAR(50)', // General, OBC, SC, ST, EWS
    gender: 'VARCHAR(20)',
    state: 'VARCHAR(100)',
    
    // Financial information
    family_income: 'INTEGER',
    income_category: 'VARCHAR(50)', // BPL, APL, etc.
    
    // Academic performance
    current_cgpa: 'DECIMAL(3,2)',
    percentage: 'DECIMAL(5,2)',
    
    // Additional attributes
    extracurricular: 'JSON', // Array of activities
    languages: 'JSON', // Array of languages
    
    // Metadata
    created_at: 'TIMESTAMP',
    updated_at: 'TIMESTAMP'
};
```

### ParsedContent (Temporary Processing Object)

```javascript
class ParsedContent {
    constructor() {
        this.originalText = '';
        this.contentType = ''; // PDF, text, etc.
        
        // Extracted entities
        this.deadlines = [];
        this.requirements = [];
        this.contactInfo = [];
        
        // Structured information
        this.title = '';
        this.description = '';
        this.eligibilityCriteria = [];
        this.applicationProcess = [];
        
        // Metadata
        this.confidenceScore = 0.0;
        this.extractionTimestamp = new Date();
    }
}
```

### Deadline

```javascript
class Deadline {
    constructor() {
        this.date = new Date();
        this.description = '';
        this.deadlineType = ''; // application, document_submission, exam, etc.
        this.urgencyLevel = 0; // 1-5 scale
        this.timeRemaining = 0; // milliseconds
        this.isHardDeadline = true;
    }
}
```

### Requirement

```javascript
class Requirement {
    constructor() {
        this.requirementType = ''; // document, academic, demographic
        this.description = '';
        this.isMandatory = true;
        this.difficultyLevel = ''; // easy, medium, hard
        this.estimatedTime = 0; // minutes to fulfill
        this.conditions = []; // conditional requirements
    }
}
```

### EligibilityResult

```javascript
class EligibilityResult {
    constructor() {
        this.isEligible = false;
        this.confidenceScore = 0.0;
        this.reasoning = '';
        
        // Detailed analysis
        this.matchingCriteria = [];
        this.nonMatchingCriteria = [];
        this.uncertainCriteria = [];
        
        // Recommendations
        this.actionRequired = false;
        this.priorityLevel = 0;
        
        // Metadata
        this.analysisTimestamp = new Date();
    }
}
```

## API Design

### React.js Frontend to Node.js Backend Communication

The system provides a RESTful API optimized for React.js frontend integration:

#### 1. Content Analysis Endpoint

```javascript
// POST /api/analyze
// Content-Type: multipart/form-data (for file uploads) or application/json (for text)

// Request (File Upload)
const formData = new FormData();
formData.append('file', pdfFile);
formData.append('profileId', userProfileId);

// Request (Text Input)
const requestBody = {
    content: "Raw text content...",
    profileId: "user-profile-uuid"
};

// Response
{
    "success": true,
    "data": {
        "eligible": true,
        "confidence": 0.85,
        "reasoning": "You are eligible because...",
        "actionPlan": [
            {
                "step": 1,
                "action": "Gather academic transcripts",
                "estimatedTime": 30,
                "deadline": "2024-01-15"
            }
        ],
        "deadlines": [
            {
                "date": "2024-01-20",
                "description": "Application deadline",
                "daysRemaining": 15,
                "urgencyLevel": 4
            }
        ],
        "requirements": [
            {
                "type": "document",
                "description": "Academic transcripts",
                "mandatory": true,
                "difficulty": "easy"
            }
        ]
    }
}
```

#### 2. Profile Management Endpoint

```javascript
// POST /api/profile
// Content-Type: application/json

// Create/Update Profile
const profileData = {
    academicYear: 3,
    stream: "Engineering",
    specialization: "Computer Science",
    category: "General",
    state: "Karnataka",
    currentCgpa: 8.5
};

// Response
{
    "success": true,
    "data": {
        "profileId": "uuid",
        "message": "Profile saved successfully",
        "missingFields": []
    }
}

// GET /api/profile/:profileId
// Response
{
    "success": true,
    "data": {
        "profile": {
            "academicYear": 3,
            "stream": "Engineering",
            // ... other profile fields
        }
    }
}
```

#### 3. Quick Check Endpoint

```javascript
// GET /api/quick-check?contentHash=abc123&profileId=uuid

// Response
{
    "success": true,
    "data": {
        "eligible": true,
        "confidence": 0.90,
        "summary": "High relevance - immediate action recommended",
        "cached": true
    }
}
```

#### 4. File Upload with OCR Endpoint

```javascript
// POST /api/upload-ocr
// Content-Type: multipart/form-data

// For scanned PDFs or images
const formData = new FormData();
formData.append('file', scannedPdfFile);
formData.append('profileId', userProfileId);

// Response
{
    "success": true,
    "data": {
        "extractedText": "Processed text from OCR...",
        "ocrConfidence": 0.95,
        "processingTime": 3.2,
        "analysisResult": {
            // Same structure as /analyze endpoint
        }
    }
}
```

## Security and Privacy Implementation

### AWS-Based Security Strategy

1. **Data Protection**
   - **AWS S3 Encryption**: Server-side encryption (SSE-S3) for uploaded documents
   - **Database Encryption**: MySQL/PostgreSQL with encryption at rest
   - **In-Transit Encryption**: TLS 1.3 for all API communications
   - **AWS KMS**: Key management for sensitive data encryption

2. **Authentication & Authorization**
   - **JWT Tokens**: Secure session management
   - **AWS Cognito**: User authentication and authorization (optional)
   - **API Gateway**: Rate limiting and request validation
   - **CORS Configuration**: Secure cross-origin requests for React frontend

3. **Data Minimization & Privacy**
   - **Temporary Storage**: Documents processed and deleted immediately after analysis
   - **Profile Data**: Minimal storage with user consent
   - **AWS CloudTrail**: Audit logging for all data access
   - **Data Retention**: Automatic cleanup policies

4. **AWS Security Best Practices**
   - **IAM Roles**: Least privilege access for all services
   - **VPC Configuration**: Secure network isolation
   - **Security Groups**: Restrictive firewall rules
   - **AWS WAF**: Web application firewall protection

### Privacy Compliance

1. **Data Retention Policies**
   - Student profiles: 1 year of inactivity
   - Uploaded content: Immediate deletion after processing
   - Analysis results: 30 days maximum retention
   - Audit logs: 90 days retention

2. **User Rights & Consent**
   - Profile data export in JSON format
   - Complete data deletion on request
   - Clear consent for profile data storage
   - Granular privacy controls in React frontend

3. **Compliance Standards**
   - GDPR compliance for international users
   - Student privacy regulations compliance
   - AWS compliance certifications (SOC 2, ISO 27001)

## AWS Services Integration

### Core AWS Services

1. **AWS Bedrock**
   - **Purpose**: AI/ML processing for content analysis
   - **Models**: Claude, Llama, or other available LLMs
   - **Usage**: Eligibility analysis, reasoning generation, content understanding

2. **Amazon Textract**
   - **Purpose**: OCR for scanned PDFs and images
   - **Features**: Text extraction, form data extraction, table detection
   - **Integration**: Automatic fallback for non-text-based documents

3. **AWS S3**
   - **Purpose**: Temporary document storage during processing
   - **Configuration**: Lifecycle policies for automatic deletion
   - **Security**: Server-side encryption, access logging

4. **AWS RDS (MySQL/PostgreSQL)**
   - **Purpose**: Student profile and results storage
   - **Features**: Automated backups, encryption at rest
   - **Scaling**: Read replicas for performance

5. **AWS Amplify / EC2**
   - **Purpose**: Application hosting and deployment
   - **Features**: Auto-scaling, load balancing, SSL certificates
   - **CI/CD**: Automated deployment pipeline

### Service Architecture Flow

```
React Frontend (AWS Amplify)
    ↓
AWS API Gateway + Lambda (Node.js)
    ↓
┌─────────────────┬─────────────────┬─────────────────┐
│   AWS Bedrock   │  Amazon Textract│     AWS S3      │
│   (AI Analysis) │     (OCR)       │  (File Storage) │
└─────────────────┴─────────────────┴─────────────────┘
    ↓
AWS RDS (MySQL/PostgreSQL)
(Profile & Results Storage)
```

## Correctness Properties

### Property 1: Content Processing Accuracy

**Property**: For any valid input content, the Content_Parser SHALL extract all explicitly stated deadlines and requirements.

**Validation Strategy**:
- Test with known content samples containing various deadline formats
- Verify extraction completeness against manual annotation
- Measure precision and recall for entity extraction

**Property-Based Test**:
```python
@given(content_with_known_deadlines())
def test_deadline_extraction_completeness(content, expected_deadlines):
    parsed = content_parser.parse_content(content)
    extracted_deadlines = parsed.deadlines
    
    # All expected deadlines should be found
    assert len(extracted_deadlines) >= len(expected_deadlines)
    
    # Each expected deadline should match an extracted one
    for expected in expected_deadlines:
        assert any(deadline_matches(expected, extracted) 
                  for extracted in extracted_deadlines)
```

### Property 2: Profile Matching Consistency

**Property**: Given identical content and profile, the Profile_Matcher SHALL always return the same MatchResult.

**Validation Strategy**:
- Deterministic matching algorithms
- Regression testing with fixed test cases
- Consistency checks across multiple runs

**Property-Based Test**:
```python
@given(parsed_content(), student_profile())
def test_profile_matching_determinism(content, profile):
    result1 = profile_matcher.match_profile(content, profile)
    result2 = profile_matcher.match_profile(content, profile)
    
    assert result1.relevance_score == result2.relevance_score
    assert result1.matching_criteria == result2.matching_criteria
```

### Property 3: Eligibility Analysis Reasoning

**Property**: Every eligibility determination SHALL include specific, verifiable reasoning based on profile and content attributes.

**Validation Strategy**:
- Reasoning quality assessment
- Traceability from input to decision
- Human evaluation of explanation clarity

**Property-Based Test**:
```python
@given(eligibility_result())
def test_reasoning_completeness(result):
    reasoning = result.reasoning
    
    # Reasoning should reference specific criteria
    assert len(result.matching_criteria) > 0 or len(result.non_matching_criteria) > 0
    
    # Reasoning should be substantive
    assert len(reasoning.split()) >= 10
    
    # Should explain the decision
    if result.is_eligible:
        assert "eligible" in reasoning.lower()
    else:
        assert any(word in reasoning.lower() 
                  for word in ["not eligible", "ineligible", "does not qualify"])
```

### Property 4: Action Plan Logical Sequencing

**Property**: Generated action plans SHALL sequence dependent actions in logical order (prerequisites before dependent actions).

**Validation Strategy**:
- Dependency graph validation
- Timeline feasibility checks
- User workflow simulation

**Property-Based Test**:
```python
@given(action_plan())
def test_action_plan_sequencing(plan):
    actions = plan.actions
    
    # Document gathering should come before application submission
    doc_actions = [a for a in actions if "document" in a.description.lower()]
    submit_actions = [a for a in actions if "submit" in a.description.lower()]
    
    if doc_actions and submit_actions:
        max_doc_step = max(a.step for a in doc_actions)
        min_submit_step = min(a.step for a in submit_actions)
        assert max_doc_step < min_submit_step
```

### Property 5: Data Privacy Invariants

**Property**: No student profile data SHALL be included in system logs or error messages.

**Validation Strategy**:
- Log content analysis
- Error message sanitization testing
- Data leakage detection

**Property-Based Test**:
```python
@given(student_profile(), system_operation())
def test_privacy_invariant(profile, operation):
    # Simulate system operation that might generate logs
    with log_capture() as logs:
        try:
            operation.execute(profile)
        except Exception as e:
            error_message = str(e)
            
            # Check that sensitive data doesn't appear in logs or errors
            sensitive_fields = [profile.category, profile.state, str(profile.family_income)]
            
            for log_entry in logs:
                for sensitive in sensitive_fields:
                    if sensitive:
                        assert sensitive not in log_entry
            
            for sensitive in sensitive_fields:
                if sensitive:
                    assert sensitive not in error_message
```

## Property-Based Testing Strategy

### AI Analysis Accuracy Testing

Given the AI-powered nature of the system, property-based testing focuses on:

1. **Consistency Properties**
   - Same input should produce consistent outputs
   - Similar profiles should get similar results
   - Content variations should not drastically change eligibility

2. **Boundary Testing**
   - Edge cases in profile attributes
   - Minimal vs. comprehensive content
   - Borderline eligibility scenarios

3. **Robustness Properties**
   - Graceful handling of malformed input
   - Performance under content size variations
   - Error recovery and user guidance

### Test Data Generation Strategy

```python
# Generate realistic student profiles
@composite
def student_profile(draw):
    return StudentProfile(
        academic_year=draw(integers(min_value=1, max_value=4)),
        stream=draw(sampled_from(["Engineering", "Arts", "Commerce", "Science"])),
        category=draw(sampled_from(["General", "OBC", "SC", "ST", "EWS"])),
        state=draw(sampled_from(INDIAN_STATES)),
        current_cgpa=draw(floats(min_value=0.0, max_value=10.0))
    )

# Generate content with known properties
@composite
def content_with_deadlines(draw):
    num_deadlines = draw(integers(min_value=1, max_value=5))
    deadlines = [generate_deadline_text() for _ in range(num_deadlines)]
    
    content = draw(text(min_size=100, max_size=2000))
    for deadline in deadlines:
        content += f"\n{deadline}"
    
    return content, deadlines
```

### Performance Properties

1. **Response Time**: Analysis should complete within 30 seconds for typical content
2. **Memory Usage**: System should handle content up to 50KB without memory issues
3. **Concurrent Users**: Support at least 100 concurrent analysis requests

## Implementation Considerations

### Technology Stack

**Frontend**
- **React.js**: Modern, component-based UI framework
- **Material-UI or Tailwind CSS**: Clean, responsive design
- **Axios**: HTTP client for API communication
- **React Router**: Client-side routing
- **React Hook Form**: Form handling and validation

**Backend**
- **Node.js**: JavaScript runtime for server-side development
- **Express.js**: Web framework for API development
- **Multer**: File upload handling
- **JWT**: Authentication and session management
- **Joi**: Input validation and sanitization

**AI/ML Services**
- **AWS Bedrock**: LLM integration for content analysis
- **Amazon Textract**: OCR for scanned documents
- **Natural Language Processing**: Date extraction, entity recognition

**Database**
- **MySQL or PostgreSQL**: Relational database for structured data
- **Sequelize or Prisma**: ORM for database operations
- **Connection Pooling**: Efficient database connections

**Cloud Infrastructure**
- **AWS Amplify**: Frontend hosting and deployment
- **AWS EC2 or Lambda**: Backend hosting
- **AWS S3**: File storage with lifecycle policies
- **AWS RDS**: Managed database service
- **AWS API Gateway**: API management and rate limiting

### Deployment Architecture

**Development Environment**
- Local React development server
- Local Node.js server with hot reload
- Local MySQL/PostgreSQL database
- AWS services integration for testing

**Production Environment**
- **Frontend**: AWS Amplify with CDN distribution
- **Backend**: AWS EC2 with auto-scaling or AWS Lambda
- **Database**: AWS RDS with Multi-AZ deployment
- **Load Balancing**: AWS Application Load Balancer
- **Monitoring**: AWS CloudWatch for metrics and logging

### Error Handling Strategy

1. **Frontend Error Handling**
   - User-friendly error messages in React components
   - Loading states and progress indicators
   - Graceful fallbacks for network failures
   - Form validation with clear feedback

2. **Backend Error Handling**
   - Structured error responses with HTTP status codes
   - Input validation with detailed error messages
   - AWS service error handling and retries
   - Comprehensive logging for debugging

3. **AI Service Error Handling**
   - Fallback mechanisms when AWS Bedrock is unavailable
   - Timeout handling for long-running AI operations
   - Partial analysis when full analysis fails
   - Clear communication of AI limitations to users

### Performance Optimization

1. **Frontend Optimization**
   - Code splitting and lazy loading in React
   - Image optimization and compression
   - Caching strategies for API responses
   - Progressive Web App (PWA) features

2. **Backend Optimization**
   - Database query optimization and indexing
   - Caching with Redis for frequently accessed data
   - Async processing for file uploads and AI analysis
   - Connection pooling for database and external services

3. **AWS Service Optimization**
   - S3 lifecycle policies for cost optimization
   - CloudFront CDN for global content delivery
   - Auto-scaling policies based on demand
   - Reserved instances for predictable workloads

This design provides a robust, scalable foundation for the Signal, Not Noise system using modern web technologies and AWS cloud services, focusing on simplicity, security, and user experience.