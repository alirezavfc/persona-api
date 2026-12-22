# Persona API

The backend API for **Persona**, a minimal, privacy-focused social network built around automatically generated Persona IDs instead of traditional usernames.

The project focuses on backend engineering, authentication, database design, API architecture, security, and infrastructure.

## Project Goals

- Build a maintainable backend architecture
- Implement secure authentication and authorization
- Design reliable relational database structures
- Develop RESTful APIs
- Apply security and data validation best practices
- Learn networking, deployment, and server infrastructure
- Introduce automated testing and CI/CD

## Core Features

### Authentication & Account Management

- User registration with automatically generated Persona IDs
- Automatically generated Recovery Keys
- Login using Persona ID and password
- Account recovery using Recovery Key
- Password changes and Recovery Key regeneration
- Secure session management using cookies

Security includes password hashing with Argon2id, secure Recovery Key storage, input validation, rate limiting, and session invalidation when credentials change.

### Users & Social Features

- Retrieve and update user profiles
- Select predefined avatars
- Follow and unfollow users
- Permanently block users

Blocking is mutual and irreversible through the application interface. It also removes existing follow relationships and makes both users invisible to each other.

### Posts

- Create text-only posts (maximum 400 characters)
- Retrieve a user's posts and replies
- Display posts and replies chronologically

Posts cannot be edited or deleted after publishing.

## Future Features

Planned features include:

- Home feed generation
- Likes and reposts
- Hashtags and mentions
- Notifications
- User and post search
- End-to-End Encrypted (E2EE) private messaging
- Distributed and federated architecture

These features will be introduced incrementally as requirements evolve.

## Technology Stack

| Area                | Technology                  |
| ------------------- | --------------------------- |
| Frontend            | Next.js                     |
| Backend             | Node.js, TypeScript, NestJS |
| API                 | REST, HTTP, JSON            |
| Database            | PostgreSQL                  |
| ORM                 | Prisma                      |
| Authentication      | Sessions + Cookies          |
| Password Hashing    | Argon2id                    |
| Containers          | Docker + Docker Compose     |
| Reverse Proxy       | Nginx                       |
| CI/CD               | GitHub Actions              |
| Workflow Automation | n8n                         |

## Architecture

Persona API initially follows a **Modular Monolith** architecture.

The application is organized into modules based on responsibilities, including:

- Authentication
- Users
- Posts
- Social Graph

The architecture will evolve as needed. Microservices and distributed systems are not initial requirements.

## Database & Testing

PostgreSQL is the primary relational database. Database design will focus on data integrity, relationships, constraints, indexes, transactions, and query performance.

Testing will be introduced throughout development, covering:

- Unit and integration tests
- API and end-to-end tests
- Authentication and authorization
- Security and edge cases

## Development Approach

Development follows an incremental process:

1. Define requirements and data models.
2. Design API endpoints.
3. Implement features.
4. Test functionality and edge cases.
5. Review security and architecture.
6. Refine when necessary.

## Project Status

**Current Focus: Authentication, Account Management, and User Profiles.**

The initial phase covers:

- PostgreSQL and Docker setup
- Database schema and Prisma integration
- Registration and account recovery
- Persona ID and Recovery Key generation
- Password hashing and session management
- User profiles, following, and blocking
- Post creation and retrieval

Deployment, Nginx, CI/CD, and workflow automation will be introduced in later stages.

Persona API is an evolving project. Technologies and architectural decisions may change as the project grows.
