### High-Level Architecture

```
┌─────────────────┐    HTTP/REST    ┌─────────────────┐
│   React Frontend│◄──────────────►│  FastAPI Backend│
│                 │                 │                 │
│ - Chat Interface│                 │ - Recommender   │
│ - User Input    │                 │ - Chatbot       │
│ - Response Display│               │ - API Endpoints │
└─────────────────┘                 └─────────────────┘
                                             │
                                             ▼
                                    ┌─────────────────┐
                                    │  JSON Database  │
                                    │                 │
                                    │ - Crop Data     │
                                    │ - Environmental │
                                    │   Parameters    │
                                    └─────────────────┘
```

### Component Interaction Flow

1. **User Input**: User submits environmental parameters or chat message
2. **Frontend Processing**: React app validates and formats the request
3. **API Communication**: HTTP request sent to FastAPI backend
4. **Backend Processing**: 
   - Recommendation engine processes environmental data
   - Chatbot processes natural language queries
5. **Data Retrieval**: System queries crop database
6. **Response Generation**: Formatted response created
7. **Frontend Display**: Results rendered in user interface
