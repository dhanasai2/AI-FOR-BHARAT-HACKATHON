# SovreignyX Platform - System Design Document

## 1. Document Information

**Project Name**: SovreignyX  
**Version**: 1.0.0  
**Last Updated**: February 6, 2026  
**Authors**: Development Team  
**Status**: Active Development

## 2. Executive Summary

SovreignyX is a dual-node platform consisting of:
1. **Scion** - Student application for AI-powered learning and career development
2. **Sovereign** - Company application for talent discovery and verified recruitment

The platform uses a microservices-inspired architecture with Flutter for cross-platform mobile/web clients, Django REST Framework for backend APIs, Supabase for real-time data, and Groq AI for intelligent features.

## 3. Architecture Overview

### 3.1 High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        CLIENT TIER                                   │
│  ┌──────────────────────────┐    ┌──────────────────────────┐      │
│  │   ⚔️ SCION APPLICATION   │    │  🏰 SOVEREIGN APPLICATION │      │
│  │   (Flutter 3.7.2)         │    │   (Flutter 3.7.2)         │      │
│  │                           │    │                           │      │
│  │  • Student Dashboard      │    │  • Company Dashboard      │      │
│  │  • AI Chat Interface      │    │  • Talent Radar           │      │
│  │  • Course Viewer          │    │  • Proctoring Monitor     │      │
│  │  • Code Editor            │    │  • ATS Pipeline           │      │
│  │  • Job Board              │    │  • Analytics Panel        │      │
│  │  • Social Feed            │    │  • Assessment Builder     │      │
│  └────────────┬─────────────┘    └────────────┬─────────────┘      │
└───────────────┼──────────────────────────────────┼──────────────────┘
                │                                  │
                │    REST API (HTTPS)              │
                │    WebSocket (WSS)               │
                └──────────────┬───────────────────┘
                               │
┌──────────────────────────────┼──────────────────────────────────────┐
│                    ORCHESTRATION TIER                                │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              Django REST Framework (4.2+)                     │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────────────────┐ │  │
│  │  │ API Gateway│  │Auth Service│  │ Notification Engine    │ │  │
│  │  └────────────┘  └────────────┘  └────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              Django Channels + Daphne (ASGI)                  │  │
│  │  • WebSocket Handler  • Real-time Proctoring                 │  │
│  │  • Live Video Stream  • Event Broadcasting                   │  │
│  └──────────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                   BUSINESS LOGIC LAYER                        │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │  │
│  │  │Code Execution│  │Web Generation│  │Portfolio Builder │   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘   │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │  │
│  │  │AI Proctoring │  │Email Service │  │Course Generator  │   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────────┘   │  │
│  └──────────────────────────────────────────────────────────────┘  │
└──────────────────────────────┬───────────────────────────────────────┘
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
┌───────▼─────────┐  ┌─────────▼────────┐  ┌────────▼──────────┐
│  💾 SUPABASE    │  │  🔥 REDIS        │  │  🤖 GROQ API      │
│  (PostgreSQL)   │  │  (Cache/Queue)   │  │  (Llama-3)        │
│                 │  │                  │  │                   │
│  • Users        │  │  • Sessions      │  │  • Text Gen       │
│  • Courses      │  │  • Task Queue    │  │  • Vision AI      │
│  • Jobs         │  │  • Channel Layer │  │  • Chat           │
│  • Applications │  │  • Rate Limiting │  │  • Code Analysis  │
│  • Real-time    │  │                  │  │                   │
│    Subscriptions│  │                  │  │                   │
└─────────────────┘  └──────────────────┘  └───────────────────┘
         │                     │                      │
         │                     │                      │
