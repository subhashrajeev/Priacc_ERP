# CLAUDE.md - AI Assistant Guide for Priacc_ERP

**Last Updated**: 2025-11-18
**Project Status**: New/Initializing
**Repository**: Priacc_ERP

---

## 📋 Project Overview

### Purpose
Priacc_ERP is an Enterprise Resource Planning (ERP) system designed to manage and integrate core business processes.

### Current State
⚠️ **This is a newly initialized repository with no codebase yet.**

This document will serve as the living guide for AI assistants and developers working on this project. As the codebase develops, this file should be updated to reflect the actual implementation.

---

## 🏗️ Repository Structure

### Proposed Directory Structure
```
Priacc_ERP/
├── docs/                 # Documentation
│   ├── api/             # API documentation
│   ├── architecture/    # Architecture diagrams and decisions
│   └── guides/          # Developer and user guides
├── src/                 # Source code
│   ├── backend/         # Backend application code
│   ├── frontend/        # Frontend application code
│   ├── shared/          # Shared utilities and types
│   └── database/        # Database schemas and migrations
├── tests/               # Test files
│   ├── unit/           # Unit tests
│   ├── integration/    # Integration tests
│   └── e2e/            # End-to-end tests
├── config/              # Configuration files
├── scripts/             # Build and deployment scripts
├── .github/             # GitHub workflows and templates
├── package.json         # Dependencies (if Node.js)
├── requirements.txt     # Dependencies (if Python)
├── docker-compose.yml   # Container orchestration
├── .env.example         # Environment variables template
├── README.md            # Project overview and setup
└── CLAUDE.md            # This file - AI assistant guide
```

**Note**: This structure should be updated once the tech stack is chosen and the project is initialized.

---

## 🛠️ Technology Stack

### Status: To Be Determined

When selecting the technology stack, consider:

#### Backend Options
- **Node.js + Express/NestJS** - JavaScript/TypeScript ecosystem
- **Python + Django/FastAPI** - Rapid development, strong ORM
- **Java + Spring Boot** - Enterprise-grade, robust
- **PHP + Laravel** - Web-focused, mature ecosystem
- **.NET Core** - Microsoft ecosystem, cross-platform

#### Frontend Options
- **React** - Component-based, large ecosystem
- **Vue.js** - Progressive framework, easy to learn
- **Angular** - Full-featured framework, TypeScript-first
- **Svelte** - Compiler-based, minimal runtime

#### Database Options
- **PostgreSQL** - Robust relational database (recommended for ERP)
- **MySQL/MariaDB** - Popular relational database
- **MongoDB** - Document database (for flexible schemas)
- **MS SQL Server** - Enterprise database (if .NET stack)

#### Additional Technologies
- **Docker** - Containerization
- **Redis** - Caching and session management
- **RabbitMQ/Kafka** - Message queuing
- **Elasticsearch** - Full-text search
- **nginx** - Reverse proxy and web server

---

## 🎯 ERP System Modules

Typical ERP modules to implement:

### Core Modules
1. **User Management** - Authentication, authorization, roles, permissions
2. **Dashboard** - Overview, KPIs, reports
3. **Settings** - System configuration, preferences

### Business Modules
4. **Human Resources (HR)** - Employee management, payroll, attendance
5. **Accounting & Finance** - General ledger, accounts payable/receivable
6. **Inventory Management** - Stock tracking, warehousing
7. **Sales & CRM** - Customer relationship management, quotes, orders
8. **Purchasing** - Vendor management, purchase orders
9. **Manufacturing** - Production planning, work orders
10. **Project Management** - Tasks, milestones, time tracking
11. **Reporting & Analytics** - Business intelligence, custom reports

### Module Organization
Each module should follow a consistent structure:
```
module-name/
├── controllers/     # Route handlers
├── models/          # Data models
├── services/        # Business logic
├── validators/      # Input validation
├── routes/          # API routes
└── tests/           # Module-specific tests
```

---

## 🔧 Development Workflows

### Git Workflow

#### Branch Strategy
- **main** - Production-ready code, protected
- **develop** - Integration branch for features
- **feature/\*** - Feature development branches
- **bugfix/\*** - Bug fix branches
- **hotfix/\*** - Critical production fixes
- **claude/\*** - AI assistant working branches

#### Commit Conventions
Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types**:
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `style` - Code style changes (formatting, etc.)
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Maintenance tasks
- `perf` - Performance improvements

**Examples**:
```
feat(inventory): add stock level alerts
fix(auth): resolve session timeout issue
docs(api): update authentication endpoints
refactor(hr): simplify employee data model
```

