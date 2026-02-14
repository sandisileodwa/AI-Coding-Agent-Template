# Convertly - Sales Intelligence Platform PRD

**Product Requirements Document**

> Intelligence To Analyze Sales Conversations

---

## **Table of Contents**
1. [Overview](#1-overview)
2. [Features](#2-features)
3. [Specifications](#3-specifications)
4. [System Architecture](#4-system-architecture)
5. [Boilerplate Structure](#5-boilerplate-structure)
6. [Tech Stack](#6-tech-stack)
7. [README Template](#7-readme-template)
8. [Environment Variables](#8-environment-variables)
9. [Cursor Rules](#9-cursor-rules)
10. [Implementation Roadmap](#10-implementation-roadmap)

---

## **1. Overview**

### **1.1 Product Vision**
A sales intelligence platform that uses AI to analyze sales conversations (calls, emails, meetings), providing actionable insights to improve sales performance, forecast accuracy, and team coaching.

### **1.2 Target Users**
- **Sales Representatives**: Front-line sellers who need conversation insights and coaching
- **Sales Managers and Directors**: Leaders who need team performance visibility and forecasting
- **Sales Enablement Teams**: Teams focused on training and improving sales effectiveness
- **Revenue Operations**: Teams managing sales processes and technology
- **Customer Success Teams**: Post-sales teams managing customer relationships

### **1.3 Core Value Proposition**
- **Automatic recording and transcription** of sales conversations
- **AI-powered conversation analysis** and insights
- **Deal intelligence** and forecasting
- **Conversation coaching** and skill development

### **1.4 Lead Generation & Marketing**
- **Lead Generation**: 
  - Chrome Extension for web capture
  - Cold Email campaigns
  - N8n AI Agents for automation
- **Marketing Strategy**: 
  - Affiliate Networks
  - Revenue Per Sale tracking
  - Offervault.com integration

---

## **2. Features**

### **2.1 Core Features**

#### **2.1.1 Conversation Intelligence**
- **Automatic call recording** (Zoom, Teams, Webex, Phone)
- **Email thread capture** (Gmail, Outlook integration)
- **Meeting recording** (calendar integrations)
- **Real-time transcription** with speaker diarization
- **Conversation search and playback**

#### **2.1.2 AI Analytics & Insights**
- **Talk-to-listen ratio analysis**: Measure conversation balance
- **Keyword and topic tracking**: Identify key discussion points
- **Competitor mention detection**: Track competitive intelligence
- **Sentiment analysis per speaker**: Understand emotional tone
- **Question type categorization**: Analyze question patterns
- **"Magic moments" detection**: Identify key moments in conversations

#### **2.1.3 Deal Intelligence**
- **Deal stage tracking** with conversation context
- **Risk factor identification**: Early warning signals
- **Forecast accuracy scoring**: Improve pipeline predictability
- **Next-step recommendations**: AI-driven action items
- **Stakeholder engagement tracking**: Map decision-maker involvement

#### **2.1.4 Coaching & Training**
- **Conversation scoring** against best practices
- **Personalized coaching recommendations**
- **Team performance benchmarking**
- **Playbook compliance tracking**
- **Skill gap analysis**

#### **2.1.5 Integration Hub**
- **CRM integration** (Salesforce, HubSpot, etc.)
- **Calendar integration** (Google, Outlook)
- **Communication platform integration**
- **Slack/Teams notifications**
- **API for custom integrations**

### **2.2 Advanced Features**
- **Real-time conversation coaching** (whisper mode)
- **Custom topic models**
- **Competitive intelligence dashboard**
- **Market intelligence aggregation**
- **Automated note-taking and CRM updates**
- **Custom alerting and notifications**

---

## **3. Specifications**

### **3.1 Functional Requirements**

#### **FR-01: Call Recording**
- Record calls from integrated platforms
- Store recordings with metadata (date, participants, duration)
- Automatic transcription within 5 minutes
- Secure storage with encryption at rest and in transit

#### **FR-02: Transcription Engine**
- Support 50+ languages
- Speaker diarization accuracy >95%
- Timestamp synchronization
- Custom vocabulary support for industry terms

#### **FR-03: AI Analysis Pipeline**
- Process conversations within 10 minutes
- Generate 15+ conversation metrics
- Customizable analysis rules
- Historical trend analysis

#### **FR-04: Dashboard & Reporting**
- Real-time analytics dashboard
- Custom report builder
- Export functionality (CSV, PDF)
- Scheduled report delivery

### **3.2 Non-Functional Requirements**

#### **Performance Requirements**
- **99.9% uptime SLA**
- **< 2 seconds page load time**
- Support **10,000+ concurrent users**
- Transcription latency < 5 minutes
- Analytics processing < 10 minutes

#### **Security & Compliance**
- **GDPR compliant** (data privacy regulations)
- **CCPA compliant** (California consumer privacy)
- **SOC2 certified** (security, availability, confidentiality)
- End-to-end encryption for recordings
- Role-based access control (RBAC)
- Audit logging for all data access

#### **Data Retention**
- 30-day data processing SLA
- Configurable retention policies
- GDPR right-to-be-forgotten support

---

## **4. System Architecture**

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Applications                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Web App  │ │ Mobile   │ │ Browser  │ │ Slack/   │       │
│  │ (React)  │ │ (React   │ │ Extension│ │ Teams    │       │
│  │          │ │ Native)  │ │          │ │ Apps     │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
└───────────────────────────────────┬─────────────────────────┘
                                    │ HTTPS/WebSocket
┌───────────────────────────────────▼─────────────────────────┐
│                     API Gateway                              │
│                 (Authentication, Routing)                    │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  Microservices Layer                         │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ Auth     │ │Recording │ │Transcribe│ │Analytics │       │
│  │ Service  │ │ Service  │ │ Service  │ │ Service  │       │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│                                                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │ CRM      │ │Coaching  │ │Reporting │ │Notification│     │
│  │ Sync     │ │ Service  │ │ Service  │ │ Service   │     │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  Data Layer & Infrastructure                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                    │
│  │PostgreSQL│ │  Redis   │ │  Kafka   │                    │
│  │(Primary) │ │(Cache/   │ │(Message  │                    │
│  │          │ │  Queue)  │ │  Queue)  │                    │
│  └──────────┘ └──────────┘ └──────────┘                    │
│                                                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                    │
│  │   S3     │ │Elastic   │ │  ML      │                    │
│  │(Storage) │ │Search    │ │ Serving  │                    │
│  │          │ │          │ │(TF/Sage) │                    │
│  └──────────┘ └──────────┘ └──────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

### **4.1 Key Components**

#### **4.1.1 Recording Service**
- Handles call/webinar recording
- Integrates with communication platforms (Zoom, Teams, etc.)
- Stores raw audio/video in S3
- Publishes events to Kafka for processing

#### **4.1.2 Transcription Service**
- Uses Whisper/Google Speech-to-Text for transcription
- Speaker diarization using PyAnnote
- Post-processing and normalization
- Stores transcripts in PostgreSQL

#### **4.1.3 AI Analytics Service**
- NLP models for conversation analysis
- Custom ML models for deal scoring
- Real-time and batch processing
- Model versioning and A/B testing

#### **4.1.4 WebSocket Service**
- Real-time updates for call recording status
- Live transcription streaming
- Notification delivery
- Collaborative features

---

## **5. Boilerplate Structure**

```
convertly/
├── backend/
│   ├── services/
│   │   ├── auth-service/
│   │   │   ├── src/
│   │   │   │   ├── controllers/
│   │   │   │   ├── models/
│   │   │   │   ├── routes/
│   │   │   │   ├── middleware/
│   │   │   │   └── utils/
│   │   │   ├── package.json
│   │   │   └── Dockerfile
│   │   ├── recording-service/
│   │   ├── transcription-service/
│   │   ├── analytics-service/
│   │   └── notification-service/
│   ├── shared/
│   │   ├── lib/
│   │   ├── types/
│   │   └── utils/
│   └── docker-compose.yml
├── frontend/
│   ├── web-app/
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── pages/
│   │   │   ├── hooks/
│   │   │   ├── store/
│   │   │   ├── services/
│   │   │   └── utils/
│   │   ├── public/
│   │   └── package.json
│   ├── browser-extension/
│   └── mobile/
├── ml/
│   ├── models/
│   │   ├── transcription/
│   │   ├── sentiment/
│   │   ├── topic-modeling/
│   │   └── coaching/
│   ├── training/
│   └── inference/
├── infrastructure/
│   ├── terraform/
│   ├── kubernetes/
│   └── monitoring/
├── docs/
│   ├── api/
│   ├── architecture/
│   └── deployment/
└── scripts/
    ├── deployment/
    └── data-processing/
```

---

## **6. Tech Stack**

### **6.1 Backend**
- **Languages**: Node.js (TypeScript), Python 3.10+
- **Framework**: NestJS for microservices, FastAPI for ML services
- **API**: GraphQL (primary), REST (integrations)
- **Authentication**: Auth0/Cognito, JWT, OAuth 2.0
- **Message Queue**: Apache Kafka
- **Caching**: Redis
- **Search**: Elasticsearch
- **Storage**: AWS S3, PostgreSQL
- **Real-time**: Socket.io, WebSockets

### **6.2 Frontend**
- **Web**: React 18, TypeScript, Vite
- **State Management**: Redux Toolkit, React Query
- **UI Library**: Material-UI, Tailwind CSS
- **Charts**: D3.js, Recharts
- **Mobile**: React Native
- **Browser Extension**: Chrome Extension API

### **6.3 ML/AI**
- **Transcription**: OpenAI Whisper, Google Speech-to-Text
- **NLP**: spaCy, Hugging Face Transformers
- **Speaker Diarization**: PyAnnote
- **MLOps**: MLflow, Kubeflow
- **Vector DB**: Pinecone/Weaviate for embeddings
- **Orchestration**: Apache Airflow

### **6.4 Infrastructure**
- **Cloud**: AWS (EC2, EKS, RDS, S3)
- **Container**: Docker, Kubernetes
- **CI/CD**: GitHub Actions, ArgoCD
- **Monitoring**: Prometheus, Grafana, ELK Stack
- **Logging**: CloudWatch, Datadog
- **Testing**: Jest, Cypress, Pytest

---

## **7. README Template**

```markdown
# Convertly - Sales Intelligence Platform

**Intelligence To Analyze Sales Conversations**

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- Python 3.10+
- Docker & Docker Compose
- PostgreSQL 14+
- Redis

### Development Setup

1. **Clone Repository**
```bash
git clone https://github.com/your-org/convertly.git
cd convertly
```

2. **Environment Setup**
```bash
cp .env.example .env
# Update environment variables
```

3. **Start Services**
```bash
docker-compose up -d
```

4. **Install Dependencies**
```bash
# Backend
cd backend && npm run setup

# Frontend
cd frontend/web-app && npm install

# ML Services
cd ml && pip install -r requirements.txt
```

5. **Run Development Servers**
```bash
# Backend services
npm run dev:services

# Frontend
cd frontend/web-app && npm run dev

# ML pipeline
cd ml && python run_pipeline.py
```

## 📁 Project Structure

See [Project Structure](#5-boilerplate-structure) in the PRD.

## 🔧 Configuration

See [Configuration Guide](./docs/configuration.md)

## 🧪 Testing

```bash
# Run all tests
npm test

# Run specific test suites
npm run test:unit
npm run test:integration
npm run test:e2e
```

## 🐳 Docker Deployment

```bash
# Build all images
docker-compose build

# Deploy to production
docker-compose -f docker-compose.prod.yml up -d
```

## 📚 Documentation

- [API Documentation](./docs/api/README.md)
- [Architecture Decisions](./docs/architecture/decisions.md)
- [Deployment Guide](./docs/deployment/README.md)

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md)

## 📄 License

Proprietary - All rights reserved
```

---

## **8. Environment Variables**

### **8.1 .env.example**

```env
# ============================================
# DATABASE CONFIGURATION
# ============================================
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=convertly
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_password

REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# ============================================
# AWS CONFIGURATION
# ============================================
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_REGION=us-east-1
S3_BUCKET_NAME=convertly-recordings
S3_TRANSCRIPTS_BUCKET=convertly-transcripts

# ============================================
# AUTHENTICATION & SECURITY
# ============================================
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRY=24h
ENCRYPTION_KEY=your_encryption_key

# OAuth Providers
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
MICROSOFT_CLIENT_ID=your_ms_client_id
MICROSOFT_CLIENT_SECRET=your_ms_client_secret

# ============================================
# THIRD-PARTY API KEYS
# ============================================
OPENAI_API_KEY=sk-your-openai-key
GOOGLE_SPEECH_API_KEY=your_google_speech_key
SALESFORCE_CLIENT_ID=your_sf_client_id
SALESFORCE_CLIENT_SECRET=your_sf_secret
ZOOM_CLIENT_ID=your_zoom_client_id
ZOOM_CLIENT_SECRET=your_zoom_secret

# ============================================
# SERVICE CONFIGURATION
# ============================================
TRANSCRIPTION_SERVICE_URL=http://localhost:3002
ANALYTICS_SERVICE_URL=http://localhost:3003
WEBSOCKET_SERVICE_URL=ws://localhost:3004

# ============================================
# FEATURE FLAGS
# ============================================
ENABLE_REAL_TIME_TRANSCRIPTION=true
ENABLE_AI_COACHING=true
ENABLE_CRM_SYNC=true
ENABLE_EMAIL_CAPTURE=true

# ============================================
# ML MODEL CONFIGURATION
# ============================================
ML_MODEL_VERSION=v1.2.0
SENTIMENT_MODEL_PATH=./ml/models/sentiment/v1
TOPIC_MODEL_PATH=./ml/models/topic/v1
COACHING_MODEL_PATH=./ml/models/coaching/v1

# ============================================
# MONITORING & ANALYTICS
# ============================================
SENTRY_DSN=your_sentry_dsn
DATADOG_API_KEY=your_datadog_key
MIXPANEL_TOKEN=your_mixpanel_token

# ============================================
# APPLICATION SETTINGS
# ============================================
NODE_ENV=development
PORT=3000
CORS_ORIGIN=http://localhost:3000
LOG_LEVEL=info
MAX_FILE_SIZE=100mb
SESSION_SECRET=your_session_secret
```

---

## **9. Cursor Rules**

### **9.1 .cursorrules**

```yaml
version: 1
rules:
  # Code Style & Quality
  - pattern: "**/*.{ts,tsx,js,jsx}"
    rules:
      - use_typescript_strict: true
      - prefer_async_await: true
      - no_console_in_production: true
      - import_order: ["react", "third-party", "local", "styles"]
      - max_function_length: 50
      - max_file_length: 500

  # React Specific
  - pattern: "**/*.{tsx,jsx}"
    rules:
      - use_functional_components: true
      - use_hooks: true
      - prop_types_required: true
      - no_inline_styles: true
      - component_naming: PascalCase
      - hook_naming: use[A-Z][a-zA-Z]*

  # Backend Services
  - pattern: "backend/services/**/*.ts"
    rules:
      - service_naming: *Service
      - dependency_injection: true
      - error_handling_middleware: true
      - input_validation_required: true
      - api_versioning: v1

  # Database Operations
  - pattern: "**/models/**/*.ts"
    rules:
      - use_orm: typeorm
      - migrations_required: true
      - index_important_fields: true
      - soft_deletes: true
      - audit_trail: true

  # API Design
  - pattern: "**/controllers/**/*.ts"
    rules:
      - restful_endpoints: true
      - rate_limiting: true
      - authentication_required: true
      - request_validation: true
      - response_formatting: true

  # ML Pipeline
  - pattern: "ml/**/*.py"
    rules:
      - type_hints_required: true
      - docstrings_required: true
      - model_versioning: true
      - experiment_tracking: true
      - test_coverage: 90

  # Security Rules
  - pattern: "**/*"
    rules:
      - no_hardcoded_secrets: true
      - sql_injection_prevention: true
      - xss_protection: true
      - csrf_protection: true
      - https_required: true

  # Testing
  - pattern: "**/*.test.{ts,tsx,js,jsx}"
    rules:
      - test_coverage: 80
      - mock_external_services: true
      - integration_tests_required: true
      - snapshot_testing: true

  # Performance
  - pattern: "**/*"
    rules:
      - lazy_loading: true
      - code_splitting: true
      - cache_heavy_operations: true
      - database_indexing: true
      - pagination_required: true

  # Documentation
  - pattern: "**/*.{ts,tsx,js,jsx,py}"
    rules:
      - jsdoc_comments: true
      - readme_per_module: true
      - api_documentation: true
      - changelog_updates: true

  # Git & Collaboration
  - pattern: "**/*"
    rules:
      - meaningful_commits: true
      - branch_naming: true
      - pull_request_templates: true
      - code_review_required: true
      - conflict_resolution: true

# Custom Instructions for AI Assistant
instructions:
  - "Always suggest TypeScript types for new code"
  - "Prefer functional components with hooks over class components"
  - "Implement proper error handling and logging"
  - "Follow microservices architecture patterns"
  - "Suggest security best practices"
  - "Consider scalability and performance implications"
  - "Maintain consistency with existing code patterns"
  - "Provide explanations for complex implementations"
  - "Suggest testing strategies"
  - "Consider internationalization and accessibility"
```

---

## **10. Implementation Roadmap**

### **Phase 1: MVP (3-4 months)**
**Goal**: Launch minimum viable product with core functionality

**Deliverables**:
1. Basic recording and transcription
   - Zoom integration
   - Automatic transcription
2. Simple dashboard with conversation playback
   - Basic UI for viewing conversations
   - Playback controls
3. CRM integration (Salesforce)
   - Sync conversations with CRM records
4. Basic analytics
   - Talk time metrics
   - Sentiment analysis

**Success Metrics**:
- 100 early adopter users
- 90% transcription accuracy
- 95% uptime

---

### **Phase 2: Core Platform (4-6 months)**
**Goal**: Build out full feature set for sales teams

**Deliverables**:
1. Advanced AI analytics
   - Keyword tracking
   - Competitor mentions
   - Magic moments detection
2. Coaching features
   - Performance scoring
   - Personalized recommendations
3. Deal intelligence
   - Risk factor identification
   - Forecast scoring
4. Team benchmarking
   - Performance comparisons
   - Leaderboards

**Success Metrics**:
- 1,000+ active users
- 20% improvement in sales metrics
- 85% user satisfaction

---

### **Phase 3: Scale & Enterprise (6-12 months)**
**Goal**: Enterprise readiness and market expansion

**Deliverables**:
1. Enterprise features
   - SSO (SAML, OIDC)
   - Advanced compliance (SOC2, GDPR)
   - Role-based permissions
2. Advanced integrations
   - HubSpot, Pipedrive
   - Multiple communication platforms
3. Custom AI models
   - Industry-specific models
   - Custom playbooks
4. Marketplace/API ecosystem
   - Public API
   - Third-party integrations

**Success Metrics**:
- 10+ enterprise clients
- 10,000+ active users
- 99.9% uptime SLA

---

### **Phase 4: Innovation (12+ months)**
**Goal**: Market leadership through innovation

**Deliverables**:
1. Predictive analytics
   - Win/loss prediction
   - Revenue forecasting
2. Real-time coaching
   - Live conversation assistance
   - Whisper mode
3. Market intelligence
   - Competitive trends
   - Market insights
4. Advanced automation
   - Automated CRM updates
   - Smart notifications

**Success Metrics**:
- Market leader in sales intelligence
- 50,000+ active users
- $50M+ ARR

---

## **11. Success Metrics**

### **11.1 Product Metrics**
- **Transcription Accuracy**: >95%
- **Processing Time**: <5 minutes
- **Uptime**: 99.9%
- **Page Load Time**: <2 seconds

### **11.2 Business Metrics**
- **User Acquisition**: Month-over-month growth
- **Revenue Per Sale**: Track affiliate performance
- **Customer Retention**: >90% annual retention
- **Net Promoter Score (NPS)**: >50

### **11.3 User Engagement Metrics**
- **Daily Active Users (DAU)**
- **Conversations Analyzed Per User**
- **Feature Adoption Rate**
- **Time to Value**: <7 days

---

## **12. Risk & Mitigation**

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Transcription accuracy issues | High | Medium | Use multiple AI providers, continuous model improvement |
| Data privacy concerns | High | Low | SOC2 compliance, end-to-end encryption, GDPR adherence |
| Integration complexity | Medium | High | Modular architecture, dedicated integration team |
| Scalability challenges | High | Medium | Cloud-native design, horizontal scaling, performance testing |
| Market competition | Medium | High | Focus on differentiation, rapid innovation, customer success |

---

## **Appendix A: Competitive Analysis**

### **Primary Competitors**
- **Gong.io**: Market leader, comprehensive platform
- **Chorus.ai**: Strong analytics, ZoomInfo acquisition
- **Clari Copilot**: Revenue platform integration
- **Outreach.io**: Sales engagement focus

### **Differentiation Strategy**
- **Superior AI accuracy** through multi-model approach
- **Better pricing** for SMB market
- **Faster time to value** with easy setup
- **Unique features**: Real-time coaching, custom models
- **Developer-friendly API** for extensibility

---

## **Appendix B: Glossary**

- **Speaker Diarization**: The process of identifying "who spoke when" in an audio recording
- **Talk-to-Listen Ratio**: Ratio of time spent talking vs. listening in a conversation
- **Magic Moments**: Key turning points or important moments in sales conversations
- **Forecast Accuracy**: How closely sales predictions match actual outcomes
- **Playbook**: Set of best practices and guidelines for sales conversations
- **Deal Velocity**: Speed at which deals move through the sales pipeline
- **Stakeholder Mapping**: Identifying and tracking key decision-makers

---

**Document Version**: 1.0  
**Last Updated**: February 14, 2026  
**Owner**: Product Team  
**Status**: Draft
