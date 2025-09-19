# Technical Architecture
## The Consensus Engine

### 🏗️ System Overview

The Consensus Engine is built as a modern, scalable web application with a microservices architecture that separates concerns between data processing, AI analysis, user interaction, and content management.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                        Frontend Layer                           │
├─────────────────────────────────────────────────────────────────┤
│  React/Next.js App  │  Mobile App  │  Admin Dashboard  │  API   │
│  - User Interface   │  - React Native │  - Analytics   │  - Docs │
│  - Real-time Chat   │  - Offline Sync │  - Management  │  - SDK  │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                          │
├─────────────────────────────────────────────────────────────────┤
│  Load Balancer  │  Rate Limiting  │  Authentication  │  Logging │
│  - Nginx/CloudFlare │  - Redis     │  - JWT/OAuth    │  - ELK   │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Application Layer                          │
├─────────────────────────────────────────────────────────────────┤
│  Discussion Service │  Analysis Service │  Mediation Service    │
│  - Reddit API      │  - LLM Integration │  - Chat Engine        │
│  - Content Parser  │  - Perspective AI  │  - User Profiling     │
│  - Data Storage    │  - Sentiment AI    │  - Progress Tracking  │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                               │
├─────────────────────────────────────────────────────────────────┤
│  PostgreSQL  │  Redis Cache  │  Vector DB  │  File Storage      │
│  - User Data │  - Sessions   │  - Embeddings│  - Media Files     │
│  - Discussions│  - Rate Limits│  - Similarity│  - Logs           │
│  - Analytics │  - Temp Data  │  - Search   │  - Backups         │
└─────────────────────────────────────────────────────────────────┘
                                │
                                ▼
┌─────────────────────────────────────────────────────────────────┐
│                      External Services                          │
├─────────────────────────────────────────────────────────────────┤
│  OpenAI/Claude │  Reddit API  │  Fact Check APIs │  Analytics   │
│  - GPT-4       │  - PRAW      │  - Snopes       │  - PostHog    │
│  - Embeddings  │  - OAuth     │  - PolitiFact   │  - Sentry     │
│  - Moderation  │  - Rate Limit│  - FactCheck.org│  - Mixpanel   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Core Services Architecture

### 1. Discussion Service
**Purpose**: Handles Reddit content extraction, parsing, and initial processing

#### Components
```
Discussion Service
├── Reddit API Client
│   ├── Authentication Manager
│   ├── Rate Limiting Handler
│   └── Content Fetcher
├── Content Parser
│   ├── HTML/Markdown Parser
│   ├── Comment Threading
│   └── Metadata Extractor
├── Data Validator
│   ├── Content Quality Check
│   ├── Spam Detection
│   └── Accessibility Validator
└── Storage Interface
    ├── Discussion Repository
    ├── Comment Repository
    └── Metadata Repository
```

#### Key Responsibilities
- **Content Extraction**: Fetch Reddit discussions via API
- **Data Parsing**: Convert Reddit data to internal format
- **Quality Validation**: Ensure content meets analysis requirements
- **Caching**: Store processed content for reuse
- **Rate Limiting**: Respect Reddit API limits

#### API Endpoints
```
POST /api/discussions/analyze
GET  /api/discussions/{id}
GET  /api/discussions/{id}/comments
POST /api/discussions/{id}/refresh
DELETE /api/discussions/{id}
```

### 2. Analysis Service
**Purpose**: Performs AI-powered analysis of discussions to identify perspectives and common ground

#### Components
```
Analysis Service
├── LLM Integration
│   ├── OpenAI Client
│   ├── Anthropic Client
│   └── Model Selection Logic
├── Perspective Engine
│   ├── Clustering Algorithm
│   ├── Argument Extraction
│   └── Position Mapping
├── Common Ground Detector
│   ├── Value Analysis
│   ├── Goal Alignment
│   └── Synthesis Engine
├── Gap Analysis
│   ├── Information Gap Detection
│   ├── Bias Identification
│   └── Context Enrichment
└── Sentiment Analysis
    ├── Emotion Detection
    ├── Polarization Measurement
    └── Tone Analysis
```

#### Key Responsibilities
- **Perspective Identification**: Use NLP to identify distinct viewpoints
- **Argument Analysis**: Extract and categorize arguments and evidence
- **Common Ground Discovery**: Find shared values and goals
- **Gap Detection**: Identify missing information or biases
- **Sentiment Analysis**: Measure emotional tone and polarization

