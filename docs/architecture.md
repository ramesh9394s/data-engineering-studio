# Data Engineering Studio Architecture

## Overview
Data Engineering Studio is a modular AI application for data engineering tasks. The platform is organized around specialized agents instead of one general chatbot.

## Core Components

### Frontend
- React
- TypeScript
- Vite
- Tailwind CSS

### Backend
- FastAPI
- Python
- REST API endpoints for agents and settings

### AI Layer
- Base Agent abstraction
- Prompt manager
- Skill loader
- Future support for OpenAI, Claude, and local models

### Shared Concepts
- Skills: reusable instructions for specific engineering tasks
- Prompts: task-specific prompt templates
- Memory: user preferences and coding style
- Validation: checks for generated output

## Folder Structure
- `backend/` for API and agent logic
- `frontend/` for UI
- `skills/` for reusable agent skills
- `prompts/` for prompt templates
- `docs/` for design and roadmap
- `tests/` for unit and integration tests

## Design Principles
- Modular
- Testable
- Production-ready
- Easy to extend
- No hardcoded business logic in prompts

## Future Improvements
- Agent orchestration
- Persistent memory
- GitHub integration
- SQL linting and optimization
- Export and deployment workflows