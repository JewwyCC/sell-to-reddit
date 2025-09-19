# API Specifications
## The Consensus Engine

### 🌐 API Overview

The Consensus Engine API provides RESTful endpoints for discussion analysis, perspective mapping, and interactive mediation. All endpoints return JSON responses and follow consistent error handling patterns.

**Base URL**: `https://api.consensusengine.ai/v1`
**Authentication**: Bearer Token (JWT)
**Rate Limiting**: 1000 requests/hour per user

---

## Authentication

### POST /auth/login
Authenticate user and receive JWT token.

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "securepassword"
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": {
      "id": "uuid",
      "email": "user@example.com",
      "username": "username",
      "created_at": "2024-01-01T00:00:00Z"
    }
  }
}
```

### POST /auth/register
Register new user account.

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "securepassword",
  "username": "username"
}
```

### POST /auth/reddit-oauth
Authenticate with Reddit OAuth for enhanced access.

**Request Body**:
```json
{
  "reddit_code": "oauth_code_from_reddit",
  "state": "csrf_state"
}
```

---

## Discussion Management

### POST /discussions/analyze
Submit a Reddit discussion URL for analysis.

**Request Body**:
```json
{
  "reddit_url": "https://reddit.com/r/politics/comments/abc123/...",
  "analysis_options": {
    "include_sentiment": true,
    "include_common_ground": true,
    "include_gap_analysis": true,
    "max_comments": 1000
  }
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "discussion_id": "uuid",
    "status": "processing",
    "estimated_completion": "2024-01-01T00:05:00Z",
    "webhook_url": "https://api.consensusengine.ai/v1/webhooks/discussion/{id}"
  }
}
```