#### API Endpoints
```
POST /api/analysis/perspectives
POST /api/analysis/common-ground
POST /api/analysis/gaps
POST /api/analysis/sentiment
GET  /api/analysis/{discussion_id}/summary
```

### 3. Mediation Service
**Purpose**: Provides interactive AI mediation and personalized guidance

#### Components
```
Mediation Service
├── User Profiling
│   ├── Position Analysis
│   ├── Sentiment Tracking
│   └── Learning Style Detection
├── Chat Engine
│   ├── Response Generator
│   ├── Context Manager
│   └── Conversation Flow
├── Guidance System
│   ├── Strategy Selection
│   ├── Evidence Presentation
│   └── Progress Tracking
└── Personalization
    ├── Adaptive Responses
    ├── Learning Preferences
    └── Engagement Optimization
```

#### Key Responsibilities
- **User Profiling**: Analyze user's position and engagement style
- **Personalized Guidance**: Provide tailored advice and responses
- **Progress Tracking**: Monitor user's understanding development
- **Evidence Presentation**: Share relevant facts and sources
- **Engagement Optimization**: Adapt approach based on user response

#### API Endpoints
```
POST /api/mediation/start-session
POST /api/mediation/chat
GET  /api/mediation/session/{id}/progress
POST /api/mediation/session/{id}/feedback
GET  /api/mediation/session/{id}/recommendations
```

---

## Data Architecture

### Database Schema

#### Core Tables
```sql
-- Users and Authentication
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    preferences JSONB,
    profile_data JSONB
);

-- Discussions
CREATE TABLE discussions (
    id UUID PRIMARY KEY,
    reddit_url VARCHAR(500) UNIQUE NOT NULL,
    title TEXT NOT NULL,
    subreddit VARCHAR(100),
    analysis_status VARCHAR(50) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW(),
    metadata JSONB,
    analysis_data JSONB
);

-- Comments
CREATE TABLE comments (
    id UUID PRIMARY KEY,
    discussion_id UUID REFERENCES discussions(id),
    reddit_id VARCHAR(50) UNIQUE,
    parent_id UUID REFERENCES comments(id),
    author VARCHAR(100),
    content TEXT NOT NULL,
    score INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT NOW(),
    metadata JSONB
);

-- Perspectives
CREATE TABLE perspectives (
    id UUID PRIMARY KEY,
    discussion_id UUID REFERENCES discussions(id),
    label VARCHAR(200) NOT NULL,
    position VARCHAR(50),
    key_arguments JSONB,
    supporting_evidence JSONB,
    participant_count INTEGER DEFAULT 0,
    sentiment_score DECIMAL(3,2),
    confidence_level DECIMAL(3,2)
);

-- Mediation Sessions
CREATE TABLE mediation_sessions (
    id UUID PRIMARY KEY,
    user_id UUID REFERENCES users(id),
    discussion_id UUID REFERENCES discussions(id),
    initial_position TEXT,
    current_understanding JSONB,
    started_at TIMESTAMP DEFAULT NOW(),
    last_activity TIMESTAMP DEFAULT NOW(),
    status VARCHAR(50) DEFAULT 'active'
);

-- Chat Messages
CREATE TABLE chat_messages (
    id UUID PRIMARY KEY,
    session_id UUID REFERENCES mediation_sessions(id),
    sender_type VARCHAR(20) CHECK (sender_type IN ('user', 'ai')),
    content TEXT NOT NULL,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT NOW()
);
```

#### Indexes and Performance
```sql
-- Performance indexes
CREATE INDEX idx_discussions_reddit_url ON discussions(reddit_url);
CREATE INDEX idx_comments_discussion_id ON comments(discussion_id);
CREATE INDEX idx_comments_parent_id ON comments(parent_id);
CREATE INDEX idx_perspectives_discussion_id ON perspectives(discussion_id);
CREATE INDEX idx_mediation_sessions_user_id ON mediation_sessions(user_id);
CREATE INDEX idx_chat_messages_session_id ON chat_messages(session_id);

-- Full-text search
CREATE INDEX idx_comments_content_fts ON comments USING gin(to_tsvector('english', content));
CREATE INDEX idx_discussions_title_fts ON discussions USING gin(to_tsvector('english', title));
```

