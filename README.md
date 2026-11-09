# Persona API

The backend API for **Persona**, a minimal, privacy-focused, text-based social network.

Persona uses automatically generated Persona IDs instead of traditional usernames and aims to minimize the amount of personal information required to create an account.

This project focuses on backend engineering, authentication, database design, API architecture, security, and infrastructure.

## Project Goals

- Build a maintainable backend architecture
- Design secure authentication and authorization
- Understand and implement relational database systems
- Design RESTful APIs
- Apply security best practices
- Implement reliable data validation
- Learn networking and server infrastructure
- Introduce automated testing
- Use Docker for development and deployment

## Core Features

### Authentication

- User registration
- Automatically generated Persona IDs
- Automatically generated Recovery Keys
- Login with Persona ID and password
- Account recovery using Recovery Key
- Password changes
- Recovery Key regeneration
- Secure session management

Security requirements include:

- Password hashing
- Secure Recovery Key storage
- Input validation
- Rate limiting
- Session invalidation when credentials change
- Protection against unauthorized access

### Users & Profiles

- Retrieve user profiles
- Update predefined avatars
- Retrieve follower and following counts
- Follow and unfollow users
- Permanently block users

Blocking is mutual and irreversible through the normal application interface.

Both users must become invisible to each other, and their existing follow relationship must be removed.

### Posts

- Create text-only posts
- Maximum post length: **400 characters**
- Retrieve a user's posts and replies
- Display posts and replies in chronological order

Posts cannot be edited or deleted after publishing.

## Future Features

Planned backend capabilities include:

- Home feed generation
- Likes and reposts
- Hashtags and mentions
- Notifications
- User and post search
- Private messaging with End-to-End Encryption (E2EE)
- Distributed and federated architecture

These features will be introduced incrementally based on actual requirements.

## Technology Stack

### Backend

- Node.js
- TypeScript
- NestJS

### Database

- PostgreSQL

### Infrastructure

- Docker
- Linux
- HTTPS/TLS
- Reverse Proxy

Additional technologies will be introduced when they solve an actual project requirement.

## Architecture Approach

Persona API will initially follow a **Modular Monolith** architecture.

The application will be organized into logical modules based on responsibilities.

Potential modules include:

- Authentication
- Users
- Posts
- Social Graph

The architecture will evolve as the application grows. Microservices and distributed architecture are not initial requirements.

## Database

PostgreSQL is the primary relational database.

Database design will focus on:

- Data integrity
- Primary and foreign keys
- Constraints
- Indexes
- Relationships
- Transactions
- Query performance

Database schema and migrations will evolve alongside application requirements.

## Testing

Testing will be introduced throughout development.

Planned testing areas:

- Unit testing
- Integration testing
- API testing
- End-to-End testing
- Authentication and authorization testing
- Security and edge-case testing

## Development Approach

Development follows an incremental process:

1. Define requirements.
2. Design the API and data model.
3. Implement the feature.
4. Test its behavior.
5. Review security and edge cases.
6. Refine the architecture.

The goal is to build a realistic backend while understanding the engineering decisions behind each implementation.

## Project Status

**Current focus: Authentication, Account Management, and User Profiles.**

The initial implementation phase focuses on:

- PostgreSQL and Docker setup
- Database schema design
- User registration
- Persona ID and Recovery Key generation
- Password hashing
- Login and session management
- Account recovery
- User profile APIs
- Follow and permanent block functionality
- Post creation and retrieval

The Home Feed and other social features will be implemented in later phases.

Persona API is an evolving project. Architecture and implementation decisions will be refined as development progresses.