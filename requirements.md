# Course Curator - Requirements Document

## 1. Project Overview

### 1.1 Purpose
Course Curator is an AI-powered adaptive learning management system designed to provide personalized education experiences through intelligent content generation, performance tracking, and data-driven insights.

### 1.2 Target Users
- Students seeking personalized learning experiences
- Educators looking to track student progress
- Self-learners wanting structured programming education

### 1.3 Core Value Proposition
- Adaptive learning paths based on individual performance
- AI-generated content and personalized recommendations
- Comprehensive analytics and progress tracking
- Gamified learning experience with achievements and streaks

---

## 2. Functional Requirements

### 2.1 User Authentication & Management

#### 2.1.1 User Registration
- Users can create accounts with email and password
- User profiles include name, email, and timestamps
- Secure authentication via Supabase Auth

#### 2.1.2 User Login
- Users can log in with credentials
- Session management and persistence
- Secure token-based authentication

### 2.2 Learning Content Management

#### 2.2.1 Topic Structure
- System supports 9 programming topics with progressive difficulty
- Topics include: Variables, Operators, Conditionals, Loops, Arrays, Functions, Objects, Inheritance, Recursion
- Each topic has:
  - Unique identifier
  - Title and description
  - Difficulty level (easy, medium, hard)
  - Associated video content
  - Completion status

#### 2.2.2 Video Content
- Each topic includes educational video content
- Video progress tracking (watch percentage, position)
- Video completion metrics
- YouTube video integration support

#### 2.2.3 MCQ (Multiple Choice Questions)
- Questions organized by topic and difficulty
- Each MCQ includes:
  - Question text
  - 4 answer options
  - Correct answer index
  - Explanation for learning
- Dynamic MCQ generation via AI

### 2.3 AI-Powered Features

#### 2.3.1 Content Generation
- AI generates MCQs based on topic and difficulty
- AI creates summaries and explanations
- AI produces mindmaps for concept visualization
- Powered by Groq AI (Mixtral-8x7b model)

#### 2.3.2 Performance Analysis
- AI analyzes student performance patterns
- Identifies weak concepts and knowledge gaps
- Recommends next topics based on performance
- Suggests optimal difficulty levels
- Generates personalized learning summaries

#### 2.3.3 AI Course Curator
- Users can input YouTube video URLs
- AI extracts and analyzes video content
- Generates structured course materials from videos
- Creates associated MCQs and learning resources

### 2.4 Progress Tracking

#### 2.4.1 Topic Progress
- Track completion percentage per topic
- Monitor accuracy per topic
- Record time spent on each topic
- Track learning status (not_started, in_progress, mastered)
- Last studied timestamp

#### 2.4.2 MCQ Attempt Tracking
- Record all MCQ attempts with:
  - Selected answer
  - Correctness
  - Time spent
  - Timestamp
  - Topic and difficulty metadata

#### 2.4.3 Video Progress Tracking
- Track watch percentage for each video
- Store last watched position for resume functionality
- Calculate total time watched
- Mark video completion status

### 2.5 Dashboard & Analytics

#### 2.5.1 Overview Statistics
- Overall accuracy percentage
- Total topics completed
- Current learning streak (days)
- Total MCQs attempted
- Correct vs incorrect answers

#### 2.5.2 Performance Analytics
- Accuracy trends over time (line chart)
- Performance by difficulty level (easy, medium, hard)
- Performance by topic
- Screen time tracking
- Average time per question

#### 2.5.3 Video Engagement Metrics
- Total videos watched
- Completed videos count
- Total watch time
- Average completion percentage
- Last watched date

#### 2.5.4 AI Insights Display
- Weak concepts identification
- Recommended topics
- Suggested difficulty level
- Personalized performance summary
- Suggested practice question count

### 2.6 Gamification & Motivation

#### 2.6.1 Learning Streaks
- Track consecutive days of learning
- Display current streak
- Record longest streak
- Streak maintenance logic

#### 2.6.2 Achievements System
- Achievement types: streak, accuracy, completion, time
- Each achievement includes:
  - Title and description
  - Icon representation
  - Earned timestamp
  - Unlock status
- Visual achievement display on dashboard