┌────────▼─────────────────────▼──────────────────────▼──────────┐
│                    EXTERNAL SERVICES                            │
│  • GitHub API  • YouTube API  • Gmail SMTP  • Firebase Hosting │
└─────────────────────────────────────────────────────────────────┘
```


### 3.2 Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Flutter 3.7.2 | Cross-platform mobile/web UI |
| | Dart 3.5.0 | Programming language |
| | Provider Pattern | State management |
| | Dio/HTTP | API communication |
| **Backend** | Django 4.2+ | Web framework |
| | Django REST Framework | RESTful API |
| | Daphne | ASGI server for WebSocket |
| | Django Channels | WebSocket support |
| | Celery | Async task queue (future) |
| **Database** | Supabase (PostgreSQL) | Primary database with real-time |
| | SQLite | Development database |
| | Redis | Caching & channel layers |
| **AI/ML** | Groq (Llama-3-70B) | Text generation |
| | Groq Vision (Llama-3.2-90B) | Image analysis |
| **Storage** | Local Media Directory | File storage (dev) |
| | AWS S3 | File storage (production) |
| **Hosting** | Firebase Hosting | Web app hosting |
| | PythonAnywhere | Backend hosting (dev) |
| | AWS EC2 | Backend hosting (production) |
| **External APIs** | GitHub API | Repository data |
| | YouTube Data API v3 | Video search |
| | Google Sign-In | OAuth authentication |
| | Gmail SMTP | Email notifications |

### 3.3 Design Principles

1. **Modularity**: Separate concerns into distinct modules (auth, courses, proctoring, etc.)
2. **Scalability**: Design for horizontal scaling with stateless services
3. **Security**: Implement defense-in-depth with multiple security layers
4. **Performance**: Optimize for low latency and high throughput
5. **Reliability**: Implement graceful degradation and error recovery
6. **Maintainability**: Use clean code practices and comprehensive documentation

## 4. Component Design

### 4.1 Scion (Student Application)

#### 4.1.1 Architecture Pattern
- **Pattern**: MVVM (Model-View-ViewModel) with Provider
- **State Management**: Provider for reactive state updates
- **Navigation**: Named routes with route guards for authentication

#### 4.1.2 Key Screens & Components

**Dashboard Screen**
- Purpose: Central hub for student activities
- Components:
  - XP Progress Bar
  - Daily Streak Counter
  - Quick Actions (Start Learning, Take Quiz, Join Contest)
  - Recommended Courses Widget
  - Recent Activity Feed
- State: User profile, gamification stats, notifications

**AI Chat Screen**
- Purpose: Context-aware academic assistance
- Components:
  - Message List (scrollable)
  - Input Field with send button
  - Code Block Renderer
  - Typing Indicator
- State: Chat history, current message, loading state
- API: POST /api/ai/chat with streaming support

**Course Detail Screen**
- Purpose: Display course structure and content
- Components:
  - Course Header (title, instructor, rating)
  - Module List (expandable)
  - Lesson Cards (video thumbnail, duration, completion status)
  - Enroll/Continue Button
- State: Course data, enrollment status, progress
- API: GET /api/courses/{id}

**Code Editor Screen**
- Purpose: In-app IDE for coding practice
- Components:
  - Language Selector Dropdown
  - Code Editor (syntax highlighting)
  - Input Panel (stdin)
  - Output Console (stdout/stderr)
  - Run Button
- State: Code, language, input, output, execution status
- API: POST /api/code/execute

**Contest Solve Screen**
- Purpose: Timed coding assessments with proctoring
- Components:
  - Timer Display
  - Problem Statement
  - Code Editor
  - Camera Preview (proctoring)
  - Submit Button
- State: Contest data, time remaining, code, camera stream
- API: POST /api/proctor/start-session, ws/proctor/{session_id}/

**Job Board Screen**
- Purpose: Browse and apply to job postings
- Components:
  - Search Bar with filters
  - Job Cards (title, company, skills, salary)
  - Apply Button
  - Application Status Badge
- State: Job listings, filters, application status
- API: GET /api/jobs/, POST /api/jobs/{id}/apply

#### 4.1.3 Services Layer

**AuthService**
- Methods:
  - `login(email, password)`: Authenticate user
  - `register(email, password, name)`: Create account
  - `logout()`: Clear session
  - `resetPassword(email)`: Send reset link
  - `getCurrentUser()`: Get logged-in user
- Storage: Secure storage for auth token

**CourseService**
- Methods:
  - `getCourses()`: Fetch all courses
  - `getCourseById(id)`: Get course details
  - `enrollCourse(id)`: Enroll in course
  - `generateCourse(prompt)`: AI-generate course
  - `trackProgress(courseId, lessonId)`: Update progress
- Cache: Course list with 5-minute TTL

**CodeExecutionService**
- Methods:
  - `executeCode(language, code, input)`: Run code
  - `saveSnippet(language, title, code)`: Save snippet
  - `getSnippets()`: Fetch user snippets
- Timeout: 10 seconds per execution

**ProctorService**
- Methods:
  - `startSession(userId, contestId)`: Initialize proctoring
  - `sendFrame(sessionId, imageData)`: Stream camera frame
  - `recordEvent(sessionId, eventType, data)`: Log event
  - `endSession(sessionId)`: Terminate session
- WebSocket: Persistent connection for real-time streaming

**WebPageGeneratorService**
- Methods:
  - `generatePage(prompt, theme)`: Create web page
  - `modifyPage(projectId, prompt)`: Update existing page
  - `getPageUrl(projectId)`: Get public URL
  - `deletePage(projectId)`: Remove project
- Storage: Generated files in media directory

### 4.2 Sovereign (Company Application)

#### 4.2.1 Architecture Pattern
- **Pattern**: MVVM with Provider
- **State Management**: Provider + ChangeNotifier
- **Navigation**: Bottom navigation with nested routes

#### 4.2.2 Key Screens & Components

**Company Dashboard**
- Purpose: Overview of recruitment activities
- Components:
  - Active Jobs Count
  - Total Applications Count
  - Pending Reviews Count
  - Recent Applications List
  - Quick Actions (Post Job, View Candidates, Create Contest)
- State: Dashboard metrics, recent activity
- API: GET /api/company/dashboard

**Talent Radar Screen**
- Purpose: Discover top-performing students
- Components:
  - Filter Panel (skills, location, experience)
  - Leaderboard Table (rank, name, skills, score)
  - Bookmark Button
  - View Profile Button
- State: Candidate list, filters, bookmarks
- API: GET /api/candidates/leaderboard

**Proctor Screen**
- Purpose: Real-time monitoring of exam sessions
- Components:
  - Session List (active sessions)
  - Live Video Feed
  - Event Timeline (violations, tab switches)
  - Integrity Score Display
  - Flag/Unflag Button
- State: Active sessions, selected session, live frame, events
- WebSocket: ws/proctor/{session_id}/

**Applicant Review Screen**
- Purpose: Review job applications
- Components:
  - Candidate Profile Card
  - Portfolio Link
  - Skills Match Indicator
  - Assessment Results
  - Action Buttons (Shortlist, Reject, Schedule Interview)
- State: Application data, review status
- API: GET /api/applications/{id}, POST /api/applications/{id}/update-status

**Job Dashboard Screen**
- Purpose: Manage job postings
- Components:
  - Job List (title, status, application count)
  - Create Job Button
  - Edit/Close Job Actions
  - Application Pipeline View
- State: Job listings, selected job
- API: GET /api/jobs/, POST /api/jobs/create

**Candidates Screen**
- Purpose: Browse and filter candidates
- Components:
  - Search Bar
  - Filter Chips (skills, experience, location)
  - Candidate Cards (name, skills, portfolio link)
  - Contact Button
- State: Candidate list, filters, search query
- API: GET /api/candidates/

#### 4.2.3 Services Layer

**CompanyService**
- Methods:
  - `getDashboard()`: Fetch dashboard metrics
  - `getProfile()`: Get company profile
  - `updateProfile(data)`: Update company info
- Cache: Dashboard data with 2-minute TTL

**JobService**
- Methods:
  - `getJobs()`: Fetch all jobs
  - `createJob(data)`: Post new job
  - `updateJob(id, data)`: Edit job
  - `closeJob(id)`: Close job posting
  - `getApplications(jobId)`: Get job applications
- Validation: Required fields, salary range

**CandidateService**
- Methods:
  - `getCandidates(filters)`: Search candidates
  - `getCandidateProfile(id)`: Get detailed profile
  - `bookmarkCandidate(id)`: Save candidate
  - `contactCandidate(id, message)`: Send message
- Pagination: 20 candidates per page

**ProctorMonitorService**
- Methods:
  - `getActiveSessions()`: List active proctoring sessions
  - `getSessionDetails(sessionId)`: Get session data
  - `getSessionEvents(sessionId)`: Fetch event timeline
  - `flagSession(sessionId)`: Mark as suspicious
- WebSocket: Subscribe to live updates

**AssessmentService**
- Methods:
  - `createAssessment(data)`: Build custom test
  - `getAssessments()`: Fetch all assessments
  - `assignAssessment(candidateId, assessmentId)`: Send test
  - `getResults(assessmentId)`: View results
- Question Bank: 500+ pre-built questions

### 4.3 Backend Services (Django)

#### 4.3.1 Module Structure

```
code_executor_service/
├── code_executor/          # Project settings
│   ├── settings.py         # Configuration
│   ├── urls.py             # URL routing
│   ├── asgi.py             # ASGI config for WebSocket
│   └── wsgi.py             # WSGI config for HTTP
├── execution/              # Main app
│   ├── models.py           # Database models
│   ├── views.py            # API views
│   ├── serializers.py      # DRF serializers
│   ├── urls.py             # App URLs
│   ├── consumers.py        # WebSocket consumers
│   ├── routing.py          # WebSocket routing
│   ├── ai_proctor.py       # AI proctoring logic
│   ├── prompt_generator_views.py  # Web generation
│   ├── web_generator_views.py     # Structured page gen
│   └── backend_generator_views.py # Backend-enabled gen
├── media/                  # Generated files
│   ├── generated_pages/
│   └── portfolios/
├── manage.py
└── requirements.txt
```

#### 4.3.2 Data Models

**CodeSnippet**
```python
class CodeSnippet(models.Model):
    user = ForeignKey(User)
    language = CharField(choices=LANGUAGE_CHOICES)
    title = CharField(max_length=100)
    code = TextField()
    output = TextField(blank=True)
    created_at = DateTimeField(auto_now_add=True)
    updated_at = DateTimeField(auto_now=True)
