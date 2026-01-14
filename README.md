# AI-Powered To-Do List MVP

A fully functional MVP of an AI-powered to-do list application built with Flask, Jinja2, and SQLite. The app learns from user behavior to predict task priority, recommends optimal focus times, and adjusts reminder tones based on sentiment analysis.

## Features

### Core Task Management
- **Create, Edit, Delete Tasks** - Full CRUD operations with title, description, due date, estimated duration, and importance level
- **Task History Tracking** - Every interaction is logged for AI learning (creation, completion, postponement, edits)
- **Status Management** - Tasks can be pending, completed, or postponed

### AI/ML Modules

#### 1. Priority Prediction Engine (`app/ml/priority.py`)
Calculates dynamic priority scores (0-100) for tasks based on:
- **Deadline Urgency (30%)** - Days until due date, with overdue tasks getting maximum priority
- **User Importance (25%)** - Your assigned 1-5 importance rating
- **Postponement History (20%)** - Tasks you've avoided get boosted priority
- **Estimation Accuracy (15%)** - If you underestimate time, priority is boosted for buffer
- **Task Age (10%)** - Older pending tasks get slight priority increases

Priority Labels:
- **High**: Score ≥ 70
- **Medium**: Score 40-69
- **Low**: Score < 40

#### 2. Sentiment Analysis Module (`app/ml/sentiment.py`)
Analyzes text from task descriptions and daily reflections to determine stress levels:
- Uses TextBlob for NLP sentiment analysis (-1 to +1 polarity)
- Keyword detection for stress-indicating language
- Outputs stress level: Low / Medium / High

**Effect on Reminders:**
- High Stress → Soft, encouraging reminder tone
- Medium Stress → Balanced, informative tone
- Low Stress → Direct, action-oriented tone

#### 3. Focus Time Recommendation Engine (`app/ml/focus_time.py`)
Analyzes task completion patterns to identify optimal productivity windows:
- Aggregates completion timestamps by hour of day
- Considers task efficiency (actual vs estimated time)
- Recommends top 2 productive time windows
- Suggests task types based on historical patterns

### Background Scheduler
- APScheduler runs background jobs every 5 minutes (configurable)
- Checks for tasks due within 24 hours
- Generates sentiment-aware reminder notifications
- Avoids duplicate notifications (4-hour cooldown)

### Analytics Dashboard
- Task completion statistics
- Productivity by hour visualization
- Delay/postponement patterns
- Weekly progress tracking
- Time estimation accuracy analysis
- AI-generated insights

## Tech Stack

- **Backend**: Flask 3.0, Flask-SQLAlchemy, Flask-Login, Flask-WTF
- **Database**: SQLite (file-based, no setup required)
- **AI/ML**: TextBlob (sentiment), pandas (time analysis)
- **Scheduler**: APScheduler
- **Frontend**: Jinja2 templates, vanilla CSS (no JavaScript frameworks)

## Project Structure

```
ai_todo_mvp/
├── app/
│   ├── __init__.py          # Flask app factory
│   ├── models.py            # SQLAlchemy models
│   ├── scheduler.py         # APScheduler configuration
│   ├── routes/
│   │   ├── auth.py          # Authentication routes
│   │   ├── tasks.py         # Task CRUD routes
│   │   ├── dashboard.py     # Main dashboard
│   │   └── analytics.py     # Analytics views
│   ├── ml/
│   │   ├── priority.py      # Priority prediction engine
│   │   ├── sentiment.py     # Sentiment analysis
│   │   └── focus_time.py    # Focus time recommendations
│   ├── templates/           # Jinja2 HTML templates
│   └── static/
│       └── style.css        # Application styles
├── instance/
│   └── app.db               # SQLite database (auto-created)
├── run.py                   # Application entry point
├── requirements.txt         # Python dependencies
└── README.md                # This file
```

## Installation & Setup

### Prerequisites
- Python 3.10 or higher
- pip (Python package manager)

### Step 1: Clone or Download
```bash
cd ai_todo_mvp
```

### Step 2: Create Virtual Environment (Recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Download TextBlob Corpora (Required for Sentiment Analysis)
```bash
python -m textblob.download_corpora
```

### Step 5: Run the Application
```bash
python run.py
```

The app will be available at: **http://localhost:5000**

## First-Time Usage

1. **Register an Account**
   - Navigate to http://localhost:5000
   - Click "Register" and create an account

