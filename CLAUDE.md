# CLAUDE.md - LicenceCheck Project Guide

> Documentation for AI assistants working with the LicenceCheck codebase

## Project Overview

**LicenceCheck** is an official Swiss Government pilot application developed by the Federal Office of Information Technology, Systems and Telecommunication (FOITT) as part of the electronic identity (e-ID) initiative. It utilizes the Swiss e-ID infrastructure, specifically the Generic Verification Services, to verify a learning driver's license.

**Key Characteristics:**
- Public-facing application
- Does NOT store any data
- Part of the Swiss e-ID public beta ecosystem
- Proof-of-concept for digital credential verification

**Version:** 1.11.0

**License:** MIT

## Technology Stack

### Backend
- **Language:** Java 21
- **Framework:** Spring Boot 3.2.3
- **Build Tool:** Maven 3.9.3+
- **Parent:** jEAP Spring Boot Parent 26.60.0
- **Key Libraries:**
  - Spring Boot Starter Web
  - Retrofit 2.11.0 (REST client)
  - MapStruct 1.5.5 (object mapping)
  - Lombok 1.18.30 (boilerplate reduction)
  - ZXing 3.5.3 (QR code generation)
  - Jackson (JSON processing)
  - jEAP security and monitoring starters

### Frontend
- **Framework:** Angular 17.3
- **Language:** TypeScript 5.4
- **UI Library:** Oblique 11.3 (Swiss Federal Admin design system)
- **Testing:** Jest 29.7
- **Build:** Angular CLI with esbuild
- **Key Libraries:**
  - Angular Material 17.3
  - ngx-translate 15.0 (internationalization)
  - RxJS 7.8
  - @oblique/oblique (federal design system)

### E2E Testing
- **Framework:** Cypress 13.13.3
- **Languages:** TypeScript

### Additional Tools
- **Code Quality:** ESLint, Prettier, Husky, lint-staged
- **Code Coverage:** JaCoCo (backend), Jest (frontend)
- **API Documentation:** SpringDoc OpenAPI (Swagger)

## Repository Structure

```
eidch-elfa-licencecheck/
├── vz-licencecheck-service/      # Backend (Java/Spring Boot)
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/ch/admin/astra/vz/lc/
│   │   │   │   ├── Application.java          # Main entry point
│   │   │   │   ├── api/                      # REST API controllers
│   │   │   │   │   ├── common/               # Common API endpoints
│   │   │   │   │   └── verification/         # Verification endpoints
│   │   │   │   ├── core/                     # Core infrastructure
│   │   │   │   │   ├── security/             # Security config
│   │   │   │   │   ├── web/                  # Web config
│   │   │   │   │   ├── mapper/               # Object mappers
│   │   │   │   │   └── logging/              # Logging infrastructure
│   │   │   │   ├── integration/              # External service integrations
│   │   │   │   │   └── verifiermanagement/   # Verifier Management Service client
│   │   │   │   ├── modules/                  # Business logic modules
│   │   │   │   │   └── verification/         # Verification domain logic
│   │   │   │   └── domain/                   # Domain models
│   │   │   └── resources/
│   │   │       ├── application.yml           # Main configuration
│   │   │       ├── application-local.yml     # Local dev configuration
│   │   │       ├── use-cases/                # Verification use case definitions
│   │   │       └── sample/                   # Sample data
│   │   └── test/                             # Unit and integration tests
│   └── pom.xml                               # Maven configuration
│
├── vz-licencecheck-ui/           # Frontend (Angular)
│   ├── src/
│   │   ├── app/
│   │   │   ├── app.component.ts              # Root component
│   │   │   ├── app.routes.ts                 # Route definitions
│   │   │   ├── pages/                        # Feature pages
│   │   │   │   ├── home/                     # Landing page
│   │   │   │   ├── use-case/                 # Use case selection
│   │   │   │   ├── scan-qr-code/             # QR code scanning
│   │   │   │   └── verification-result/      # Result display
│   │   │   ├── core/                         # Core services
│   │   │   │   ├── api/                      # Generated API client
│   │   │   │   ├── app-config/               # App configuration
│   │   │   │   └── utils/                    # Utilities
│   │   │   ├── _services/                    # Business services
│   │   │   ├── _guards/                      # Route guards
│   │   │   └── _interceptors/                # HTTP interceptors
│   │   ├── assets/                           # Static assets
│   │   │   ├── i18n/                         # Translation files
│   │   │   └── images/                       # Images
│   │   ├── environments/                     # Environment configs
│   │   ├── styles/                           # Global styles
│   │   └── main.ts                           # Bootstrap entry point
│   ├── angular.json                          # Angular CLI config
│   ├── package.json                          # NPM dependencies
│   └── tsconfig.json                         # TypeScript config
│
├── vz-licencecheck-e2e/          # End-to-end tests
│   ├── cypress/                              # Cypress test files
│   └── package.json
│
├── pom.xml                       # Root Maven configuration
├── README.md                     # Project documentation
├── CONTRIBUTING.md               # Contribution guidelines
├── SECURITY.md                   # Security policy
├── CHANGELOG.md                  # Version history
└── .gitignore                    # Git ignore patterns
```