```

**ProctorSession**
```python
class ProctorSession(models.Model):
    user_id = CharField(max_length=100)
    contest_id = CharField(max_length=100)
    start_time = DateTimeField(auto_now_add=True)
    updated_at = DateTimeField(auto_now=True)
    is_active = BooleanField(default=True)
    live_frame = TextField(blank=True)  # Base64 image
```

**ProctorEvent**
```python
class ProctorEvent(models.Model):
    session = ForeignKey(ProctorSession)
    event_type = CharField(choices=EVENT_TYPES)
    timestamp = DateTimeField(auto_now_add=True)
    description = TextField(blank=True)
    image_data = TextField(blank=True)  # Base64
    code_content = TextField(blank=True)
    is_suspicious = BooleanField(default=False)
```

**AIProctorAnalysis**
```python
class AIProctorAnalysis(models.Model):
    event = ForeignKey(ProctorEvent)
    analysis_type = CharField(choices=ANALYSIS_TYPES)
    is_suspicious = BooleanField(default=False)
    confidence = FloatField(default=0.0)  # 0-100
    anomalies = JSONField(default=list)
    details = JSONField(default=dict)
    timestamp = DateTimeField(auto_now_add=True)
```

**EmailLog**
```python
class EmailLog(models.Model):
    recipient = EmailField()
    subject = CharField(max_length=255)
    body = TextField()
    status = CharField(default='PENDING')  # PENDING, SENT, FAILED
    error_message = TextField(blank=True)
    created_at = DateTimeField(auto_now_add=True)
```

**ProjectResult**
```python
class ProjectResult(models.Model):
    project_id = CharField(max_length=100)
    output = TextField(blank=True)
    error = TextField(blank=True)
    created_at = DateTimeField(auto_now_add=True)
```


#### 4.3.3 API Design

**Authentication Endpoints**
```
POST /api/auth/register
Request: {email, password, name}
Response: {user_id, token, message}

POST /api/auth/login
Request: {email, password}
Response: {user_id, token, name, email}

POST /api/auth/logout
Headers: Authorization: Token <token>
Response: {message}
```

**Code Execution Endpoints**
```
POST /api/code/execute/
Request: {language, code, input}
Response: {output, error, statusCode}

POST /api/code/snippets/save/
Request: {language, title, code, output}
Response: {id, message}

GET /api/code/snippets/
Headers: Authorization: Token <token>
Response: {snippets: [{id, language, title, code, created_at}]}
```

**Web Generation Endpoints**
```
POST /api/code/create-page/
Request: {page_type, fields, theme, validation_rules, submit_endpoint, project_name}
Response: {success, project_id, web_url, metadata}

POST /api/code/create-page-from-prompt/
Request: {prompt, theme, project_name}
Response: {success, project_id, web_url, metadata, linked_pages}

POST /api/code/modify-page/
Request: {project_id, prompt}
Response: {success, project_id, message, linked_pages}

DELETE /api/code/delete-page/<project_id>/
Response: {success, message}

GET /api/code/page-url/<project_id>/
Response: {web_url}

GET /api/code/list-projects/
Response: {projects: [{project_id, name, created_at, web_url}]}
```

**Portfolio Endpoints**
```
POST /api/code/generate-portfolio/
Request: {name, bio, skills, interests, projects, social_links, github_username}
Response: {success, portfolio_url, message}
```

**Proctoring Endpoints**
```
POST /api/code/start-proctor-session/
Request: {user_id, contest_id}
Response: {session_id, status}

POST /api/code/record-proctor-event/
Request: {session_id, event_type, description, image_data, code_content}
Response: {event_id, status}

POST /api/code/update-live-stream/
Request: {session_id, image_data}
Response: {status}

GET /api/code/list-proctor-sessions/
Response: {sessions: [{id, user_id, contest_id, latest_frame, latest_code, is_flagged}]}

POST /api/code/end-proctor-session/
Request: {session_id}
Response: {status, message}

GET /api/code/get-session-snapshots/<session_id>/
Response: {events: [{id, event_type, timestamp, image_data, is_suspicious}]}
```

**Email Endpoints**
```
POST /api/code/send-email/
Request: {recipient, subject, body}
Response: {status, message}
```

**WebSocket Endpoints**
```
ws/proctor/<session_id>/
Messages:
  - Binary: Camera frames (JPEG/PNG base64)
  - JSON: {type: "TAB_SWITCH", description: "..."}
```

#### 4.3.4 Business Logic Components

**Code Execution Engine**
```python
LANGUAGE_CONFIGS = {
    'python': {'extension': '.py', 'command': ['python']},
    'javascript': {'extension': '.js', 'command': ['node']},
    'java': {'extension': '.java', 'compile': ['javac'], 'run': ['java']},
    'c': {'extension': '.c', 'compile': ['gcc', '-o'], 'run': ['./']},
    'cpp': {'extension': '.cpp', 'compile': ['g++', '-o'], 'run': ['./']},
    'dart': {'extension': '.dart', 'command': ['dart']},
    'go': {'extension': '.go', 'command': ['go', 'run']},
    'rust': {'extension': '.rs', 'compile': ['rustc'], 'run': ['./']},
    'ruby': {'extension': '.rb', 'command': ['ruby']},
    'php': {'extension': '.php', 'command': ['php']},
}