#### Pull Request Process
1. Create feature branch from `develop`
2. Implement changes with tests
3. Ensure all tests pass
4. Update documentation
5. Create PR with descriptive title and body
6. Request code review
7. Address feedback
8. Merge after approval

### Development Setup

When the project is initialized, this section should include:

```bash
# Clone repository
git clone [repository-url]
cd Priacc_ERP

# Install dependencies
[package-manager install command]

# Configure environment
cp .env.example .env
# Edit .env with your configuration

# Set up database
[database setup commands]

# Run migrations
[migration commands]

# Start development server
[dev server command]
```

### Testing Standards

- **Unit Tests** - Minimum 80% code coverage
- **Integration Tests** - Test module interactions
- **E2E Tests** - Test critical user workflows
- Run tests before committing: `[test command]`

### Code Quality

- **Linting** - Use ESLint/Pylint/etc. based on language
- **Formatting** - Use Prettier/Black/etc. for consistent style
- **Type Checking** - Use TypeScript/mypy if applicable
- **Pre-commit Hooks** - Automated checks before commits

---

## 📝 Coding Conventions

### General Principles

1. **DRY (Don't Repeat Yourself)** - Avoid code duplication
2. **SOLID Principles** - Follow object-oriented design principles
3. **KISS (Keep It Simple, Stupid)** - Prefer simple solutions
4. **YAGNI (You Aren't Gonna Need It)** - Don't add unnecessary features
5. **Clean Code** - Write self-documenting, readable code

### Naming Conventions

**Files and Directories**:
- Use kebab-case: `user-management.js`, `inventory-service.py`
- Group related files in directories
- Keep file names descriptive and specific

**Variables and Functions**:
- Use camelCase for variables and functions: `getUserById`, `orderTotal`
- Use PascalCase for classes: `UserController`, `InventoryModel`
- Use UPPER_CASE for constants: `MAX_RETRY_ATTEMPTS`, `API_BASE_URL`
- Boolean variables should be prefixed: `isActive`, `hasPermission`, `canEdit`

**Database**:
- Table names: snake_case, plural: `users`, `purchase_orders`
- Column names: snake_case: `first_name`, `created_at`
- Primary keys: `id`
- Foreign keys: `[table]_id` (e.g., `user_id`)

### Code Structure

**Functions/Methods**:
- Keep functions small and focused (single responsibility)
- Maximum 50 lines per function (guideline)
- Use descriptive names that indicate purpose
- Parameters: max 3-4 parameters; use objects for more

**Classes**:
- One class per file (in most cases)
- Clear separation of concerns
- Use dependency injection

**Comments**:
- Write self-documenting code when possible
- Use comments for complex business logic
- Document public APIs with JSDoc/docstrings
- Avoid obvious comments

### Error Handling

```javascript
// Example pattern (adjust for your language)
try {
  // Operation
  const result = await riskyOperation();
  return result;
} catch (error) {
  logger.error('Failed to perform operation', { error, context });
  throw new CustomError('User-friendly message', error);
}
```

- Always handle errors gracefully
- Log errors with context
- Provide user-friendly error messages
- Use custom error types for different scenarios

### Security Best Practices

1. **Input Validation** - Validate and sanitize all user inputs
2. **Authentication** - Use secure token-based auth (JWT, OAuth)
3. **Authorization** - Implement role-based access control (RBAC)
4. **SQL Injection** - Use parameterized queries/ORMs
5. **XSS Prevention** - Sanitize output, use Content Security Policy
6. **CSRF Protection** - Implement CSRF tokens
7. **Sensitive Data** - Never commit secrets; use environment variables
8. **Dependencies** - Regularly update and audit dependencies
9. **HTTPS** - Always use HTTPS in production
10. **Rate Limiting** - Implement API rate limiting

---

## 🔌 API Design Guidelines

### RESTful API Conventions

**Endpoints**:
```
GET    /api/v1/users           # List all users
GET    /api/v1/users/:id       # Get specific user
POST   /api/v1/users           # Create new user
PUT    /api/v1/users/:id       # Update user (full)
PATCH  /api/v1/users/:id       # Update user (partial)
DELETE /api/v1/users/:id       # Delete user
```

**Response Format**:
```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "John Doe"
  },
  "message": "User retrieved successfully",
  "meta": {
    "timestamp": "2025-11-18T10:30:00Z",
    "version": "1.0"
  }
}
```

**Error Response**:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "meta": {
    "timestamp": "2025-11-18T10:30:00Z"
  }
}
```

**HTTP Status Codes**:
- `200 OK` - Successful GET, PUT, PATCH
- `201 Created` - Successful POST
- `204 No Content` - Successful DELETE
- `400 Bad Request` - Invalid input
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `422 Unprocessable Entity` - Validation error
- `500 Internal Server Error` - Server error

**Versioning**:
- Use URL versioning: `/api/v1/`, `/api/v2/`
- Maintain backward compatibility when possible
- Document breaking changes clearly

**Pagination**:
```
GET /api/v1/users?page=2&limit=20&sort=created_at:desc
```

Response with pagination meta:
```json
{
  "data": [...],
  "meta": {
    "page": 2,
    "limit": 20,
    "total": 150,
    "pages": 8
  }
}
```

---

## 🗄️ Database Guidelines

### Schema Design

1. **Normalization** - Use appropriate normal forms (usually 3NF)
2. **Indexes** - Add indexes on frequently queried columns
3. **Constraints** - Use foreign keys, unique constraints
4. **Data Types** - Choose appropriate data types
5. **Timestamps** - Include `created_at`, `updated_at` on all tables
6. **Soft Deletes** - Use `deleted_at` for soft deletion
7. **Audit Trails** - Track who created/modified records

### Migration Strategy

- **Version Control** - All schema changes via migrations
- **Reversible** - Write down migrations when possible
- **Data Safety** - Test migrations on staging first
- **Naming** - Use descriptive migration names with timestamps

### Example Table Structure
```sql
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  role VARCHAR(50) NOT NULL DEFAULT 'user',
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP NULL
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

---

## 🧪 Testing Guidelines

### Test Structure

**Naming**:
- Test files: `[module-name].test.js` or `test_[module_name].py`
- Test names: Should describe what is being tested
  ```javascript
  describe('UserService', () => {
    describe('createUser', () => {
      it('should create a user with valid data', async () => {
        // Test implementation
      });

      it('should throw error when email already exists', async () => {
        // Test implementation
      });
    });
  });
  ```

### Test Types

**Unit Tests**:
- Test individual functions/methods in isolation
- Mock external dependencies
- Fast execution
- High coverage

**Integration Tests**:
- Test module interactions
- Use test database
- Verify data flow between components

**E2E Tests**:
- Test complete user workflows
- Use test environment
- Verify critical paths

### Test Data

- Use factories/fixtures for test data
- Clean up after tests (use teardown hooks)
- Don't rely on test execution order
- Use meaningful test data (not foo/bar)

---

## 📚 Documentation Standards

### Code Documentation

**Functions/Methods**:
```javascript
/**
 * Creates a new user in the system
 *
 * @param {Object} userData - The user data
 * @param {string} userData.email - User email address
 * @param {string} userData.password - User password (will be hashed)
 * @param {string} userData.firstName - User first name
 * @param {string} userData.lastName - User last name
 * @returns {Promise<User>} The created user object
 * @throws {ValidationError} If user data is invalid
 * @throws {DuplicateError} If email already exists
 */
async function createUser(userData) {
  // Implementation
}
```

### README.md

Should include:
- Project description and purpose
- Prerequisites and dependencies
- Installation instructions
- Configuration guide
- Usage examples
- Development workflow
- Testing instructions
- Deployment guide
- Contributing guidelines
- License information

### API Documentation

Use tools like:
- **Swagger/OpenAPI** - Interactive API documentation
- **Postman Collections** - Shareable API examples
- **README files** - Quick reference guides

---

## 🚀 Deployment & DevOps

### Environment Configuration

**Environments**:
1. **Development** - Local development environment
2. **Staging** - Pre-production testing environment
3. **Production** - Live production environment

**Environment Variables**:
```bash
# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=priacc_erp
DB_USER=dbuser
DB_PASSWORD=securepassword

# Application
APP_ENV=development
APP_PORT=3000
APP_SECRET=your-secret-key

# Third-party Services
SMTP_HOST=smtp.example.com
SMTP_PORT=587
REDIS_URL=redis://localhost:6379
```

### Docker Configuration

Example `docker-compose.yml`:
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    depends_on:
      - db
      - redis

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: priacc_erp
      POSTGRES_USER: dbuser
      POSTGRES_PASSWORD: securepassword
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

### CI/CD Pipeline

Recommended workflow:
1. **On Push** - Run linters and tests
2. **On PR** - Run full test suite, code quality checks
3. **On Merge to Develop** - Deploy to staging
4. **On Release Tag** - Deploy to production

---

## 🤖 AI Assistant Guidelines

### When Working on This Project

#### Initial Assessment
1. **Read this file first** - Understand project structure and conventions
2. **Check existing code** - Follow established patterns
3. **Review recent commits** - Understand recent changes
4. **Check documentation** - Review docs/ directory for context

#### Development Process
1. **Plan before coding** - Use TodoWrite to break down tasks
2. **Follow conventions** - Adhere to coding standards in this document
3. **Write tests** - Include tests with new features
4. **Update documentation** - Keep docs in sync with code
5. **Commit properly** - Use conventional commit messages
6. **Ask for clarification** - When requirements are unclear

#### Code Changes
- **Prefer editing over creating** - Extend existing files when possible
- **Maintain consistency** - Match existing code style
- **Avoid breaking changes** - Maintain backward compatibility
- **Security first** - Always consider security implications
- **Performance aware** - Consider performance impact

#### Testing Requirements
- **Run existing tests** - Ensure nothing breaks
- **Write new tests** - For all new functionality
- **Test edge cases** - Don't just test happy paths
- **Integration tests** - For cross-module features

#### Communication
- **Be explicit** - Clearly explain changes and reasoning
- **Reference files** - Use `file_path:line_number` format
- **Highlight risks** - Warn about potential issues
- **Suggest alternatives** - When multiple approaches exist

### Common Tasks

#### Adding a New Feature
1. Understand the requirement fully
2. Plan the implementation (use TodoWrite)
3. Create/update necessary files
4. Write tests
5. Update API documentation
6. Update this CLAUDE.md if needed
7. Commit with proper message
8. Create PR with description

#### Fixing a Bug
1. Reproduce the bug
2. Identify root cause
3. Write a failing test
4. Fix the issue
5. Verify test passes
6. Check for similar issues elsewhere
7. Commit with fix type
8. Update changelog if significant

#### Refactoring Code
1. Ensure good test coverage exists
2. Make incremental changes
3. Run tests after each change
4. Keep commits small and focused
5. Document architectural changes
6. Update relevant documentation

---

## 📋 Checklist for AI Assistants

Before completing a task, verify:

- [ ] Code follows naming conventions
- [ ] All functions/classes are documented
- [ ] Tests are written and passing
- [ ] No security vulnerabilities introduced
- [ ] No hardcoded secrets or sensitive data
- [ ] Error handling is implemented
- [ ] Input validation is in place
- [ ] API documentation is updated
- [ ] Database migrations are created (if needed)
- [ ] Environment variables are documented
- [ ] Code is formatted correctly
- [ ] No console.log/print debugging left in code
- [ ] Git commit message follows conventions
- [ ] CLAUDE.md is updated if project structure changed
- [ ] README.md is updated if setup changed

---

## 🔄 Maintaining This Document

### When to Update

This document should be updated when:
- Technology stack is chosen and project is initialized
- New modules or major features are added
- Development workflows change
- New conventions are adopted
- Architecture changes significantly
- New tools or services are integrated

### Update Responsibility

- **Developers**: Update when making structural changes
- **AI Assistants**: Update when asked or when making significant changes
- **Tech Leads**: Review and approve major updates

### Version History

| Date | Version | Changes | Author |
|------|---------|---------|--------|
| 2025-11-18 | 1.0.0 | Initial creation for new repository | AI Assistant |

---

## 📞 Additional Resources

### Documentation to Create

As the project develops, create these additional docs:
- `/docs/architecture/system-design.md` - System architecture overview
- `/docs/architecture/database-schema.md` - Database design documentation
- `/docs/api/README.md` - API documentation index
- `/docs/guides/development-setup.md` - Detailed setup guide
- `/docs/guides/deployment.md` - Deployment procedures
- `/docs/guides/troubleshooting.md` - Common issues and solutions

### External Resources

- [ERP System Design Patterns](https://en.wikipedia.org/wiki/Enterprise_resource_planning)
- [Twelve-Factor App](https://12factor.net/) - Modern app development principles
- [REST API Best Practices](https://restfulapi.net/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)

---

## 🎓 Learning Resources

For understanding ERP systems:
- Study existing open-source ERP systems (Odoo, ERPNext, Apache OFBiz)
- Review enterprise architecture patterns
- Understand domain-driven design principles
- Learn about microservices vs monolithic architecture

---

**Note**: This is a living document. Keep it updated as the project evolves to ensure it remains an accurate and useful guide for all contributors, both human and AI.

Last updated: 2025-11-18