## Architecture

### High-Level Architecture

```
┌─────────────────┐
│  LicenceCheck   │
│   (Frontend)    │
│   Angular UI    │
└────────┬────────┘
         │ HTTP
         ↓
┌─────────────────┐     ┌──────────────────────────┐
│  LicenceCheck   │────→│ Verifier Management      │
│   (Backend)     │     │ Service (Generic)        │
│  Spring Boot    │     └──────────────────────────┘
└─────────────────┘              │
                                 ↓
                    ┌──────────────────────────┐
                    │ Verifier Validator       │
                    │ Service (Generic)        │
                    └──────────────────────────┘
                                 ↑
                                 │
                         ┌───────┴────────┐
                         │  Swiyu Wallet  │
                         └────────────────┘
```

### Backend Architecture

**Package Structure:**
- `api/` - REST API layer (Controllers, DTOs)
- `core/` - Cross-cutting concerns (security, logging, config)
- `integration/` - External service clients
- `modules/` - Business logic domains
- `domain/` - Domain models (VAM = Verifier Agent Management)

**Design Patterns:**
- **Layered Architecture:** API → Service → Integration
- **DTO Pattern:** Separate API models from domain models
- **Mapper Pattern:** MapStruct for object mapping
- **Builder Pattern:** Lombok @Builder for DTOs

### Frontend Architecture

**Structure:**
- **Pages:** Feature components (home, use-case, scan-qr-code, verification-result)
- **Core:** Application-wide services and configuration
- **Guards:** Route protection (PolicyGuard)
- **Interceptors:** HTTP request/response handling
- **Services:** Business logic and state management

**Design Patterns:**
- **Standalone Components:** Angular 17+ standalone architecture
- **Lazy Loading:** Route-level code splitting
- **RxJS:** Reactive programming patterns
- **Dependency Injection:** Angular DI throughout

## Development Setup

### Prerequisites
- Java 21+
- Node.js 20+
- NPM 10+
- Maven 3.9.3+

### Initial Setup

```bash
# Clone repository
git clone <repository-url>
cd eidch-elfa-licencecheck

# Build entire project (backend + frontend)
mvn clean install

# Run backend in local mode
java -jar -Dspring.profiles.active=local ./vz-licencecheck-service/target/vz-licencecheck-service.jar
```

### Frontend Development (Standalone)

```bash
cd vz-licencecheck-ui

# Install dependencies
npm install

# Start dev server
npm start
# Access at http://localhost:4201
```

### Backend Development

```bash
cd vz-licencecheck-service

# Run with local profile (mocked services)
mvn spring-boot:run -Dspring-boot.run.profiles=local

# Run tests
mvn test

# Run integration tests
mvn verify
```

### E2E Testing

```bash
cd vz-licencecheck-e2e

# Install Cypress
npm run cy:install

# Run tests (headless)
npm run cy:headless:local

# Open Cypress UI
npm run cy:open:local
```

## Build and Deployment

### Backend Build

```bash
# Full build with tests
mvn clean install

# Skip tests
mvn clean install -DskipTests

# Build only service module
cd vz-licencecheck-service
mvn clean package
```

### Frontend Build

```bash
cd vz-licencecheck-ui

# Production build
npm run build

# Build output: dist/ directory
# Embedded into backend JAR during mvn install
```

### Running the Application

**Local Development (Mocked Services):**
```bash
java -jar -Dspring.profiles.active=local ./vz-licencecheck-service/target/vz-licencecheck-service.jar
```

**Access Points:**
- Frontend (bundled): http://localhost:8888/
- Frontend (dev): http://localhost:4201/
- SwaggerUI: http://localhost:8888/swagger-ui.html (local profile only)

## Configuration

### Backend Configuration

**application.yml** - Base configuration
- Server port: 8888
- Context path: /
- CSP headers
- Swagger settings
- Verifier service endpoint (environment variable)

**application-local.yml** - Local development overrides
- Mock mode enabled
- Swagger enabled
- CORS allowed origins for local dev
- Mock responses configurable:
  - `verifier.mock.failResponse`: true/false
  - `verifier.mock.errorCode`: Error code to simulate

### Frontend Configuration