def execute_code(language, code, input_data):
    # 1. Create temporary directory
    temp_dir = tempfile.mkdtemp()
    
    # 2. Write code to file
    file_path = os.path.join(temp_dir, f"code{config['extension']}")
    with open(file_path, 'w') as f:
        f.write(code)
    
    # 3. Compile if necessary
    if 'compile' in config:
        compile_result = run_process(config['compile'] + [file_path], timeout=10)
        if compile_result['error']:
            return {'output': '', 'error': compile_result['error'], 'statusCode': 400}
    
    # 4. Execute
    run_command = config['command'] + [file_path]
    result = run_process(run_command, input_data=input_data, timeout=10)
    
    # 5. Cleanup
    shutil.rmtree(temp_dir)
    
    return {'output': result['output'], 'error': result['error'], 'statusCode': 200}
```

**AI Web Generation Engine**
```python
def generate_page_from_prompt(prompt, theme='dark', project_name=None):
    # 1. Construct AI prompt
    system_prompt = """
    You are an expert web developer. Generate a complete, modern website based on the user's request.
    
    DESIGN REQUIREMENTS:
    - Use glassmorphism effects
    - Include GSAP animations
    - Responsive mobile-first design
    - Modern color gradients
    - Professional typography
    
    OUTPUT FORMAT (JSON):
    {
      "pages": [
        {
          "filename": "index.html",
          "content": "<html>...</html>"
        },
        {
          "filename": "style.css",
          "content": "body { ... }"
        },
        {
          "filename": "script.js",
          "content": "document.addEventListener..."
        }
      ]
    }
    """
    
    # 2. Call Groq API
    response = groq_client.chat.completions.create(
        model="llama-3.3-70b-versatile",
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": prompt}
        ],
        temperature=0.7,
        max_tokens=8000,
        timeout=120
    )
    
    # 3. Parse response
    ai_response = response.choices[0].message.content
    pages_data = json.loads(ai_response)
    
    # 4. Create project directory
    project_id = str(uuid.uuid4())
    project_dir = os.path.join(MEDIA_ROOT, 'generated_pages', project_id)
    os.makedirs(project_dir, exist_ok=True)
    
    # 5. Write files
    for page in pages_data['pages']:
        file_path = os.path.join(project_dir, page['filename'])
        with open(file_path, 'w') as f:
            f.write(page['content'])
    
    # 6. Detect and generate linked pages
    linked_pages = detect_and_generate_linked_pages(pages_data['pages'][0]['content'], project_id)
    
    # 7. Replace links in HTML
    if linked_pages:
        for page_info in linked_pages:
            html_content = html_content.replace(
                f'href="{page_info["original_link"]}"',
                f'href="{page_info["web_url"]}"'
            )
    
    # 8. Save metadata
    metadata = {
        'project_id': project_id,
        'name': project_name or 'Untitled Project',
        'created_at': datetime.now().isoformat(),
        'web_url': f'{BASE_URL}/media/generated_pages/{project_id}/index.html'
    }
    save_project_metadata(metadata)
    
    return metadata
