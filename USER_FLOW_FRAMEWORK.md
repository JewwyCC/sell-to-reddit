# User Flow Process Framework
## The Consensus Engine

### 🎯 Overview

This document outlines the detailed user flow process framework for The Consensus Engine, breaking down each phase of interaction from initial Reddit link submission to consensus building and follow-up engagement.

---

## Phase 1: Discussion Input & Initial Analysis

### 1.1 URL Submission & Validation
**User Action**: User pastes Reddit discussion URL
**System Response**:
- Validate URL format and accessibility
- Check if discussion is public and accessible
- Verify discussion has sufficient content (minimum 10 comments)
- Display loading state with progress indicator

**Error Handling**:
- Invalid URL format → Show format example
- Private/restricted discussion → Suggest alternative public discussions
- Insufficient content → Explain minimum requirements
- Network errors → Retry mechanism with user feedback

### 1.2 Content Extraction & Preprocessing
**System Process**:
- Fetch discussion metadata (title, subreddit, timestamp, upvotes)
- Extract all comments and replies with threading structure
- Identify original poster (OP) and key participants
- Clean and normalize text content
- Detect and handle deleted/removed content

**Data Structure**:
```
Discussion {
  id: string
  title: string
  subreddit: string
  url: string
  timestamp: datetime
  upvotes: number
  comments: Comment[]
  metadata: {
    total_comments: number
    unique_participants: number
    discussion_duration: string
    engagement_level: "low" | "medium" | "high"
  }
}
```

### 1.3 Initial LLM Analysis
**Analysis Components**:

#### A. Topic Classification
- Main subject matter and subtopics
- Complexity level (simple, moderate, complex)
- Controversy level (low, medium, high)
- Domain expertise required

#### B. Participant Analysis
- Identify distinct viewpoint groups
- Map commenter relationships and interactions
- Detect potential bots or troll accounts
- Analyze participation patterns

#### C. Content Quality Assessment
- Factual vs. opinion-based content ratio
- Evidence quality and source credibility
- Logical reasoning strength
- Emotional vs. rational argumentation

---

## Phase 2: Perspective Mapping & Analysis

### 2.1 Side Identification Algorithm

#### Primary Perspective Detection
**Process**:
1. **Semantic Clustering**: Group comments by similar viewpoints using NLP
2. **Argument Extraction**: Identify core claims and supporting evidence
3. **Position Mapping**: Create position spectrum from extreme to moderate
4. **Validation**: Cross-reference with user voting patterns

**Output Structure**:
```
Perspective {
  id: string
  label: string
  position: "extreme_left" | "left" | "center_left" | "center" | "center_right" | "right" | "extreme_right"
  key_arguments: Argument[]
  supporting_evidence: Evidence[]
  participant_count: number
  sentiment_score: number
  confidence_level: number
}
```

#### Argument Analysis
**Components**:
- **Core Claims**: Main assertions made by each side
- **Supporting Evidence**: Facts, statistics, examples provided
- **Logical Structure**: Reasoning chains and argument flow
- **Emotional Appeals**: Pathos, ethos, logos analysis
- **Fallacies**: Identify logical fallacies and weak reasoning

### 2.2 Common Ground Discovery

#### Shared Values Identification
**Analysis Areas**:
- **Underlying Goals**: What each side ultimately wants to achieve
- **Shared Concerns**: Problems both sides acknowledge
- **Common Facts**: Agreed-upon information and data
- **Mutual Respect**: Areas where sides show understanding

#### Synthesis Opportunities
**Process**:
1. **Value Mapping**: Create Venn diagram of shared values
2. **Goal Alignment**: Identify overlapping objectives
3. **Solution Space**: Find potential compromise areas
4. **Bridge Building**: Identify arguments that could connect sides

### 2.3 Gap Analysis

#### Information Gaps
**Categories**:
- **Missing Context**: Historical background or relevant information
- **Unacknowledged Evidence**: Facts that support opposing views
- **Nuanced Perspectives**: Middle-ground positions not represented
- **Expert Opinions**: Professional or academic viewpoints missing

#### Bias Detection
**Types**:
- **Confirmation Bias**: Only seeking supporting evidence
- **Selection Bias**: Cherry-picking favorable information
- **Availability Bias**: Overweighting recent or memorable events
- **Groupthink**: Echo chamber effects

---

## Phase 3: Interactive Mediation System

### 3.1 User Profiling & Initial Assessment

#### User Position Analysis
**Input**: User's initial response to the discussion
**Analysis**:
- **Current Stance**: Which perspective aligns with user's views
- **Confidence Level**: How certain user is in their position
- **Emotional State**: Anger, frustration, curiosity, openness
- **Knowledge Level**: Expertise in the topic area
- **Engagement Style**: Aggressive, defensive, curious, collaborative

#### Personalization Strategy
**Factors**:
- **Learning Style**: Visual, auditory, reading/writing, kinesthetic
- **Communication Preference**: Direct, diplomatic, evidence-heavy, story-based
- **Pace**: Quick overview vs. detailed exploration
- **Risk Tolerance**: Comfort with challenging existing beliefs

