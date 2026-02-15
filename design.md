# Course Curator - Design Document

## 1. System Architecture

### 1.1 Architecture Overview
Course Curator follows a modern serverless architecture using Next.js with the App Router pattern, providing both frontend and backend capabilities in a unified framework.

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  (Next.js App Router + React Components + Tailwind CSS)     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                     API Layer (Serverless)                   │
│  /api/generate-content  /api/agent-analysis                 │
│  /api/save-results      /api/video-progress                 │
│  /api/student-progress                                       │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌──────────────────┬──────────────────┬──────────────────────┐
│   Supabase DB    │   Groq AI API    │   YouTube API        │
│   (PostgreSQL)   │   (Mixtral)      │   (Transcripts)      │
└──────────────────┴──────────────────┴──────────────────────┘
```

### 1.2 Technology Stack

#### Frontend
- **Framework**: Next.js 16+ (App Router)
- **UI Library**: React 18+ with TypeScript
- **Styling**: Tailwind CSS 3.3+
- **Icons**: Lucide React
- **Charts**: Recharts 2.8+
- **State Management**: React Hooks (useState, useEffect, custom hooks)

#### Backend
- **Runtime**: Next.js API Routes (Node.js serverless)
- **Language**: TypeScript 5+
- **Database Client**: @supabase/supabase-js
- **AI SDK**: groq-sdk

#### Infrastructure
- **Database**: Supabase PostgreSQL
- **Authentication**: Supabase Auth
- **Hosting**: Vercel (recommended) or similar platforms
- **AI Provider**: Groq Cloud (Mixtral-8x7b-32768)

---

## 2. Data Model Design

### 2.1 Entity Relationship Diagram

```
┌──────────────┐         ┌──────────────────┐
│   Students   │────────<│ Student Progress │
└──────────────┘         └──────────────────┘
       │                          │
       │                          │
       │                  ┌───────────┐
       │                  │  Topics   │
       │                  └───────────┘
       │
       ├────────<┌──────────────────┐
       │         │  MCQ Attempts    │
       │         └──────────────────┘
       │
       ├────────<┌──────────────────┐
       │         │ Video Progress   │
       │         └──────────────────┘
       │
       ├────────<┌──────────────────┐
       │         │   AI Insights    │
       │         └──────────────────┘
       │
       └────────<┌──────────────────┐
                 │  Achievements    │
                 └──────────────────┘
