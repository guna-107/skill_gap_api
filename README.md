# Skill Gap Analyzer API

A lightweight FastAPI-based service that provides mock responses for skill gap analysis. This API is designed to demonstrate the structure and endpoints for a skill assessment tool, returning predefined responses based on input parameters.

## ⚠️ Note: Mock Implementation
This is a **mock API** that returns example responses. The current implementation in `skill_gap_engine.py` provides predefined outputs and does not perform actual skill analysis.

## Key Features

- **Mock Skill Analysis**: Returns example responses for skill assessment
- **Structured Responses**: Follows a consistent response format
- **FastAPI-Powered**: Built with modern Python async capabilities
- **OpenAPI Documentation**: Interactive API documentation built-in
- **CORS Enabled**: Ready for frontend integration

## API Endpoint

### Analyze Skills

```http
POST /api/v1/skill-gap
```

**Request Body:**
```json
{
  "scores": {
    "technical_score": 7,
    "communication_score": 6,
    "dsa_score": 5,
    "ml_score": 8,
    "project_explanation_score": 6
  },
  "keywords": {
    "weak_keywords": ["normalization", "time complexity"],
    "strong_keywords": ["python", "git"]
  }
}
```

**Response (200 OK):**
```json
{
  "strengths": ["ML basics", "CNN theory"],
  "weaknesses": ["Time complexity", "Project clarity", "Data Normalization"],
  "priority_topics": ["DSA fundamentals", "Explainability", "Normalization Techniques"],
  "roadmap_2_weeks": {
    "day_1_3": "DSA basics + time complexity",
    "day_4_7": "Project explanation practice",
    "day_8_10": "Normalization and feature scaling",
    "day_11_14": "Mock interviews"
  },
  "resources": [
    {"topic": "DSA", "link": "https://example.com/dsa"},
    {"topic": "Normalization", "link": "https://example.com/ml-normalization"}
  ]
}
```

## Project Structure

```
skill_gap_api/
├── app/
│   ├── __init__.py
│   ├── main.py           # FastAPI application setup
│   ├── models/           # Pydantic models for request/response
│   │   └── skill_gap_models.py
│   ├── routers/          # API route definitions
│   │   └── skill_gap_router.py
│   └── services/         # Business logic
│       ├── skill_gap_service.py
│       └── skill_gap_engine.py  # Mock implementation
└── requirements.txt      # Dependencies
```

## Getting Started

### Prerequisites

- Python 3.8+
- pip (Python package manager)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/skill_gap_api.git
   cd skill_gap_api
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

### Running the API

1. Start the development server:
   ```bash
   uvicorn app.main:app --reload
   ```

2. Access the interactive API documentation:
   - Swagger UI: http://127.0.0.1:8000/docs
   - ReDoc: http://127.0.0.1:8000/redoc

## Development

### Key Files

- `app/main.py`: Application setup and configuration
- `app/models/skill_gap_models.py`: Data models for requests/responses
- `app/routers/skill_gap_router.py`: API endpoint definitions
- `app/services/skill_gap_engine.py`: Mock implementation (replace with real logic)

### Testing the API

You can test the API using the included test script:

```bash
python test_skill_gap.py
```

Or use the interactive documentation at `http://localhost:8000/docs`.