### 3.2 Guided Dialogue Engine

#### Response Generation Strategy
**Approach Selection**:
1. **Socratic Method**: Ask questions to guide self-discovery
2. **Evidence Presentation**: Provide facts and data
3. **Perspective Taking**: Help user see from other viewpoints
4. **Common Ground**: Start with shared values and build from there
5. **Storytelling**: Use narratives to illustrate points

#### Adaptive Response System
**Dynamic Adjustment**:
- **Resistance Detection**: Identify when user is becoming defensive
- **Engagement Monitoring**: Track user's interest and attention
- **Progress Assessment**: Measure understanding improvement
- **Strategy Pivoting**: Switch approaches based on effectiveness

### 3.3 Evidence-Based Response Framework

#### Information Hierarchy
**Priority Order**:
1. **Peer-Reviewed Research**: Academic and scientific sources
2. **Expert Testimony**: Professional opinions and analysis
3. **Statistical Data**: Government and institutional reports
4. **Historical Context**: Relevant past events and precedents
5. **Personal Stories**: Anecdotal evidence (clearly labeled)

#### Source Credibility Assessment
**Evaluation Criteria**:
- **Authority**: Expertise and credentials of source
- **Accuracy**: Factual correctness and verification
- **Objectivity**: Bias level and agenda transparency
- **Currency**: Recency and relevance of information
- **Coverage**: Completeness and depth of analysis

---

## Phase 4: Consensus Building & Synthesis

### 4.1 Progressive Understanding Development

#### Understanding Levels
**Stage 1: Awareness**
- User acknowledges existence of other perspectives
- Basic understanding of different positions
- Recognition of complexity in the issue

**Stage 2: Comprehension**
- User understands reasoning behind other viewpoints
- Can articulate opposing arguments accurately
- Recognizes validity of some opposing evidence

**Stage 3: Appreciation**
- User sees value in different perspectives
- Understands why others hold their positions
- Recognizes limitations in their own viewpoint

**Stage 4: Integration**
- User can synthesize multiple perspectives
- Develops nuanced understanding of the issue
- Can engage constructively with opposing views

### 4.2 Synthesis Generation

#### Consensus Summary Creation
**Components**:
- **Shared Understanding**: What all sides can agree on
- **Key Differences**: Remaining areas of disagreement
- **Nuanced Positions**: Middle-ground perspectives
- **Actionable Steps**: Concrete next steps for engagement

#### Visual Synthesis Tools
**Diagram Types**:
- **Perspective Map**: Visual representation of different viewpoints
- **Common Ground Venn**: Overlapping areas of agreement
- **Argument Flow**: How different positions connect
- **Timeline**: Evolution of the discussion and positions

### 4.3 Actionable Recommendations

#### Engagement Strategies
**For Users**:
- **Reading List**: Curated resources for deeper understanding
- **Discussion Prompts**: Questions to ask in future conversations
- **Perspective Exercises**: Activities to practice empathy
- **Community Connections**: Links to constructive discussion groups

#### Follow-up Support
**Ongoing Assistance**:
- **Progress Tracking**: Monitor continued engagement
- **Resource Updates**: New information and perspectives
- **Community Building**: Connect with like-minded learners
- **Skill Development**: Training in constructive dialogue

---

## Phase 5: Analytics & Continuous Improvement

### 5.1 User Journey Analytics

#### Engagement Metrics
**Quantitative**:
- Session duration and depth
- Number of perspectives explored
- Evidence sources accessed
- Follow-up actions taken

**Qualitative**:
- Sentiment evolution over time
- Understanding complexity growth
- Empathy development indicators
- Constructive engagement patterns

### 5.2 System Performance Monitoring

#### Effectiveness Indicators
**Success Metrics**:
- **Understanding Improvement**: Measured through pre/post assessments
- **Perspective Shift**: Movement toward more nuanced positions
- **Engagement Quality**: Constructive vs. defensive responses
- **Long-term Impact**: Sustained behavior changes

#### Continuous Learning
**Feedback Loops**:
- **User Feedback**: Direct input on experience quality
- **Outcome Tracking**: Long-term impact on user behavior
- **Algorithm Refinement**: Improving analysis accuracy
- **Content Updates**: Keeping information current and relevant

---

## Implementation Considerations

### Technical Requirements
- **Real-time Processing**: Fast analysis and response generation
- **Scalability**: Handle multiple concurrent users
- **Accuracy**: High-quality analysis and recommendations
- **Privacy**: Secure handling of user data and discussions

### Ethical Considerations
- **Bias Mitigation**: Ensure fair representation of all perspectives
- **Transparency**: Clear explanation of how analysis is performed
- **User Agency**: Respect user autonomy and choice
- **Harm Prevention**: Avoid reinforcing harmful stereotypes or biases

### Success Criteria
- **User Satisfaction**: High ratings and positive feedback
- **Engagement Quality**: Constructive dialogue and learning
- **Perspective Broadening**: Measurable increase in understanding
- **Community Impact**: Positive effects on online discourse

---

This framework provides the foundation for building The Consensus Engine, ensuring a systematic approach to reducing polarization and improving online discourse quality.