**environments/** - Environment-specific settings
- API base path
- Feature flags
- Logging levels

**angular.json** - Build configurations
- Development, test, production configurations
- Source map settings (disabled in prod)
- Bundle optimization

## Testing

### Backend Testing

**Unit Tests:**
- Location: `src/test/java`
- Framework: JUnit 5, Spring Boot Test
- Naming: `*Test.java`
- Run: `mvn test`

**Integration Tests:**
- Framework: Spring Boot Test with embedded server
- Base class: `BaseIntegrationTest`
- Run: `mvn verify`

**Coverage:**
- Tool: JaCoCo
- Exclusions: DTOs, configs, exceptions, constants
- Report: `target/site/jacoco/`

### Frontend Testing

**Unit Tests:**
- Framework: Jest
- Configuration: `@angular-builders/jest`
- Location: `*.spec.ts` files
- Run: `npm test`
- CI: `npm run test:ci`

**Coverage:**
- Tool: Jest with Istanbul
- Report: `coverage/` directory
- SonarQube format: `coverage/sonarQube/sqr.xml`

### E2E Testing

**Framework:** Cypress 13.13
**Environments:** local, dev, ref
**Location:** `vz-licencecheck-e2e/cypress/`
**Commands:**
- Open UI: `npm run cy:open:local`
- Headless: `npm run cy:headless:local`

## Code Conventions

### Java/Backend

**Style:**
- Use Lombok annotations (@Getter, @Setter, @Builder, @Slf4j)
- MapStruct for object mapping (componentModel = "spring")
- Constructor injection for dependencies
- RestController for API endpoints

**Naming:**
- Controllers: `*Controller.java`
- Services: `*Service.java`, `*ServiceImpl.java`
- DTOs: `*Dto.java`
- Mappers: `*Mapper.java`
- Exceptions: `*Exception.java`

**Package Organization:**
- API layer: `api/*`
- Core infrastructure: `core/*`
- Business logic: `modules/*`
- External integrations: `integration/*`

**Logging:**
- Use SLF4J via Lombok @Slf4j
- Structured logging with MDC
- Log levels: ERROR, WARN, INFO, DEBUG

### TypeScript/Frontend

**Style:**
- Standalone components (Angular 17+)
- Reactive patterns with RxJS
- OnPush change detection strategy
- Signals for state management (Angular 17+)

**Naming:**
- Components: `*.component.ts`
- Services: `*.service.ts`
- Guards: `*.guard.ts`
- Interceptors: `*.interceptor.ts`
- Models: `*.model.ts`

**Code Quality:**
- ESLint for linting
- Prettier for formatting
- Husky for pre-commit hooks
- lint-staged for staged files

**Commands:**
- Lint: `npm run lint`
- Format: `npm run format`
- Prettier: `npm run prettier`

## Key Features and Flows

### Verification Flow

1. **Home Page** (`/`) - Landing and information
2. **Use Case Selection** (`/use-case`) - Select verification scenario
3. **QR Code Display** (`/scan-qr-code`) - Generate and display verification request QR
4. **Wallet Scan** - User scans with Swiyu Wallet
5. **Verification Result** (`/verification-result`) - Display success/failure

### Mock Mode (Local Development)

Configure in `application-local.yml`:
- Set `verifier.mock.failResponse: false` for success
- Set `verifier.mock.failResponse: true` for failure
- Set `verifier.mock.errorCode` to simulate specific errors
- See `ErrorCodeDto.java` for available error codes

## API Documentation

### Backend API

**Swagger UI:** http://localhost:8888/swagger-ui.html (local profile only)

**Key Endpoints:**
- `POST /api/verification/start` - Start verification process
- `GET /api/verification/status/{id}` - Check verification status
- `GET /api/verification/result/{id}` - Get verification result

### Frontend API Client

**Location:** `vz-licencecheck-ui/src/app/core/api/generated/`

**Generation:**
```bash
cd vz-licencecheck-ui
npm run generate:api
```

**Configuration:** OpenAPI Generator CLI
- Generator: angular-client-api
- Source: Backend OpenAPI spec
- Auto-formatted with Prettier post-generation

## Internationalization (i18n)

**Supported Locales:**
- de-CH (German - Switzerland) [default]
- fr-CH (French - Switzerland)
- it-CH (Italian - Switzerland)
- en-CH (English - Switzerland)
- rm (Romansh)

**Translation Files:**
- Location: `vz-licencecheck-ui/src/assets/i18n/`
- Format: JSON
- Loading: @ngx-translate/core with multi-translate-loader

## Security Considerations

### Backend Security

**Configuration:**
- CORS configured in `application-local.yml`
- CSP headers in `application.yml`
- jEAP security starter for OAuth2/OIDC
- Web security config in `WebSecurityConfig.java`

**Important:**
- No data persistence
- Secrets removed from repository
- Environment variables for sensitive config
- Production: Swagger disabled, source maps disabled

### Frontend Security

**Measures:**
- HTTP interceptors for error handling
- Route guards for navigation protection
- Oblique HTTP API interceptor
- CSP compliance in templates

## Development Workflow

### Branch Strategy

Work on designated feature branches:
- Branch naming: `claude/claude-md-<session-id>`
- Always commit and push to your assigned branch
- Never push to main/master without permission

### Git Operations

```bash
# Fetch latest changes
git fetch origin <branch-name>

# Commit changes
git add .
git commit -m "descriptive message"

# Push to branch
git push -u origin <branch-name>
```

### Code Review

Before committing:
1. Run linters and formatters
2. Run tests
3. Check for security issues
4. Verify no secrets committed

### Pre-commit Hooks

**Enabled via Husky:**
- Prettier formatting on staged files
- ESLint fixes on TypeScript files
- Runs automatically on `git commit`

## Important Files

### Configuration Files

- `pom.xml` - Root Maven configuration, module definitions
- `vz-licencecheck-service/pom.xml` - Backend dependencies and build
- `vz-licencecheck-ui/package.json` - Frontend dependencies and scripts
- `vz-licencecheck-ui/angular.json` - Angular build configuration
- `application.yml` / `application-local.yml` - Spring Boot configuration

### Documentation Files

- `README.md` - Project overview and setup
- `CONTRIBUTING.md` - Contribution guidelines
- `SECURITY.md` - Security policy
- `CHANGELOG.md` - Version history and changes
- `CLAUDE.md` - This file (AI assistant guide)

### Entry Points

- `Application.java` - Backend main class
- `main.ts` - Frontend bootstrap
- `app.component.ts` - Root Angular component
- `app.routes.ts` - Frontend routing

## External Dependencies

### Backend Integration

**Verifier Management Service:**
- Client: Retrofit-based REST client
- Location: `integration/verifiermanagement/`
- Configuration: `verifier-agent-management.endpoint`
- Mock: Available in local profile

**Configuration:**
- `ALLOWED_ISSUER_DID` - Allowed issuer DID for credentials
- `VERIFIER_SERVICE_ENDPOINT` - Verifier management service URL

### Frontend Integration

**Oblique Design System:**
- Swiss Federal Admin design system
- Version: 11.3.2
- Master layout with navigation
- Federal branding and styling

## Troubleshooting

### Common Issues

**Backend won't start:**
- Check Java version (must be 21+)
- Verify Maven build completed successfully
- Check port 8888 is not in use
- Ensure `spring.profiles.active=local` for local dev

**Frontend won't start:**
- Check Node version (must be 20+)
- Run `npm install` to install dependencies
- Check port 4201 is not in use
- Clear `node_modules/` and reinstall if needed

**Tests failing:**
- Ensure all dependencies installed
- Check for stale test data
- Run `mvn clean` before rebuilding
- For frontend: Delete `coverage/` and retry

**Build errors:**
- Check Maven and Node versions
- Clear Maven cache: `mvn clean`
- Clear Node cache: `npm clean-install`
- Check for compilation errors in code

### Debug Mode

**Backend:**
```bash
java -jar -Dspring.profiles.active=local -Dlogging.level.root=DEBUG ./vz-licencecheck-service/target/vz-licencecheck-service.jar
```

**Frontend:**
- Open browser DevTools (F12)
- Check Console tab for errors
- Check Network tab for API calls

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed contribution guidelines.

**Quick checklist:**
- Check for existing issues/PRs
- Follow code conventions
- Write tests for new features
- Update documentation
- Run linters and formatters
- Ensure all tests pass

## Resources

### Official Links
- [e-ID Public Beta](https://github.com/e-id-admin/eidch-public-beta)
- [FOITT](https://www.bit.admin.ch/)
- [e-ID Admin](https://www.eid.admin.ch/)

### Technology Documentation
- [Spring Boot](https://spring.io/projects/spring-boot)
- [Angular](https://angular.io/)
- [Oblique](https://oblique.bit.admin.ch/)
- [Retrofit](https://square.github.io/retrofit/)
- [MapStruct](https://mapstruct.org/)
- [Cypress](https://www.cypress.io/)

## Version History

Current Version: **1.11.0**

Recent changes:
- Refactored logging infrastructure
- Reorganized package structure
- Extended verification request with allowed-issuer-did
- Migration to Angular standalone components
- Integrated jEAP libraries

See [CHANGELOG.md](CHANGELOG.md) for full version history.

---

**Last Updated:** 2025-11-24
**Document Version:** 1.0
**Maintained by:** AI Assistants for AI Assistants