### 2.7 Adaptive Learning Path

#### 2.7.1 7-Step Learning Progression
1. Revise Concept - Review fundamentals
2. Watch Video - Engage with video content
3. Practice Easy Questions - Build confidence
4. Attempt Medium Questions - Increase difficulty
5. Challenge Questions - Test mastery
6. Mini Assessment - Comprehensive evaluation
7. Mark as Mastered - Complete learning cycle

#### 2.7.2 Personalized Recommendations
- Next topic suggestions based on performance
- Difficulty adjustments based on accuracy
- Weak area focus recommendations
- Practice question suggestions

---

## 3. Non-Functional Requirements

### 3.1 Performance
- Dashboard loads within 2 seconds
- AI content generation completes within 10 seconds
- Real-time progress updates
- Efficient data fetching and caching

### 3.2 Scalability
- Support for multiple concurrent users
- Efficient database queries with indexing
- Serverless architecture for auto-scaling

### 3.3 Security
- Secure authentication and authorization
- Environment variable protection for API keys
- SQL injection prevention via parameterized queries
- XSS protection in user inputs

### 3.4 Usability
- Responsive design for all device sizes
- Intuitive navigation and UI
- Clear visual feedback for user actions
- Accessible color schemes and contrast

### 3.5 Reliability
- 99.9% uptime target
- Error handling and graceful degradation
- Data backup and recovery mechanisms
- Transaction integrity for critical operations

### 3.6 Maintainability
- TypeScript for type safety
- Modular component architecture
- Clear code documentation
- Consistent coding standards

---

## 4. Technical Requirements

### 4.1 Frontend Stack
- Next.js 16+ with App Router
- React 18+ with TypeScript
- Tailwind CSS for styling
- Lucide React for icons
- Recharts for data visualization

### 4.2 Backend Stack
- Next.js API Routes (serverless functions)
- TypeScript for type safety
- Supabase PostgreSQL database
- Supabase Authentication

### 4.3 AI Integration
- Groq AI SDK
- Mixtral-8x7b-32768 model
- YouTube transcript extraction

### 4.4 Database Schema

#### 4.4.1 Students Table
- id (UUID, primary key)
- name (text)
- email (text, unique)
- created_at, updated_at (timestamps)

#### 4.4.2 Topics Table
- id (text, primary key)
- title, description (text)
- difficulty (enum: easy, medium, hard)
- video_url (text)
- video_duration (integer)
- order_num (integer)
- is_completed (boolean)

#### 4.4.3 Student Progress Table
- id (UUID, primary key)
- student_id (foreign key)
- topic_id (foreign key)
- completion_percentage (integer)
- accuracy (decimal)
- total_time_spent (integer)
- last_studied_at (timestamp)
- status (enum: not_started, in_progress, mastered)
- Unique constraint on (student_id, topic_id)

#### 4.4.4 MCQ Attempts Table
- id (UUID, primary key)
- student_id (foreign key)
- mcq_id (text)
- selected_answer (integer)
- is_correct (boolean)
- time_spent (integer)
- attempted_at (timestamp)

#### 4.4.5 Video Progress Table
- id (UUID, primary key)
- student_id (foreign key)
- topic_id (foreign key)
- watch_percentage (integer)
- last_watched_position (integer)
- total_time_watched (integer)
- completed_at (timestamp, nullable)
- created_at, updated_at (timestamps)
- Unique constraint on (student_id, topic_id)

#### 4.4.6 AI Insights Table
- id (UUID, primary key)
- student_id (foreign key)
- weak_concepts (text array)
- recommended_topics (text array)
- suggested_difficulty (enum)
- personalized_summary (text)
- suggested_practice_questions (integer)
- generated_at (timestamp)

#### 4.4.7 Achievements Table
- id (UUID, primary key)
- student_id (foreign key)
- type (enum: streak, accuracy, completion, time)
- title, description (text)
- icon (text)
- earned_at (timestamp)

---

## 5. API Requirements

### 5.1 Content Generation API
- **Endpoint**: POST /api/generate-content
- **Purpose**: Generate AI-powered educational content
- **Input**: type, topic, difficulty, count, context
- **Output**: Generated content (MCQs, summaries, mindmaps, explanations)