### GET /discussions/{id}
Retrieve discussion details and analysis results.

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "reddit_url": "https://reddit.com/r/politics/comments/abc123/...",
    "title": "Discussion Title",
    "subreddit": "politics",
    "status": "completed",
    "created_at": "2024-01-01T00:00:00Z",
    "analysis": {
      "perspectives": [...],
      "common_ground": [...],
      "gaps": [...],
      "sentiment": {...}
    },
    "metadata": {
      "total_comments": 150,
      "unique_participants": 45,
      "discussion_duration": "2 days",
      "engagement_level": "high"
    }
  }
}
```

### GET /discussions/{id}/comments
Retrieve comments for a discussion with pagination.

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 50, max: 100)
- `sort`: Sort order (`score`, `date`, `relevance`)

**Response**:
```json
{
  "success": true,
  "data": {
    "comments": [
      {
        "id": "uuid",
        "reddit_id": "abc123",
        "parent_id": "uuid",
        "author": "username",
        "content": "Comment text...",
        "score": 25,
        "created_at": "2024-01-01T00:00:00Z",
        "perspective_id": "uuid",
        "sentiment": {
          "score": 0.7,
          "label": "positive"
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 50,
      "total": 150,
      "pages": 3
    }
  }
}
```

---

## Analysis Results

### GET /analysis/{discussion_id}/perspectives
Retrieve identified perspectives from discussion analysis.

**Response**:
```json
{
  "success": true,
  "data": {
    "perspectives": [
      {
        "id": "uuid",
        "label": "Pro-Environmental Regulation",
        "position": "left",
        "key_arguments": [
          "Climate change requires immediate action",
          "Government regulation is necessary for market failures"
        ],
        "supporting_evidence": [
          "IPCC report findings",
          "Economic studies on carbon pricing"
        ],
        "participant_count": 23,
        "sentiment_score": 0.6,
        "confidence_level": 0.85,
        "representative_comments": ["uuid1", "uuid2"]
      }
    ],
    "summary": {
      "total_perspectives": 3,
      "dominant_perspective": "uuid",
      "polarization_level": 0.7
    }
  }
}
```

### GET /analysis/{discussion_id}/common-ground
Retrieve identified common ground between perspectives.

**Response**:
```json
{
  "success": true,
  "data": {
    "common_ground": [
      {
        "id": "uuid",
        "area": "Environmental Protection",
        "description": "Both sides agree that environmental protection is important",
        "supporting_evidence": [
          "Shared concern about air quality",
          "Agreement on renewable energy benefits"
        ],
        "perspective_overlap": ["uuid1", "uuid2"],
        "confidence_level": 0.9
      }
    ],
    "synthesis_opportunities": [
      {
        "description": "Market-based solutions could bridge regulatory approaches",
        "potential_compromise": "Carbon tax with industry flexibility"
      }
    ]
  }
}
```

### GET /analysis/{discussion_id}/gaps
Retrieve identified information gaps and biases.

**Response**:
```json
{
  "success": true,
  "data": {
    "information_gaps": [
      {
        "id": "uuid",
        "type": "missing_context",
        "description": "Historical context of similar regulations not discussed",
        "suggested_resources": [
          "EPA historical data",
          "Academic studies on regulation effectiveness"
        ],
        "impact_level": "high"
      }
    ],
    "bias_indicators": [
      {
        "type": "confirmation_bias",
        "description": "Limited engagement with opposing evidence",
        "affected_perspectives": ["uuid1"],
        "severity": "medium"
      }
    ],
    "unacknowledged_evidence": [
      {
        "evidence": "International examples of successful carbon pricing",
        "relevance": "high",
        "sources": ["OECD report", "World Bank study"]
      }
    ]
  }
}
```

---

## Mediation System

### POST /mediation/sessions
Start a new mediation session for a discussion.

**Request Body**:
```json
{
  "discussion_id": "uuid",
  "initial_position": "I believe environmental regulation is necessary",
  "learning_preferences": {
    "style": "evidence_based",
    "pace": "moderate",
    "depth": "detailed"
  }
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "user_profile": {
      "current_stance": "pro_regulation",
      "confidence_level": 0.8,
      "emotional_state": "curious",
      "knowledge_level": "intermediate"
    },
    "recommended_approach": "evidence_presentation",
    "estimated_duration": "15-20 minutes"
  }
}
```

### POST /mediation/sessions/{id}/chat
Send a message in a mediation session.

**Request Body**:
```json
{
  "message": "I'm interested in learning about market-based solutions",
  "context": {
    "current_understanding": "basic",
    "engagement_level": "high"
  }
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "response": "Great question! Market-based solutions like carbon pricing can be very effective...",
    "evidence": [
      {
        "title": "Carbon Pricing Effectiveness Study",
        "source": "World Bank",
        "url": "https://example.com/study",
        "relevance": "high"
      }
    ],
    "suggested_questions": [
      "How do carbon taxes compare to cap-and-trade systems?",
      "What are the economic impacts on different industries?"
    ],
    "progress_indicators": {
      "understanding_score": 0.6,
      "perspective_broadening": 0.4,
      "engagement_quality": 0.8
    }
  }
}
```

### GET /mediation/sessions/{id}/progress
Retrieve progress tracking for a mediation session.

**Response**:
```json
{
  "success": true,
  "data": {
    "session_id": "uuid",
    "started_at": "2024-01-01T00:00:00Z",
    "last_activity": "2024-01-01T00:15:00Z",
    "progress": {
      "understanding_level": "intermediate",
      "perspectives_explored": 2,
      "evidence_sources_accessed": 5,
      "engagement_quality": 0.8
    },
    "learning_journey": [
      {
        "timestamp": "2024-01-01T00:05:00Z",
        "milestone": "acknowledged_other_perspective",
        "description": "User recognized validity of market-based approaches"
      }
    ],
    "recommendations": [
      "Explore economic impact studies",
      "Consider hybrid regulatory approaches"
    ]
  }
}
```

### GET /mediation/sessions/{id}/recommendations
Get personalized recommendations for continued learning.

**Response**:
```json
{
  "success": true,
  "data": {
    "reading_list": [
      {
        "title": "Carbon Pricing: Theory and Practice",
        "type": "academic_paper",
        "url": "https://example.com/paper",
        "relevance": "high",
        "difficulty": "intermediate"
      }
    ],
    "discussion_prompts": [
      "How might you explain market-based solutions to someone who prefers regulation?",
      "What are the potential drawbacks of carbon pricing that should be considered?"
    ],
    "next_steps": [
      "Explore case studies from other countries",
      "Consider the role of technology in environmental solutions"
    ],
    "community_connections": [
      {
        "name": "Environmental Policy Discussion Group",
        "description": "Constructive dialogue on environmental solutions",
        "url": "https://example.com/group"
      }
    ]
  }
}
```

---

## User Management

### GET /users/profile
Retrieve current user profile and preferences.

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "email": "user@example.com",
    "username": "username",
    "created_at": "2024-01-01T00:00:00Z",
    "preferences": {
      "learning_style": "evidence_based",
      "communication_style": "diplomatic",
      "notification_settings": {
        "email": true,
        "push": false
      }
    },
    "statistics": {
      "sessions_completed": 12,
      "perspectives_explored": 45,
      "understanding_improvement": 0.3
    }
  }
}
```

### PUT /users/profile
Update user profile and preferences.

**Request Body**:
```json
{
  "username": "new_username",
  "preferences": {
    "learning_style": "story_based",
    "communication_style": "direct"
  }
}
```