```

**AI Proctoring Analyzer**
```python
class AIProctorAnalyzer:
    def __init__(self, api_key):
        self.client = Groq(api_key=api_key)
    
    def analyze_frame(self, image_base64):
        prompt = """
        Analyze this exam proctoring image and detect:
        1. Number of faces (should be exactly 1)
        2. Gaze direction (should be looking at screen)
        3. Prohibited objects (phones, books, notes, other people)
        4. Background activity (movement, distractions)
        
        Return JSON:
        {
          "is_suspicious": boolean,
          "confidence": 0-100,
          "anomalies": ["list of issues"],
          "details": {
            "face_count": int,
            "gaze_direction": "forward/away",
            "objects_detected": ["list"],
            "background_activity": "description"
          }
        }
        """
        
        try:
            response = self.client.chat.completions.create(
                model="llama-3.2-90b-vision-preview",
                messages=[
                    {
                        "role": "user",
                        "content": [
                            {"type": "text", "text": prompt},
                            {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{image_base64}"}}
                        ]
                    }
                ],
                temperature=0.3,
                max_tokens=500,
                timeout=10
            )
            
            result = json.loads(response.choices[0].message.content)
            return result
        
        except Exception as e:
            # Fallback to mock analysis
            return {
                "is_suspicious": False,
                "confidence": 0,
                "anomalies": [],
                "details": {"error": str(e)}
            }
```

**WebSocket Consumer (Proctoring)**
```python
class ProctorConsumer(AsyncWebsocketConsumer):
    async def connect(self):
        self.session_id = self.scope['url_route']['kwargs']['session_id']
        self.room_group_name = f'proctor_{self.session_id}'
        
        # Join room group
        await self.channel_layer.group_add(
            self.room_group_name,
            self.channel_name
        )
        
        await self.accept()
    
    async def disconnect(self, close_code):
        # Leave room group
        await self.channel_layer.group_discard(
            self.room_group_name,
            self.channel_name
        )
    
    async def receive(self, text_data=None, bytes_data=None):
        if bytes_data:
            # Binary frame data
            await self.channel_layer.group_send(
                self.room_group_name,
                {
                    'type': 'proctor_frame',
                    'frame': bytes_data
                }
            )
        elif text_data:
            # JSON event data
            data = json.loads(text_data)
            await self.channel_layer.group_send(
                self.room_group_name,
                {
                    'type': 'proctor_event',
                    'event': data
                }
            )
    
    async def proctor_frame(self, event):
        # Send frame to WebSocket
        await self.send(bytes_data=event['frame'])
    
    async def proctor_event(self, event):
        # Send event to WebSocket
        await self.send(text_data=json.dumps(event['event']))
```

## 5. Data Flow Diagrams

### 5.1 Dynamic Curriculum Generation Flow

```
┌─────────┐
│  User   │
└────┬────┘
     │ 1. "I want to learn Quantum Computing"
     ▼
┌─────────────┐
│   Scion     │
│   (Flutter) │
└────┬────────┘
     │ 2. POST /api/courses/generate
     ▼
┌─────────────────────┐
│  Django API         │
│  (Course Service)   │
└────┬────────────────┘
     │ 3. Construct AI prompt
     ▼
┌─────────────────────┐
│  Groq API           │
│  (Llama-3-70B)      │
└────┬────────────────┘
     │ 4. Generate course structure
     │    {course, modules[], lessons[]}
     ▼
┌─────────────────────┐
│  Django API         │
│  (YouTube Service)  │
└────┬────────────────┘
     │ 5. Parallel video fetching
     │    for each module
     ▼
┌─────────────────────┐
│  YouTube Data API   │
└────┬────────────────┘
     │ 6. Return video IDs + metadata
     ▼
┌─────────────────────┐
│  Supabase           │
│  (PostgreSQL)       │
└────┬────────────────┘
     │ 7. INSERT course + modules + videos
     │ 8. Real-time sync (WebSocket)
     ▼
┌─────────────┐
│   Scion     │
│   (Flutter) │
└────┬────────┘
     │ 9. Render interactive UI
     ▼
┌─────────┐
│  User   │ "Your course is ready! 🎉"
└─────────┘
```

### 5.2 Sentinel Proctoring Flow

```
┌──────────┐
│ Sovereign│ 1. Deploy assessment
│ (Company)│
└────┬─────┘
     │ 2. POST /api/assessments/deploy
     ▼
┌─────────────┐
│  Supabase   │ 3. Store assessment config
└────┬────────┘
     │ 4. Real-time sync
     ▼
┌─────────────┐
│   Scion     │ 5. Notification: "New assessment"
│  (Student)  │
└────┬────────┘
     │ 6. Start assessment
     │ 7. POST /api/proctor/start-session
     ▼
┌─────────────────────┐
│  Django API         │ 8. Create ProctorSession
│  (Proctor Service)  │
└────┬────────────────┘
     │ 9. Return session_id
     ▼
┌─────────────┐
│   Scion     │ 10. Lock screen (fullscreen)
│  (Student)  │ 11. Activate camera
└────┬────────┘
     │ 12. Every 2 seconds:
     │     Capture frame
     ▼
┌─────────────────────┐
│  WebSocket          │ 13. ws/proctor/{session_id}/
│  (Django Channels)  │     Send binary frame
└────┬────────────────┘
     │ 14. Broadcast to group
     ▼
┌──────────┐
│ Sovereign│ 15. Receive live frame
│ (Company)│ 16. Display in monitor
└──────────┘

     ┌─────────────┐
     │   Scion     │ 17. POST /api/proctor/record-event
     │  (Student)  │     {event_type: "FRAME", image_data}
     └────┬────────┘
          │ 18. Store event in DB
          ▼
     ┌─────────────────────┐
     │  Django API         │ 19. Trigger AI analysis
     │  (AI Proctor)       │
     └────┬────────────────┘
          │ 20. Call Groq Vision API
          ▼
     ┌─────────────────────┐
     │  Groq Vision API    │ 21. Analyze frame
     │  (Llama-3.2-90B)    │     Detect anomalies
     └────┬────────────────┘
          │ 22. Return analysis
          │     {is_suspicious, confidence, anomalies}
          ▼
     ┌─────────────────────┐
     │  Django API         │ 23. Store AIProctorAnalysis
     │  (AI Proctor)       │ 24. If suspicious: flag session
     └────┬────────────────┘
          │ 25. Real-time sync
          ▼
     ┌──────────┐
     │ Sovereign│ 26. Display alert
     │ (Company)│     "⚠️ Suspicious activity detected"
     └──────────┘

     ┌─────────────┐
     │   Scion     │ 27. Submit answers
     │  (Student)  │ 28. POST /api/proctor/end-session
     └────┬────────┘
          │ 29. Calculate integrity score
          ▼
     ┌─────────────────────┐
     │  Django API         │ 30. Generate PDF report
     │  (Proctor Service)  │
     └────┬────────────────┘
          │ 31. Store results
          ▼
     ┌─────────────┐
     │  Supabase   │
     └────┬────────┘
          │ 32. Real-time sync
          ▼
     ┌──────────┐
     │ Sovereign│ 33. View results + integrity score
     │ (Company)│
     └──────────┘
```

### 5.3 Job Application Workflow

```
┌──────────┐
│ Sovereign│ 1. Post job opening
│ (Company)│
└────┬─────┘
     │ 2. POST /api/jobs/create
     ▼
┌─────────────┐
│  Supabase   │ 3. INSERT job
└────┬────────┘
     │ 4. Real-time sync
     ▼
┌─────────────┐
│   Scion     │ 5. Job appears on board
│  (Student)  │
└────┬────────┘
     │ 6. Browse jobs
     │ 7. Filter by skills
     ▼
┌─────────────┐
│   Scion     │ 8. Click "Apply"
│  (Student)  │ 9. POST /api/jobs/{id}/apply
└────┬────────┘
     │ 10. {user_id, job_id, portfolio_url}
     ▼
┌─────────────┐
│  Supabase   │ 11. INSERT application
└────┬────────┘
     │ 12. Real-time sync
     ▼
┌──────────┐
│ Sovereign│ 13. Notification: "New application"
│ (Company)│ 14. View candidate profile
└────┬─────┘
     │ 15. Review portfolio
     │ 16. Check skills match
     ▼
┌──────────┐
│ Sovereign│ 17. Shortlist candidate
│ (Company)│ 18. POST /api/applications/{id}/update-status
└────┬─────┘
     │ 19. {status: "SCREENING"}
     ▼
┌─────────────┐
│  Supabase   │ 20. UPDATE application
└────┬────────┘
     │ 21. Real-time sync
     ▼
┌─────────────┐
│   Scion     │ 22. Notification: "Application shortlisted"
│  (Student)  │
└─────────────┘

┌──────────┐
│ Sovereign│ 23. Send assessment
│ (Company)│ 24. POST /api/assessments/assign
└────┬─────┘
     │ 25. {candidate_id, assessment_id}
     ▼
┌─────────────┐
│  Supabase   │ 26. INSERT assessment_assignment
└────┬────────┘
     │ 27. Real-time sync
     ▼
┌─────────────┐
│   Scion     │ 28. Notification: "New assessment"
│  (Student)  │ 29. Take test (with proctoring)
└────┬────────┘
     │ 30. Submit answers
     ▼
┌─────────────────────┐
│  Django API         │ 31. Auto-grade
│  (Assessment)       │ 32. Calculate score
└────┬────────────────┘
     │ 33. Store results
     ▼
┌─────────────┐
│  Supabase   │
└────┬────────┘
     │ 34. Real-time sync
     ▼
┌──────────┐
│ Sovereign│ 35. View results + integrity score
│ (Company)│ 36. If pass: Schedule interview
└────┬─────┘
     │ 37. POST /api/interviews/schedule
     ▼
┌─────────────────────┐
│  Email Service      │ 38. Send interview invite
│  (Gmail SMTP)       │
└────┬────────────────┘
     │ 39. Email sent
     ▼
┌─────────────┐
│   Scion     │ 40. Notification: "Interview scheduled"
│  (Student)  │
└─────────────┘
```


## 6. Security Architecture

### 6.1 Authentication & Authorization

**Token-Based Authentication**
- JWT tokens stored in secure storage (Flutter Secure Storage)
- Token expiration: 24 hours
- Refresh token mechanism for seamless re-authentication
- Token validation on every API request

**Role-Based Access Control (RBAC)**
```
Roles:
- STUDENT: Access to Scion features
- COMPANY: Access to Sovereign features
- ADMIN: Full system access
- INSTRUCTOR: Course creation and management

Permissions:
- students.view_courses
- students.enroll_courses
- students.take_assessments
- companies.post_jobs
- companies.view_candidates
- companies.create_assessments
- admins.manage_users
- admins.view_analytics
```

**Row-Level Security (Supabase)**
```sql
-- Students can only view their own data
CREATE POLICY "Students view own data"
ON applications
FOR SELECT
USING (auth.uid() = user_id);

-- Companies can only view applications for their jobs
CREATE POLICY "Companies view own applications"
ON applications
FOR SELECT
USING (job_id IN (SELECT id FROM jobs WHERE company_id = auth.uid()));
```

### 6.2 Code Execution Security

**Isolation Mechanisms**
1. **Temporary Directory**: Each execution in isolated temp directory
2. **No Network Access**: Executed code cannot make network requests
3. **Timeout Protection**: 10-second hard limit
4. **Resource Limits**: CPU and memory constraints (future)
5. **Sandboxing**: Docker containers for production (future)

**Input Sanitization**
```python
def sanitize_code(code):
    # Remove dangerous imports
    dangerous_patterns = [
        r'import\s+os',
        r'import\s+subprocess',
        r'import\s+sys',
        r'__import__',
        r'eval\(',
        r'exec\(',
    ]
    
    for pattern in dangerous_patterns:
        if re.search(pattern, code):
            raise SecurityError(f"Dangerous pattern detected: {pattern}")
    
    return code
```

### 6.3 Data Protection

**Encryption**
- **At Rest**: Database encryption (Supabase default)
- **In Transit**: HTTPS/TLS 1.3 for all API calls
- **Sensitive Data**: Bcrypt for passwords, AES-256 for PII

**Data Masking**
```python
def mask_email(email):
    username, domain = email.split('@')
    return f"{username[:2]}***@{domain}"

def mask_phone(phone):
    return f"***-***-{phone[-4:]}"
```

**GDPR Compliance**
- User consent for data collection
- Right to access: Export user data as JSON
- Right to erasure: Delete account with data purging
- Data portability: Download all user data

### 6.4 API Security

**Rate Limiting**
```python
# Django REST Framework Throttling
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle'
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/hour',
        'user': '1000/hour',
        'code_execution': '50/hour',
        'ai_generation': '20/hour',
    }
}
```

**CSRF Protection**
- CSRF tokens for all state-changing requests
- SameSite cookies
- Origin validation

**CORS Configuration**
```python
CORS_ALLOWED_ORIGINS = [
    "https://scionn.web.app",
    "https://sovereignsystem.web.app",
]