```

### 2.2 Database Schema Details

#### Students Table
```sql
CREATE TABLE students (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_students_email ON students(email);
```

#### Topics Table
```sql
CREATE TABLE topics (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  difficulty TEXT CHECK (difficulty IN ('easy', 'medium', 'hard')),
  video_url TEXT,
  video_duration INTEGER,
  order_num INTEGER,
  is_completed BOOLEAN DEFAULT FALSE
);

CREATE INDEX idx_topics_difficulty ON topics(difficulty);
CREATE INDEX idx_topics_order ON topics(order_num);
```

#### Student Progress Table
```sql
CREATE TABLE student_progress (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  topic_id TEXT REFERENCES topics(id) ON DELETE CASCADE,
  completion_percentage INTEGER DEFAULT 0 CHECK (completion_percentage >= 0 AND completion_percentage <= 100),
  accuracy DECIMAL(5,2) DEFAULT 0 CHECK (accuracy >= 0 AND accuracy <= 100),
  total_time_spent INTEGER DEFAULT 0,
  last_studied_at TIMESTAMP DEFAULT NOW(),
  status TEXT CHECK (status IN ('not_started', 'in_progress', 'mastered')) DEFAULT 'not_started',
  UNIQUE(student_id, topic_id)
);

CREATE INDEX idx_progress_student ON student_progress(student_id);
CREATE INDEX idx_progress_status ON student_progress(status);
```

#### MCQ Attempts Table
```sql
CREATE TABLE mcq_attempts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  mcq_id TEXT NOT NULL,
  selected_answer INTEGER NOT NULL CHECK (selected_answer >= 0 AND selected_answer <= 3),
  is_correct BOOLEAN NOT NULL,
  time_spent INTEGER NOT NULL,
  attempted_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_attempts_student ON mcq_attempts(student_id);
CREATE INDEX idx_attempts_date ON mcq_attempts(attempted_at);
CREATE INDEX idx_attempts_correct ON mcq_attempts(is_correct);
```

#### Video Progress Table
```sql
CREATE TABLE video_progress (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  topic_id TEXT REFERENCES topics(id) ON DELETE CASCADE,
  watch_percentage INTEGER DEFAULT 0 CHECK (watch_percentage >= 0 AND watch_percentage <= 100),
  last_watched_position INTEGER DEFAULT 0,
  total_time_watched INTEGER DEFAULT 0,
  completed_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(student_id, topic_id)
);

CREATE INDEX idx_video_progress_student ON video_progress(student_id);
```

#### AI Insights Table
```sql
CREATE TABLE ai_insights (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  weak_concepts TEXT[],
  recommended_topics TEXT[],
  suggested_difficulty TEXT CHECK (suggested_difficulty IN ('easy', 'medium', 'hard')),
  personalized_summary TEXT,
  suggested_practice_questions INTEGER DEFAULT 0,
  generated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_insights_student ON ai_insights(student_id);
CREATE INDEX idx_insights_date ON ai_insights(generated_at);
```

#### Achievements Table
```sql
CREATE TABLE achievements (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  type TEXT CHECK (type IN ('streak', 'accuracy', 'completion', 'time')),
  title TEXT NOT NULL,
  description TEXT,
  icon TEXT,
  earned_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_achievements_student ON achievements(student_id);
CREATE INDEX idx_achievements_type ON achievements(type);
```

---

## 3. Component Architecture

### 3.1 Component Hierarchy

```
app/
├── layout.tsx (Root Layout)
├── page.tsx (Landing Page)
├── globals.css
│
├── auth/
│   ├── layout.tsx
│   └── login/
│       └── page.tsx (Login Page)
│
├── dashboard/
│   ├── page.tsx (Main Dashboard)
│   └── demo/
│       └── page.tsx (Demo Dashboard)
│
└── api/
    ├── generate-content/route.ts
    ├── agent-analysis/route.ts
    ├── save-results/route.ts
    ├── video-progress/route.ts
    └── student-progress/route.ts

components/
├── StatCard.tsx
├── ProgressBar.tsx
├── AccuracyChart.tsx
├── VideoPlayer.tsx
└── features/
    └── video/
        └── AddPreselectedVideo.tsx

hooks/
├── useAuth.ts
├── useDashboardData.ts

lib/
├── supabase.ts
├── groq.ts
└── learningState.ts
```

### 3.2 Key Components

#### StatCard Component
```typescript
interface StatCardProps {
  title: string
  value: string | number
  icon: LucideIcon
  color: 'blue' | 'green' | 'orange' | 'purple'
}
```
**Purpose**: Display key metrics in a visually appealing card format
**Features**: Icon integration, color theming, responsive design

#### ProgressBar Component
```typescript
interface ProgressBarProps {
  value: number // 0-100
  color: 'blue' | 'green' | 'gray'
}
```
**Purpose**: Visual representation of completion percentage
**Features**: Animated fill, color coding by status

#### AccuracyChart Component
```typescript
interface AccuracyChartProps {
  data: { date: string; accuracy: number }[]
}
```
**Purpose**: Line chart showing accuracy trends over time
**Features**: Recharts integration, responsive sizing, tooltips

#### VideoPlayer Component
```typescript
interface VideoPlayerProps {
  videoUrl: string
  topicId: string
  studentId: string
  onProgressUpdate: (progress: VideoProgress) => void
}
```
**Purpose**: Embedded video player with progress tracking
**Features**: YouTube integration, position saving, completion detection

---

## 4. API Design

### 4.1 Generate Content API

**Endpoint**: `POST /api/generate-content`

**Request Body**:
```typescript
{
  type: 'mcq' | 'summary' | 'mindmap' | 'explanation'
  topic: string
  difficulty?: 'easy' | 'medium' | 'hard'
  count?: number
  context?: string
}
```

**Response**:
```typescript
{
  success: boolean
  content: string | MCQ[] | object
  error?: string
}
```

**Implementation Flow**:
1. Validate request parameters
2. Construct AI prompt based on content type
3. Call Groq API with Mixtral model
4. Parse and format AI response
5. Return structured content

### 4.2 Agent Analysis API

**Endpoint**: `POST /api/agent-analysis`

**Request Body**:
```typescript
{
  studentId: string
  performance: {
    topicId: string
    accuracy: number
    timeSpent: number
    attempts: number
  }[]
  recentActivity: {
    type: 'video' | 'mcq'
    topicId: string
    timestamp: Date
    performance?: number
  }[]
}
```

**Response**:
```typescript
{
  success: boolean
  insights: {
    weakConcepts: string[]
    recommendedTopics: string[]
    suggestedDifficulty: 'easy' | 'medium' | 'hard'
    personalizedSummary: string
    suggestedPracticeQuestions: number
    insights: string[]
  }
  error?: string
}
```

**Implementation Flow**:
1. Aggregate student performance data
2. Construct analysis prompt with performance metrics
3. Call Groq AI for intelligent analysis
4. Parse JSON response
5. Store insights in database
6. Return actionable recommendations

### 4.3 Save Results API

**Endpoint**: `POST /api/save-results`

**Request Body**:
```typescript
{
  studentId: string
  mcqId: string
  selectedAnswer: number
  isCorrect: boolean
  timeSpent: number
  topicId?: string
  difficulty?: 'easy' | 'medium' | 'hard'
}
```

**Response**:
```typescript
{
  success: boolean
  attemptId: string
  updatedProgress?: StudentProgress
  error?: string
}
```

**Implementation Flow**:
1. Insert MCQ attempt record
2. Calculate updated topic accuracy
3. Update student_progress table
4. Check for achievement unlocks
5. Return confirmation with updated stats

### 4.4 Video Progress API

**Endpoint**: `POST /api/video-progress`

**Request Body**:
```typescript
{
  studentId: string
  topicId: string
  watchPercentage: number
  lastWatchedPosition: number
  totalTimeWatched: number
}
```

**Response**:
```typescript
{
  success: boolean
  progress: VideoProgress
  completed: boolean
  error?: string
}
```

**Implementation Flow**:
1. Upsert video_progress record
2. Check if video completed (>= 90%)
3. Update completion timestamp if applicable
4. Update student_progress if video completed
5. Return updated progress

### 4.5 Student Progress API

**Endpoint**: `POST /api/student-progress`

**Request Body**:
```typescript
{
  studentId: string
  topicId: string
  completionPercentage?: number
  accuracy?: number
  timeSpent?: number
  status?: 'not_started' | 'in_progress' | 'mastered'
}
```

**Response**:
```typescript
{
  success: boolean
  progress: StudentProgress
  error?: string
}
```

**Implementation Flow**:
1. Fetch existing progress record
2. Merge updates with existing data
3. Upsert student_progress record
4. Update last_studied_at timestamp
5. Return updated progress

---

## 5. AI Integration Design

### 5.1 Groq AI Configuration

**Model**: Mixtral-8x7b-32768
**Provider**: Groq Cloud
**SDK**: groq-sdk v0.3.3

**Configuration**:
```typescript
const groq = new Groq({
  apiKey: process.env.GROQ_API_KEY!,
})
```

### 5.2 Content Generation Prompts

#### MCQ Generation Prompt
```
Generate ${count} multiple choice questions about "${topic}" 
at ${difficulty} difficulty level.

Format each question as:
{
  "question": "question text",
  "options": ["option1", "option2", "option3", "option4"],
  "correctAnswer": 0,
  "explanation": "explanation text"
}

Return as JSON array.
```

#### Performance Analysis Prompt
```
Analyze the following student performance data and provide personalized insights:

Student Performance by Topic:
[Performance metrics]

Recent Activity:
[Activity log]

Provide analysis in JSON format:
{
  "weakConcepts": ["concept1", "concept2"],
  "recommendedTopics": ["topic1", "topic2"],
  "suggestedDifficulty": "easy|medium|hard",
  "personalizedSummary": "detailed summary",
  "suggestedPracticeQuestions": 5,
  "insights": ["insight1", "insight2"]
}
```

### 5.3 AI Response Handling

**Error Handling**:
- Retry logic for transient failures
- Fallback to cached responses
- Graceful degradation without AI features

**Response Validation**:
- JSON schema validation
- Content sanitization
- Type checking with TypeScript

---

## 6. State Management Design

### 6.1 Custom Hooks

#### useAuth Hook
```typescript
export function useAuth() {
  const [user, setUser] = useState<Student | null>(null)
  const [loading, setLoading] = useState(true)
  
  useEffect(() => {
    // Check authentication status
    // Subscribe to auth state changes
  }, [])
  
  return { user, loading, signIn, signOut }
}
```

#### useDashboardData Hook
```typescript
export function useDashboardData(studentId: string) {
  const [data, setData] = useState<DashboardData | null>(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState<string | null>(null)
  
  const fetchData = async () => {
    // Fetch all dashboard data
    // Aggregate statistics
    // Calculate metrics
  }
  
  const refreshData = () => {
    fetchData()
  }
  
  useEffect(() => {
    if (studentId) fetchData()
  }, [studentId])
  
  return { data, loading, error, refreshData }
}
```

### 6.2 Data Flow

```
User Action (MCQ Answer)
    ↓
Component Event Handler
    ↓
API Call (POST /api/save-results)
    ↓
Database Update
    ↓
Response with Updated Data
    ↓
State Update (setData)
    ↓
Component Re-render
    ↓
UI Update (New Accuracy Displayed)
```

---

## 7. UI/UX Design

### 7.1 Design System

#### Color Palette
```css
/* Primary Colors */
--blue-50: #eff6ff
--blue-600: #2563eb
--blue-700: #1d4ed8

/* Success Colors */
--green-50: #f0fdf4
--green-600: #16a34a
--green-700: #15803d

/* Warning Colors */
--orange-50: #fff7ed
--orange-600: #ea580c
--orange-700: #c2410c

/* Accent Colors */
--purple-50: #faf5ff
--purple-600: #9333ea
--purple-700: #7e22ce

/* Neutral Colors */
--gray-50: #f9fafb
--gray-600: #4b5563
--gray-900: #111827
```

#### Typography
- **Font Family**: Inter (Google Fonts)
- **Headings**: font-bold, text-2xl to text-3xl
- **Body**: font-normal, text-base
- **Small Text**: text-sm, text-xs

#### Spacing
- **Container**: max-w-7xl mx-auto
- **Padding**: p-6 (24px)
- **Gap**: gap-6 (24px) for grids
- **Margin**: mb-8 (32px) for sections

### 7.2 Responsive Breakpoints

```css
/* Mobile First Approach */
sm: 640px   /* Small devices */
md: 768px   /* Medium devices */
lg: 1024px  /* Large devices */
xl: 1280px  /* Extra large devices */
```

### 7.3 Dashboard Layout

```
┌─────────────────────────────────────────────────────┐
│  Welcome Section (Name, Accuracy, Refresh Button)   │
└─────────────────────────────────────────────────────┘
┌──────────┬──────────┬──────────┬──────────┐
│ Accuracy │ Topics   │ Streak   │ MCQs     │
│ Card     │ Card     │ Card     │ Card     │
└──────────┴──────────┴──────────┴──────────┘
┌─────────────────────────────────────────────────────┐
│  AI Course Curator (YouTube URL Input)              │
└─────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────┐
│  Progress Tracking (Topic Progress Bars)            │
└─────────────────────────────────────────────────────┘
┌──────────────────────────┬──────────────────────────┐
│  Accuracy Chart          │  Learning Insights       │
│  (Line Chart)            │  (Metrics Cards)         │
└──────────────────────────┴──────────────────────────┘
┌─────────────────────────────────────────────────────┐
│  AI Insights (Weak Areas, Recommendations)          │
└─────────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────────┐
│  Achievements (Badge Grid)                          │
└─────────────────────────────────────────────────────┘
```

---

## 8. Performance Optimization

### 8.1 Frontend Optimization
- **Code Splitting**: Automatic with Next.js App Router
- **Image Optimization**: Next.js Image component
- **Lazy Loading**: React.lazy for heavy components
- **Memoization**: useMemo for expensive calculations
- **Debouncing**: Input debouncing for search/filter

### 8.2 Backend Optimization
- **Database Indexing**: Indexes on frequently queried columns
- **Query Optimization**: Efficient joins and aggregations
- **Caching**: Redis or in-memory caching for frequent queries
- **Connection Pooling**: Supabase connection pooling
- **API Rate Limiting**: Prevent abuse and ensure fair usage

### 8.3 AI Optimization
- **Prompt Caching**: Cache common AI responses
- **Batch Processing**: Batch multiple AI requests
- **Streaming Responses**: Stream long AI responses
- **Fallback Strategies**: Pre-generated content as fallback

---

## 9. Security Design

### 9.1 Authentication & Authorization
- **JWT Tokens**: Supabase Auth JWT tokens
- **Row Level Security**: Supabase RLS policies
- **Session Management**: Secure session storage
- **Password Hashing**: Bcrypt via Supabase

### 9.2 Data Protection
- **Environment Variables**: Secure API key storage
- **SQL Injection Prevention**: Parameterized queries
- **XSS Protection**: Input sanitization
- **CSRF Protection**: Next.js built-in protection

### 9.3 API Security
- **Rate Limiting**: Prevent API abuse
- **Input Validation**: Zod or similar validation
- **Error Handling**: No sensitive data in errors
- **CORS Configuration**: Restrict origins

---

## 10. Testing Strategy

### 10.1 Unit Testing
- **Framework**: Jest + React Testing Library
- **Coverage**: Components, hooks, utilities
- **Mocking**: API calls, database queries

### 10.2 Integration Testing
- **API Testing**: Test API routes end-to-end
- **Database Testing**: Test database operations
- **AI Integration**: Mock AI responses

### 10.3 E2E Testing
- **Framework**: Playwright or Cypress
- **Scenarios**: User flows, critical paths
- **Coverage**: Login, dashboard, MCQ attempts

---

## 11. Deployment Architecture

### 11.1 Hosting
- **Platform**: Vercel (recommended)
- **Region**: Auto-selected based on user location
- **CDN**: Vercel Edge Network
- **SSL**: Automatic HTTPS

### 11.2 Environment Configuration
```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxx

# Groq AI
GROQ_API_KEY=xxx

# Optional
NODE_ENV=production
```

### 11.3 CI/CD Pipeline
1. **Code Push**: Push to GitHub
2. **Automatic Build**: Vercel builds on push
3. **Type Checking**: TypeScript compilation
4. **Linting**: ESLint checks
5. **Testing**: Run test suite
6. **Deployment**: Deploy to production
7. **Monitoring**: Error tracking and analytics

---

## 12. Monitoring & Analytics

### 12.1 Application Monitoring
- **Error Tracking**: Sentry or similar
- **Performance Monitoring**: Vercel Analytics
- **Uptime Monitoring**: Pingdom or UptimeRobot

### 12.2 User Analytics
- **Page Views**: Track dashboard visits
- **User Actions**: MCQ attempts, video watches
- **Conversion Metrics**: Topic completions, mastery
- **Engagement Metrics**: Session duration, return rate

### 12.3 AI Metrics
- **Generation Success Rate**: % of successful AI calls
- **Response Times**: AI API latency
- **Content Quality**: User feedback on AI content
- **Cost Tracking**: AI API usage and costs

---

## 13. Scalability Considerations

### 13.1 Database Scaling
- **Vertical Scaling**: Upgrade Supabase plan
- **Read Replicas**: For read-heavy workloads
- **Partitioning**: Partition large tables by date
- **Archiving**: Archive old data

### 13.2 Application Scaling
- **Serverless**: Auto-scaling with Vercel
- **Edge Functions**: Deploy to edge for low latency
- **Load Balancing**: Automatic with Vercel
- **Caching**: CDN caching for static assets

### 13.3 AI Scaling
- **API Quotas**: Monitor and upgrade Groq plan
- **Fallback Providers**: Secondary AI provider
- **Queue System**: Queue AI requests during high load
- **Caching**: Cache AI responses aggressively

---

## 14. Accessibility Design

### 14.1 WCAG Compliance
- **Color Contrast**: Minimum 4.5:1 ratio
- **Keyboard Navigation**: Full keyboard support
- **Screen Readers**: ARIA labels and semantic HTML
- **Focus Indicators**: Visible focus states

### 14.2 Responsive Design
- **Mobile First**: Design for mobile, enhance for desktop
- **Touch Targets**: Minimum 44x44px touch targets
- **Readable Text**: Minimum 16px font size
- **Flexible Layouts**: Fluid grids and flexible images

---

## 15. Future Architecture Enhancements

### 15.1 Microservices Migration
- Separate AI service
- Dedicated analytics service
- Real-time notification service

### 15.2 Advanced Features
- WebSocket for real-time updates
- GraphQL API for flexible queries
- Mobile app with React Native
- Offline-first architecture with service workers

### 15.3 AI Enhancements
- Fine-tuned models for education
- Multi-modal learning (text, video, audio)
- Conversational AI tutor
- Automated content generation pipeline

---

**Document Version**: 1.0  
**Last Updated**: February 15, 2026  
**Status**: Active Development  
**Architecture Review Date**: Q2 2026