### GET /users/sessions
Retrieve user's mediation session history.

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20)
- `status`: Filter by status (`active`, `completed`, `abandoned`)

**Response**:
```json
{
  "success": true,
  "data": {
    "sessions": [
      {
        "id": "uuid",
        "discussion_title": "Climate Change Policy Discussion",
        "started_at": "2024-01-01T00:00:00Z",
        "status": "completed",
        "progress": {
          "understanding_improvement": 0.4,
          "perspectives_explored": 3
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 12,
      "pages": 1
    }
  }
}
```

---

## Analytics & Insights

### GET /analytics/user-insights
Retrieve personalized insights about user's learning journey.

**Response**:
```json
{
  "success": true,
  "data": {
    "learning_patterns": {
      "preferred_topics": ["environment", "economics", "politics"],
      "engagement_style": "curious_explorer",
      "improvement_areas": ["perspective_taking", "evidence_evaluation"]
    },
    "progress_summary": {
      "total_sessions": 12,
      "average_understanding_improvement": 0.35,
      "perspectives_explored": 45,
      "constructive_engagement_rate": 0.8
    },
    "recommendations": [
      "Try exploring topics outside your comfort zone",
      "Practice explaining opposing viewpoints to others"
    ]
  }
}
```

### GET /analytics/discussion-trends
Retrieve insights about discussion patterns and trends.

**Query Parameters**:
- `timeframe`: Time period (`week`, `month`, `quarter`)
- `topic`: Filter by topic category

**Response**:
```json
{
  "success": true,
  "data": {
    "trends": {
      "polarization_levels": {
        "current": 0.7,
        "trend": "decreasing",
        "change": -0.1
      },
      "common_ground_discovery": {
        "success_rate": 0.65,
        "average_areas_found": 2.3
      }
    },
    "popular_topics": [
      {
        "topic": "climate_change",
        "discussion_count": 45,
        "average_polarization": 0.6
      }
    ],
    "insights": [
      "Environmental discussions show increasing common ground discovery",
      "Economic policy debates benefit most from evidence-based mediation"
    ]
  }
}
```

---

## Error Handling

### Error Response Format
All API errors follow a consistent format:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid Reddit URL format",
    "details": {
      "field": "reddit_url",
      "expected_format": "https://reddit.com/r/subreddit/comments/..."
    }
  },
  "timestamp": "2024-01-01T00:00:00Z",
  "request_id": "uuid"
}
```

### Error Codes
- `VALIDATION_ERROR`: Invalid request data
- `AUTHENTICATION_ERROR`: Invalid or missing authentication
- `AUTHORIZATION_ERROR`: Insufficient permissions
- `NOT_FOUND`: Resource not found
- `RATE_LIMIT_EXCEEDED`: Too many requests
- `ANALYSIS_ERROR`: Discussion analysis failed
- `EXTERNAL_SERVICE_ERROR`: Reddit API or LLM service error
- `INTERNAL_SERVER_ERROR`: Unexpected server error

### HTTP Status Codes
- `200 OK`: Successful request
- `201 Created`: Resource created successfully
- `400 Bad Request`: Invalid request data
- `401 Unauthorized`: Authentication required
- `403 Forbidden`: Insufficient permissions
- `404 Not Found`: Resource not found
- `429 Too Many Requests`: Rate limit exceeded
- `500 Internal Server Error`: Server error

---

## Rate Limiting

### Limits by Endpoint
- **Authentication**: 10 requests/minute
- **Discussion Analysis**: 5 requests/hour
- **Mediation Chat**: 100 requests/hour
- **General API**: 1000 requests/hour

### Rate Limit Headers
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

---

## Webhooks

### Discussion Analysis Complete
Sent when discussion analysis is completed.

**Webhook URL**: `POST /webhooks/discussion/{discussion_id}`

**Payload**:
```json
{
  "event": "analysis.completed",
  "discussion_id": "uuid",
  "status": "completed",
  "analysis_summary": {
    "perspectives_found": 3,
    "common_ground_areas": 2,
    "gaps_identified": 4
  },
  "timestamp": "2024-01-01T00:05:00Z"
}
```

### Session Progress Milestone
Sent when user reaches significant milestones in mediation.

**Webhook URL**: `POST /webhooks/session/{session_id}`

**Payload**:
```json
{
  "event": "session.milestone",
  "session_id": "uuid",
  "milestone": "perspective_shift",
  "description": "User acknowledged validity of opposing viewpoint",
  "timestamp": "2024-01-01T00:15:00Z"
}
```

---

This API specification provides a comprehensive foundation for building The Consensus Engine's backend services with clear, consistent interfaces for all functionality.