CORS_ALLOW_CREDENTIALS = True
```

**Input Validation**
```python
from rest_framework import serializers

class CodeExecutionSerializer(serializers.Serializer):
    language = serializers.ChoiceField(choices=LANGUAGE_CHOICES)
    code = serializers.CharField(max_length=10000)
    input = serializers.CharField(max_length=1000, required=False)
    
    def validate_code(self, value):
        if len(value) > 10000:
            raise serializers.ValidationError("Code too long")
        return sanitize_code(value)
```

### 6.5 Proctoring Security

**Privacy Considerations**
- Camera access only during assessments
- Explicit user consent before activation
- Temporary storage of frames (30 days)
- Encrypted transmission of video data

**Integrity Verification**
```python
def calculate_integrity_score(session_id):
    events = ProctorEvent.objects.filter(session_id=session_id)
    
    total_events = events.count()
    suspicious_events = events.filter(is_suspicious=True).count()
    
    if total_events == 0:
        return 0
    
    integrity_score = ((total_events - suspicious_events) / total_events) * 100
    return round(integrity_score, 2)
```

## 7. Performance Optimization

### 7.1 Frontend Optimization

**Lazy Loading**
```dart
// Lazy load screens
final routes = {
  '/dashboard': (context) => DashboardScreen(),
  '/courses': (context) => CoursesScreen(),
  '/code-editor': (context) => CodeEditorScreen(),
};

// Lazy load images
CachedNetworkImage(
  imageUrl: course.thumbnail,
  placeholder: (context, url) => CircularProgressIndicator(),
  errorWidget: (context, url, error) => Icon(Icons.error),
)
```

**State Management Optimization**
```dart
// Use ChangeNotifier for efficient updates
class CourseProvider extends ChangeNotifier {
  List<Course> _courses = [];
  
  void addCourse(Course course) {
    _courses.add(course);
    notifyListeners(); // Only rebuild dependent widgets
  }
}
```

**Image Compression**
```dart
// Compress images before upload
final compressedImage = await FlutterImageCompress.compressWithFile(
  file.absolute.path,
  quality: 70,
  minWidth: 1024,
  minHeight: 1024,
);
```

### 7.2 Backend Optimization

**Database Query Optimization**
```python
# Use select_related for foreign keys
courses = Course.objects.select_related('instructor').all()

# Use prefetch_related for many-to-many
courses = Course.objects.prefetch_related('modules__lessons').all()

# Add database indexes
class Course(models.Model):
    title = models.CharField(max_length=200, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True, db_index=True)
```

**Caching Strategy**
```python
from django.core.cache import cache

def get_courses():
    cache_key = 'courses_list'
    courses = cache.get(cache_key)
    
    if courses is None:
        courses = Course.objects.all()
        cache.set(cache_key, courses, timeout=300)  # 5 minutes
    
    return courses
```

**Async Task Queue (Celery)**
```python
from celery import shared_task

@shared_task
def generate_course_async(prompt, user_id):
    # Long-running AI generation
    course_data = call_groq_api(prompt)
    save_course(course_data, user_id)
    send_notification(user_id, "Course ready!")
```

**Connection Pooling**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'CONN_MAX_AGE': 600,  # Connection pooling
        'OPTIONS': {
            'connect_timeout': 10,
        }
    }
}
```

### 7.3 WebSocket Optimization

**Binary Frame Transmission**
```python
# Send frames as binary instead of base64 JSON
await self.send(bytes_data=frame_bytes)  # Faster than JSON
```

**Frame Rate Throttling**
```dart
// Limit frame rate to 2 FPS
Timer.periodic(Duration(milliseconds: 500), (timer) {
  captureAndSendFrame();
});
```

**Compression**
```python
import zlib

# Compress frame before sending
compressed_frame = zlib.compress(frame_bytes, level=6)
await self.send(bytes_data=compressed_frame)
```