2. **Create Your First Task**
   - Click "+ New Task" on the dashboard
   - Fill in title, description (analyzed for sentiment), due date, estimated time, and importance

3. **View AI Priority**
   - Tasks are automatically sorted by AI-calculated priority
   - Click "Why this score?" to see detailed explanation

4. **Submit Daily Reflection**
   - Navigate to "Reflection" in the nav bar
   - Write how you're feeling to adjust reminder tones

5. **Check Analytics**
   - View your productivity patterns
   - See AI-generated insights

## Configuration

Environment variables (optional):

| Variable | Default | Description |
|----------|---------|-------------|
| `SECRET_KEY` | `dev-secret-key...` | Flask secret key for sessions |
| `FLASK_HOST` | `127.0.0.1` | Server host |
| `FLASK_PORT` | `5000` | Server port |
| `FLASK_DEBUG` | `True` | Debug mode |
| `REMINDER_CHECK_INTERVAL` | `5` | Minutes between reminder checks |

## Database

The SQLite database is automatically created in `instance/app.db` on first run. Tables:

- **user** - Authentication data
- **task** - Core task data with AI-computed priority
- **task_history** - All task interactions (for AI learning)
- **sentiment_log** - Sentiment analysis results
- **focus_session** - Productivity session tracking
- **notification** - Reminder notifications

## AI Explainability

All AI decisions are transparent and explainable:

1. **Priority Scores**: View detailed breakdown at `/analytics/task/<id>/priority-explanation`
2. **Sentiment Analysis**: See score and stress level after each reflection
3. **Focus Time**: Based on your actual completion patterns

The system uses **rule-based weighted scoring**, not black-box ML. Every decision factor is visible and configurable.

## API Routes

All routes are server-rendered (no REST API):

### Authentication (`/auth`)
- `GET/POST /auth/register` - User registration
- `GET/POST /auth/login` - User login
- `GET /auth/logout` - User logout

### Tasks (`/tasks`)
- `GET /tasks/` - List all tasks
- `GET/POST /tasks/create` - Create new task
- `GET /tasks/<id>` - View task details
- `GET/POST /tasks/<id>/edit` - Edit task
- `POST /tasks/<id>/complete` - Mark complete
- `POST /tasks/<id>/postpone` - Postpone task
- `POST /tasks/<id>/reopen` - Reopen task
- `POST /tasks/<id>/delete` - Delete task

### Dashboard (`/`)
- `GET /` - Main dashboard
- `GET /notifications` - All notifications
- `POST /notifications/<id>/read` - Mark notification read
- `GET/POST /reflection` - Daily reflection

### Analytics (`/analytics`)
- `GET /analytics/` - Analytics dashboard
- `GET /analytics/task/<id>/priority-explanation` - Priority breakdown

## Development Notes

### Adding New AI Features
1. Create module in `app/ml/`
2. Import and integrate in relevant routes
3. Add explanation views in analytics

### Database Migrations
For schema changes, you may need to:
1. Delete `instance/app.db`
2. Restart the app (tables recreate automatically)

Or use Flask-Migrate for production systems.

### Replacing Rule-Based AI with ML
The modules are designed for easy replacement:
1. `priority.py` - Replace `calculate_priority()` with trained model
2. `sentiment.py` - Replace TextBlob with custom NLP model
3. `focus_time.py` - Replace aggregation with time-series model

## Troubleshooting

### "TextBlob not working"
Run: `python -m textblob.download_corpora`

### "Database locked" errors
Ensure only one instance of the app is running

### "Scheduler not starting"
The scheduler only runs in the main process (not in Flask's reloader process)

## Demo Data

To populate sample data for demonstration:

```python
# In Python shell with app context
from app import create_app
from app.models import db, User, Task
from datetime import datetime, timedelta

app = create_app()
with app.app_context():
    # Create sample tasks for user ID 1
    tasks = [
        Task(user_id=1, title="Complete project report", importance=5, 
             due_date=datetime.utcnow() + timedelta(days=1), estimated_minutes=120),
        Task(user_id=1, title="Review code changes", importance=3,
             due_date=datetime.utcnow() + timedelta(days=3), estimated_minutes=45),
        Task(user_id=1, title="Update documentation", importance=2,
             due_date=datetime.utcnow() + timedelta(days=7), estimated_minutes=30),
    ]
    for task in tasks:
        db.session.add(task)
    db.session.commit()
```

## License

MIT License - Free for educational and commercial use.

---

Built for demonstration of AI-powered productivity tools with Flask.