### 5.2 Agent Analysis API
- **Endpoint**: POST /api/agent-analysis
- **Purpose**: Analyze student performance and generate insights
- **Input**: studentId, performance data, recent activity
- **Output**: AI insights (weak concepts, recommendations, summary)

### 5.3 Save Results API
- **Endpoint**: POST /api/save-results
- **Purpose**: Save MCQ attempts and update progress
- **Input**: studentId, mcqId, selectedAnswer, isCorrect, timeSpent
- **Output**: Success confirmation

### 5.4 Video Progress API
- **Endpoint**: POST /api/video-progress
- **Purpose**: Update video watch progress
- **Input**: studentId, topicId, watchPercentage, lastPosition, timeWatched
- **Output**: Updated progress record

### 5.5 Student Progress API
- **Endpoint**: POST /api/student-progress
- **Purpose**: Update overall topic progress
- **Input**: studentId, topicId, completionPercentage, accuracy, status
- **Output**: Updated progress record

---

## 6. User Stories

### 6.1 As a Student
- I want to see my overall learning progress so I can track my improvement
- I want personalized recommendations so I can focus on weak areas
- I want to practice MCQs at different difficulty levels so I can build mastery
- I want to watch educational videos so I can learn concepts visually
- I want to see my learning streak so I stay motivated
- I want to earn achievements so I feel rewarded for my efforts

### 6.2 As an Educator
- I want to track student performance so I can identify struggling students
- I want AI-generated content so I can provide diverse practice materials
- I want analytics on video engagement so I can improve content
- I want to see accuracy trends so I can adjust teaching strategies

### 6.3 As a Self-Learner
- I want adaptive difficulty so I'm always appropriately challenged
- I want AI insights so I understand my learning patterns
- I want to curate courses from YouTube videos so I can learn from any source
- I want detailed analytics so I can optimize my study habits

---

## 7. Acceptance Criteria

### 7.1 Dashboard Display
- Dashboard loads successfully with all sections visible
- Statistics display accurate real-time data
- Charts render correctly with proper data visualization
- Refresh functionality updates all metrics

### 7.2 Progress Tracking
- Topic progress updates after MCQ attempts
- Video progress saves on pause/completion
- Accuracy calculations are mathematically correct
- Time tracking is accurate within 1-second precision

### 7.3 AI Features
- Content generation completes within 10 seconds
- Generated MCQs are relevant to the topic
- AI insights are personalized and actionable
- Recommendations align with performance data

### 7.4 Gamification
- Streaks increment correctly for consecutive days
- Achievements unlock based on defined criteria
- Visual feedback appears immediately on unlock
- Streak resets after missed days

### 7.5 Responsive Design
- Dashboard is fully functional on mobile devices
- Charts adapt to screen size
- Navigation is accessible on all devices
- Text remains readable at all breakpoints

---

## 8. Future Enhancements

### 8.1 Planned Features
- Peer comparison and leaderboards
- Social learning features (study groups, forums)
- Advanced analytics (learning velocity, retention curves)
- Mobile native applications
- Offline mode support
- Multi-language support
- Custom course creation by educators
- Integration with external LMS platforms

### 8.2 AI Enhancements
- Predictive performance modeling
- Automated difficulty adjustment
- Natural language question answering
- Voice-based learning interactions
- Personalized study schedule generation

---

## 9. Constraints & Assumptions

### 9.1 Constraints
- Requires internet connectivity for AI features
- Groq API rate limits apply
- Supabase free tier limitations
- YouTube video availability dependency

### 9.2 Assumptions
- Users have basic computer literacy
- Users have access to modern web browsers
- Video content is publicly accessible
- Users are motivated to learn programming

---

## 10. Success Metrics

### 10.1 User Engagement
- Daily active users
- Average session duration
- Learning streak retention rate
- Video completion rate

### 10.2 Learning Outcomes
- Average accuracy improvement over time
- Topic completion rate
- Time to mastery per topic
- MCQ attempt frequency

### 10.3 System Performance
- API response times
- Error rates
- AI generation success rate
- Database query performance

---

**Document Version**: 1.0  
**Last Updated**: February 15, 2026  
**Status**: Active Development