### Caching Strategy

#### Redis Cache Structure
```
# Session data
session:{session_id} -> {
    user_id: string,
    discussion_id: string,
    current_state: object,
    last_activity: timestamp
}

# Analysis results
analysis:{discussion_id} -> {
    perspectives: array,
    common_ground: array,
    gaps: array,
    sentiment: object,
    expires_at: timestamp
}

# Rate limiting
rate_limit:{user_id}:{endpoint} -> {
    count: number,
    window_start: timestamp
}

# Temporary data
temp:{key} -> {
    data: object,
    expires_at: timestamp
}
```

---

## Security Architecture

### Authentication & Authorization
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   API Gateway   │    │   Services      │
│   - JWT Storage │◄──►│   - JWT Verify  │◄──►│   - Role Check  │
│   - OAuth Flow  │    │   - Rate Limit  │    │   - Permission  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Security Measures
- **JWT Authentication**: Stateless token-based auth
- **OAuth Integration**: Reddit OAuth for content access
- **Rate Limiting**: Prevent abuse and ensure fair usage
- **Input Validation**: Sanitize all user inputs
- **SQL Injection Prevention**: Parameterized queries
- **XSS Protection**: Content Security Policy headers
- **CORS Configuration**: Restrict cross-origin requests

### Data Privacy
- **Encryption at Rest**: Database encryption for sensitive data
- **Encryption in Transit**: HTTPS/TLS for all communications
- **Data Anonymization**: Remove PII from analysis data
- **GDPR Compliance**: User data export and deletion
- **Audit Logging**: Track all data access and modifications

---

## Scalability & Performance

### Horizontal Scaling
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Load Balancer │    │   App Instances │    │   Database      │
│   - Nginx       │◄──►│   - Auto Scale  │◄──►│   - Read Replicas│
│   - Health Check│    │   - Load Dist.  │    │   - Sharding    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Scaling Strategies
- **Microservices**: Independent scaling of services
- **Database Sharding**: Distribute data across multiple databases
- **Read Replicas**: Separate read and write operations
- **CDN Integration**: Cache static assets globally
- **Queue System**: Async processing for heavy operations

### Performance Optimization
- **Connection Pooling**: Efficient database connections
- **Query Optimization**: Indexed queries and efficient joins
- **Caching Layers**: Redis for frequently accessed data
- **Lazy Loading**: Load data only when needed
- **Compression**: Gzip compression for API responses
- **Image Optimization**: WebP format and responsive images

---

## Monitoring & Observability

### Logging Strategy
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Application   │    │   Log Aggregator│    │   Monitoring    │
│   - Structured  │◄──►│   - ELK Stack   │◄──►│   - Grafana     │
│   - Contextual  │    │   - Fluentd     │    │   - Prometheus  │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Monitoring Components
- **Application Metrics**: Response times, error rates, throughput
- **Infrastructure Metrics**: CPU, memory, disk, network usage
- **Business Metrics**: User engagement, analysis accuracy, satisfaction
- **Error Tracking**: Sentry for exception monitoring
- **Uptime Monitoring**: Health checks and availability tracking

### Alerting System
- **Critical Alerts**: Service downtime, high error rates
- **Warning Alerts**: Performance degradation, resource usage
- **Info Alerts**: Deployment notifications, feature usage
- **Escalation**: Automatic escalation for critical issues

---

## Deployment Architecture

### Environment Strategy
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Development   │    │   Staging       │    │   Production    │
│   - Local Dev   │    │   - Testing     │    │   - Live Users  │
│   - Feature Branches│ │   - Integration │    │   - High Avail. │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

#### Deployment Pipeline
1. **Code Commit**: Git push triggers CI/CD pipeline
2. **Testing**: Automated unit, integration, and E2E tests
3. **Build**: Docker container creation and registry push
4. **Deploy**: Rolling deployment to staging/production
5. **Monitor**: Health checks and performance monitoring
6. **Rollback**: Automatic rollback on failure detection

### Infrastructure as Code
- **Terraform**: Infrastructure provisioning and management
- **Docker**: Containerization for consistent deployments
- **Kubernetes**: Container orchestration and scaling
- **Helm**: Package management for Kubernetes applications

---

This technical architecture provides a robust foundation for building The Consensus Engine with scalability, security, and maintainability as core principles.