### 7.4 AI API Optimization

**Prompt Caching**
```python
# Cache similar prompts
def get_cached_ai_response(prompt):
    cache_key = f"ai_response_{hash(prompt)}"
    response = cache.get(cache_key)
    
    if response is None:
        response = call_groq_api(prompt)
        cache.set(cache_key, response, timeout=3600)  # 1 hour
    
    return response
```

**Retry with Exponential Backoff**
```python
import time

def call_groq_api_with_retry(prompt, max_retries=3):
    for attempt in range(max_retries):
        try:
            return groq_client.chat.completions.create(...)
        except RateLimitError:
            if attempt < max_retries - 1:
                wait_time = 2 ** attempt  # 1s, 2s, 4s
                time.sleep(wait_time)
            else:
                raise
```

**Streaming Responses**
```python
# Stream AI responses for better UX
def stream_ai_response(prompt):
    response = groq_client.chat.completions.create(
        model="llama-3.3-70b-versatile",
        messages=[{"role": "user", "content": prompt}],
        stream=True
    )
    
    for chunk in response:
        yield chunk.choices[0].delta.content
```

## 8. Scalability Strategy

### 8.1 Horizontal Scaling

**Load Balancer Configuration (Nginx)**
```nginx
upstream django_backend {
    least_conn;  # Load balancing algorithm
    server django1:8000 weight=1;
    server django2:8000 weight=1;
    server django3:8000 weight=1;
}

server {
    listen 80;
    server_name api.sovereignyx.com;
    
    location / {
        proxy_pass http://django_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

**Stateless Services**
- No session data stored in application servers
- All session data in Redis
- JWT tokens for authentication (no server-side sessions)

### 8.2 Database Scaling

**Read Replicas**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'HOST': 'primary-db.amazonaws.com',
    },
    'replica': {
        'ENGINE': 'django.db.backends.postgresql',
        'HOST': 'replica-db.amazonaws.com',
    }
}

# Route read queries to replica
class Course(models.Model):
    objects = models.Manager()
    
    class Meta:
        db_table = 'courses'
        
# Usage
courses = Course.objects.using('replica').all()  # Read from replica
```

**Database Sharding (Future)**
- Shard by user_id (hash-based)
- Separate databases for students and companies
- Cross-shard queries via application layer

### 8.3 Caching Layers

**Multi-Level Caching**
```
┌─────────────┐
│   Client    │ L1: In-memory cache (Flutter)
└──────┬──────┘
       │
┌──────▼──────┐
│   CDN       │ L2: Edge cache (CloudFront)
└──────┬──────┘
       │
┌──────▼──────┐
│   Redis     │ L3: Distributed cache
└──────┬──────┘
       │
┌──────▼──────┐
│  Database   │ L4: Source of truth
└─────────────┘
```

**Cache Invalidation Strategy**
```python
# Invalidate cache on update
def update_course(course_id, data):
    course = Course.objects.get(id=course_id)
    course.update(**data)
    
    # Invalidate related caches
    cache.delete(f'course_{course_id}')
    cache.delete('courses_list')
    cache.delete(f'user_{course.instructor_id}_courses')
```

### 8.4 CDN Strategy

**Static Asset Distribution**
```
Static Files (CSS, JS, Images):
- CloudFront CDN
- S3 bucket as origin
- Gzip compression
- Browser caching (1 year)

Dynamic Content:
- API responses (no CDN)
- Real-time data (WebSocket)
```

**Media File Optimization**
```python
# Serve media files via CDN
MEDIA_URL = 'https://cdn.sovereignyx.com/media/'
AWS_S3_CUSTOM_DOMAIN = 'cdn.sovereignyx.com'
```

## 9. Monitoring & Observability

### 9.1 Logging Strategy

**Structured Logging**
```python
import logging
import json

logger = logging.getLogger(__name__)

def log_api_request(request, response, duration):
    log_data = {
        'timestamp': datetime.now().isoformat(),
        'method': request.method,
        'path': request.path,
        'status_code': response.status_code,
        'duration_ms': duration,
        'user_id': request.user.id if request.user.is_authenticated else None,
        'ip_address': request.META.get('REMOTE_ADDR'),
    }
    logger.info(json.dumps(log_data))
```

**Log Levels**
- DEBUG: Detailed diagnostic information
- INFO: General informational messages
- WARNING: Warning messages (e.g., rate limit approaching)
- ERROR: Error messages (e.g., API call failed)
- CRITICAL: Critical issues (e.g., database connection lost)

### 9.2 Metrics Collection

**Key Metrics**
```python
from prometheus_client import Counter, Histogram, Gauge

# Request metrics
request_count = Counter('http_requests_total', 'Total HTTP requests', ['method', 'endpoint', 'status'])
request_duration = Histogram('http_request_duration_seconds', 'HTTP request duration')

# Business metrics
active_users = Gauge('active_users_total', 'Total active users')
courses_generated = Counter('courses_generated_total', 'Total courses generated')
code_executions = Counter('code_executions_total', 'Total code executions', ['language'])

# System metrics
database_connections = Gauge('database_connections_active', 'Active database connections')
redis_memory_usage = Gauge('redis_memory_bytes', 'Redis memory usage')
```

**Dashboards (Grafana)**
- API response times (p50, p95, p99)
- Error rates by endpoint
- Active WebSocket connections
- Database query performance
- AI API usage and costs

### 9.3 Error Tracking

**Sentry Integration**
```python
import sentry_sdk
from sentry_sdk.integrations.django import DjangoIntegration

sentry_sdk.init(
    dsn="https://your-sentry-dsn",
    integrations=[DjangoIntegration()],
    traces_sample_rate=0.1,
    send_default_pii=False,
)

# Capture custom errors
try:
    result = execute_code(language, code)
except Exception as e:
    sentry_sdk.capture_exception(e)
    raise
```

**Error Alerting**
- Slack notifications for critical errors
- Email alerts for high error rates
- PagerDuty integration for on-call

### 9.4 Health Checks

**Endpoint Health**
```python
from django.http import JsonResponse

def health_check(request):
    checks = {
        'database': check_database(),
        'redis': check_redis(),
        'groq_api': check_groq_api(),
        'supabase': check_supabase(),
    }
    
    all_healthy = all(checks.values())
    status_code = 200 if all_healthy else 503
    
    return JsonResponse({
        'status': 'healthy' if all_healthy else 'unhealthy',
        'checks': checks,
        'timestamp': datetime.now().isoformat(),
    }, status=status_code)
```

**Uptime Monitoring**
- Pingdom for external monitoring
- Health check every 1 minute
- Alert if downtime > 2 minutes

