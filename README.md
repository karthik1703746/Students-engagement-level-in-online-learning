# Student Engagement Monitoring Backend

This is the backend server for the student engagement monitoring system. It processes movement data from students and determines their engagement status in real-time.

## Features

- Real-time movement tracking and analysis
- WebSocket-based communication for instant updates
- MongoDB integration for data persistence
- RESTful API endpoints for historical data
- Configurable engagement thresholds

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file in the root directory with the following variables:
```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/student-engagement
NODE_ENV=development
```

3. Start the development server:
```bash
npm run dev
```

## API Endpoints

### GET /api/engagement/:studentId
Retrieves engagement records for a specific student.

Response:
```json
[
  {
    "studentId": "string",
    "isEngaged": boolean,
    "engagementScore": number,
    "timestamp": "date",
    "movementData": {
      "position": {
        "x": number,
        "y": number
      },
      "timeSpent": number,
      "activity": number
    }
  }
]
```

## WebSocket Events

### Client to Server
- `movement-data`: Send movement data for analysis
  ```javascript
  {
    studentId: string,
    position: { x: number, y: number },
    timeSpent: number,
    activity: number
  }
  ```

### Server to Client
- `engagement-status`: Receive engagement analysis results
  ```javascript
  {
    isEngaged: boolean,
    timestamp: date,
    engagementScore: number
  }
  ```

## Engagement Analysis

The system determines engagement based on:
- Student's position in the frame
- Time spent in active state
- Activity level
- Configurable thresholds

## Error Handling

The server includes error handling for:
- Database connection issues
- Invalid data formats
- WebSocket connection problems
- API request errors 