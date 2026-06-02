# API Documentation

## Base URL
```
https://api.ai-platform.com/v1
```

## Authentication
All requests require a Bearer token in the Authorization header:
```
Authorization: Bearer <jwt_token>
```

## Error Handling
Errors are returned with appropriate HTTP status codes:
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": {}
  }
}
```

## Endpoints

### Authentication

#### Register
```
POST /auth/register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure_password",
  "name": "John Doe"
}

Response: 201 Created
{
  "id": "user_id",
  "email": "user@example.com",
  "name": "John Doe",
  "token": "jwt_token",
  "refresh_token": "refresh_token"
}
```

#### Login
```
POST /auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "secure_password"
}

Response: 200 OK
{
  "token": "jwt_token",
  "refresh_token": "refresh_token",
  "expires_in": 86400
}
```

### Projects

#### List Projects
```
GET /projects
Authorization: Bearer <token>

Response: 200 OK
{
  "data": [
    {
      "id": "project_id",
      "name": "Q1 Marketing Campaign",
      "description": "Spring marketing assets",
      "created_at": "2024-01-15T10:30:00Z",
      "updated_at": "2024-01-15T10:30:00Z",
      "asset_count": 12
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "total": 25
  }
}
```

#### Create Project
```
POST /projects
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "New Campaign",
  "description": "Campaign description"
}

Response: 201 Created
{
  "id": "project_id",
  "name": "New Campaign",
  "description": "Campaign description",
  "created_at": "2024-01-20T10:30:00Z"
}
```

### Asset Generation

#### Generate Text
```
POST /generate/text
Authorization: Bearer <token>
Content-Type: application/json

{
  "project_id": "project_id",
  "prompt": "Write a social media post about our new product launch",
  "style": "professional",
  "tone": "exciting",
  "length": "short"
}

Response: 202 Accepted
{
  "generation_id": "gen_id",
  "status": "processing",
  "estimated_time": 5,
  "asset_id": "asset_id"
}
```

#### Generate Image
```
POST /generate/image
Authorization: Bearer <token>
Content-Type: application/json

{
  "project_id": "project_id",
  "prompt": "Modern tech startup office environment",
  "style": "photorealistic",
  "size": "1024x1024",
  "quality": "high"
}

Response: 202 Accepted
{
  "generation_id": "gen_id",
  "status": "processing",
  "estimated_time": 15,
  "asset_id": "asset_id"
}
```

#### Check Generation Status
```
GET /generations/{generation_id}
Authorization: Bearer <token>

Response: 200 OK
{
  "generation_id": "gen_id",
  "status": "completed",
  "asset_id": "asset_id",
  "result": {
    "url": "https://cdn.example.com/asset.jpg",
    "type": "image"
  }
}
```

## Rate Limiting

- **Free Plan**: 100 requests/hour
- **Pro Plan**: 1000 requests/hour
- **Enterprise**: Unlimited

Rate limit headers are included in responses:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1642521600
```

## Webhooks

Subscribe to events for real-time updates:
```
POST /webhooks
Authorization: Bearer <token>

{
  "event": "generation.completed",
  "url": "https://your-app.com/webhooks/generation",
  "active": true
}
```

## Code Examples

### Python
```python
import requests

headers = {"Authorization": f"Bearer {token}"}
response = requests.post(
    "https://api.ai-platform.com/v1/generate/text",
    headers=headers,
    json={
        "project_id": "project_id",
        "prompt": "Create a catchy headline"
    }
)
```

### JavaScript
```javascript
const response = await fetch('https://api.ai-platform.com/v1/generate/text', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    project_id: 'project_id',
    prompt: 'Create a catchy headline'
  })
});
```