## 10. Deployment Architecture

### 10.1 Development Environment

```
┌─────────────────────────────────────────┐
│         Developer Machine               │
│  ┌───────────────────────────────────┐ │
│  │  Flutter App (Hot Reload)         │ │
│  │  • Scion (localhost:8080)         │ │
│  │  • Sovereign (localhost:8081)     │ │
│  └───────────────────────────────────┘ │
│  ┌───────────────────────────────────┐ │
│  │  Django Server                    │ │
│  │  • manage.py runserver 0.0.0.0:8000│ │
│  │  • SQLite database                │ │
│  │  • In-memory channel layers      │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

### 10.2 Production Environment

```
┌─────────────────────────────────────────────────────────────┐
│                      AWS Cloud                               │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  CloudFront CDN                                       │  │
│  │  • Static assets (CSS, JS, images)                   │  │
│  │  • Media files (generated pages, portfolios)         │  │
│  └────────────────────┬─────────────────────────────────┘  │
│                       │                                      │
│  ┌────────────────────▼─────────────────────────────────┐  │
│  │  Application Load Balancer (ALB)                      │  │
│  │  • SSL/TLS termination                                │  │
│  │  • Health checks                                      │  │
│  │  • Auto-scaling triggers                              │  │
│  └────────────────────┬─────────────────────────────────┘  │
│                       │                                      │
│  ┌────────────────────▼─────────────────────────────────┐  │
│  │  EC2 Auto Scaling Group                               │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐           │  │
│  │  │ Django 1 │  │ Django 2 │  │ Django 3 │           │  │
│  │  │ (Gunicorn│  │ (Gunicorn│  │ (Gunicorn│           │  │
│  │  │ +Daphne) │  │ +Daphne) │  │ +Daphne) │           │  │
│  │  └──────────┘  └──────────┘  └──────────┘           │  │
│  └──────────────────────────────────────────────────────┘  │
│                       │                                      │
│  ┌────────────────────┼─────────────────────────────────┐  │
│  │                    │                                  │  │
│  │  ┌─────────────────▼──────┐  ┌──────────────────┐   │  │
│  │  │  RDS PostgreSQL        │  │  ElastiCache     │   │  │
│  │  │  • Multi-AZ            │  │  (Redis)         │   │  │
│  │  │  • Read replicas       │  │  • Cluster mode  │   │  │
│  │  │  • Automated backups   │  │  • Persistence   │   │  │
│  │  └────────────────────────┘  └──────────────────┘   │  │
│  │                                                       │  │
│  │  ┌────────────────────────────────────────────────┐ │  │
│  │  │  S3 Buckets                                     │ │  │
│  │  │  • Media files (generated pages, portfolios)   │ │  │
│  │  │  • Backups                                      │ │  │
│  │  │  • Logs                                         │ │  │
│  │  └────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                   External Services                          │
│  • Supabase (PostgreSQL + Real-time)                        │
│  • Groq API (AI inference)                                  │
│  • Firebase Hosting (Flutter web apps)                      │
│  • GitHub API, YouTube API, Gmail SMTP                      │
└─────────────────────────────────────────────────────────────┘
```

### 10.3 CI/CD Pipeline

**GitHub Actions Workflow**
```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: |
          pip install -r requirements.txt
          python manage.py test
  
  build-flutter:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: subosito/flutter-action@v2
      - name: Build web app
        run: |
          cd Scion
          flutter build web
      - name: Deploy to Firebase
        run: firebase deploy --only hosting
  
  deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Deploy to EC2
        run: |
          ssh ec2-user@${{ secrets.EC2_HOST }} << 'EOF'
            cd /var/www/sovereignyx
            git pull origin main
            pip install -r requirements.txt
            python manage.py migrate
            sudo systemctl restart gunicorn
            sudo systemctl restart daphne
          EOF
```

### 10.4 Disaster Recovery

**Backup Strategy**
- Database: Automated daily backups (7-day retention)
- Media files: S3 versioning enabled
- Configuration: Version controlled in Git

**Recovery Time Objective (RTO)**: 4 hours  
**Recovery Point Objective (RPO)**: 24 hours

**Disaster Recovery Plan**
1. Detect failure (monitoring alerts)
2. Assess impact (check health dashboard)
3. Restore from backup (automated scripts)
4. Verify functionality (smoke tests)
5. Resume operations (update DNS if needed)

## 11. Future Enhancements

### 11.1 Phase 2 (Q2 2026)
- iOS app for Scion and Sovereign
- Offline mode for courses (download for offline viewing)
- Video conferencing for interviews (WebRTC integration)
- Advanced analytics with ML predictions
- Multi-language support (i18n for Spanish, French, Hindi)

### 11.2 Phase 3 (Q3 2026)
- Blockchain-based credential verification (NFT certificates)
- VR/AR learning experiences (Unity integration)
- AI-powered career counseling (personalized roadmaps)
- Integration with LinkedIn, Indeed (job sync)
- White-label solution for enterprises

### 11.3 Technical Debt
- Migrate from SQLite to PostgreSQL for development
- Implement Celery for async tasks
- Add comprehensive unit tests (target 80% coverage)
- Refactor monolithic Django app into microservices
- Implement API versioning (v1, v2)

## 12. Glossary

- **Scion**: Student-facing application for learning and career development
- **Sovereign**: Company-facing application for talent discovery and recruitment
- **Sentinel**: AI-powered proctoring system with computer vision
- **Squad**: Team of 2-5 students collaborating on projects
- **XP**: Experience points earned for learning activities
- **Streak**: Consecutive days of learning activity
- **Reel**: Short-form educational video (15-60 seconds)
- **ATS**: Applicant Tracking System for managing recruitment pipeline
- **Groq**: AI inference platform providing Llama models
- **Supabase**: Open-source Firebase alternative with PostgreSQL and real-time subscriptions
- **Daphne**: ASGI server for Django Channels (WebSocket support)
- **Celery**: Distributed task queue for async processing
- **Redis**: In-memory data store for caching and message brokering

## 13. References

- Django Documentation: https://docs.djangoproject.com/
- Flutter Documentation: https://docs.flutter.dev/
- Supabase Documentation: https://supabase.com/docs
- Groq API Documentation: https://console.groq.com/docs
- Django Channels Documentation: https://channels.readthedocs.io/
- YouTube Data API: https://developers.google.com/youtube/v3
- GitHub API: https://docs.github.com/en/rest

---

**Document Version**: 1.0  
**Last Updated**: February 6, 2026  
**Next Review Date**: March 6, 2026  
**Maintained By**: SovreignyX Development Team
