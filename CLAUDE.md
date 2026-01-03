# CLAUDE CODE CONFIGURATION - ELIZAOS PROJECT

This file contains project-specific configuration and preferences for Claude Code when working with the ElizaOS codebase.

---

## PROJECT INFORMATION

- **Working Directory:** `/home/user/BroadcastBot1`
- **Git Repository:** Yes
- **Main Branch:** `develop`
- **Current Version:** `1.7.1-alpha.3`
- **Project Type:** TypeScript Monorepo
- **Package Manager:** `bun@1.3.4` (CRITICAL: Never use npm or pnpm)
- **Node Version:** 23.3.0
- **Monorepo Tools:** Turbo 2.6.3, Lerna 9.0.3
- **TypeScript Version:** 5.9.3

---

## MONOREPO ARCHITECTURE

ElizaOS is organized as a monorepo with the following key packages:

### Core Packages

- **`packages/core`** - `@elizaos/core` - Foundation runtime, types, agents, and database
- **`packages/cli`** - `@elizaos/cli` - Command-line interface and agent runtime
- **`packages/client`** - Frontend React GUI (React 19, Vite, Tailwind CSS)
- **`packages/app`** - Tauri 2.6-based desktop/mobile application
- **`packages/server`** - Express.js backend server with WebSocket support

### Plugin & Template Packages

- **`packages/plugin-bootstrap`** - Default event handlers, actions, and providers (REQUIRED)
- **`packages/plugin-sql`** - DatabaseAdapter for Postgres and PGLite with Drizzle ORM
- **`packages/plugin-starter`** - Template for creating new plugins
- **`packages/plugin-dummy-services`** - Mock services for testing
- **`packages/plugin-quick-starter`** - Pre-configured quick start plugin
- **`packages/project-starter`** - Template for new projects
- **`packages/project-tee-starter`** - TEE (Trusted Execution Environment) project template

### Utility & Infrastructure Packages

- **`packages/api-client`** - `@elizaos/api-client` - Type-safe API client for ElizaOS server
- **`packages/config`** - `@elizaos/config` - Shared configuration utilities and TypeScript configs
- **`packages/service-interfaces`** - `@elizaos/service-interfaces` - Service interface definitions
- **`packages/test-utils`** - `@elizaos/test-utils` - Shared testing utilities
- **`packages/elizaos`** - `@elizaos/elizaos` - Wrapper/alias package

---

## COMMON COMMANDS

### Package Management & Building

```bash
bun install              # Install dependencies
bun run build            # Build all packages (excludes docs)
bun run build:docs       # Build documentation only
bun run build:cli        # Build CLI package specifically
bun run build:core       # Build core package specifically
bun run build:client     # Build client package specifically
```

### Development & Running

```bash
bun start                # Start CLI with agent runtime
bun run start:debug      # Start with debug logging
bun run start:app        # Start Tauri application
bun run dev              # Development mode with auto-rebuild

# Package-specific development
cd packages/cli && bun run dev          # CLI development mode
cd packages/client && bun run dev       # Client development mode
cd packages/core && bun run watch       # Core watch mode
```

### Testing

```bash
bun test                 # Run tests (excludes plugin-starter, docs, sql plugin)
bun run test:client      # Test client package only
bun run test:core        # Test core package only
bun run test:app         # Test app package only

# Package-specific testing (run from package directory)
cd packages/core && bun test           # Test core package directly
cd packages/cli && bun test            # Test CLI package directly
bun test src/specific-file.test.ts     # Run specific test file
```

### Code Quality

```bash
bun run lint             # Run linting and prettier
bun run format           # Format code with prettier
bun run format:check     # Check formatting without changes
bun run pre-commit       # Run pre-commit linting script

# Package-specific linting/formatting
cd packages/core && bun run lint
cd packages/cli && bun run format
```

### Database & Migration

```bash
bun run migrate          # Run database migrations
bun run migrate:generate # Generate new migrations
```

### Docker Operations

```bash
bun run docker:build    # Build Docker image
bun run docker:run      # Run Docker container
bun run docker:bash     # Access container shell
bun run docker:start    # Start container
bun run docker          # Build, run, and access container
```

### Release Management

```bash
bun run release         # Full release process
bun run release:alpha   # Release alpha version
```

---

## CRITICAL RULES

### Package Management

- **NEVER USE `npm` OR `pnpm`**
- **ALWAYS USE `bun` FOR ALL PACKAGE MANAGEMENT AND SCRIPT EXECUTION**
- **IF A COMMAND DOESN'T WORK:** Check `package.json` in the relevant package directory for correct script names
- Use `bun` for global installs: `bun install -g @elizaos/cli`

### Workspace Dependencies

- **ALWAYS USE `workspace:*` FOR ALL `@elizaos/` PACKAGE DEPENDENCIES**
- **NEVER USE HARDCODED VERSIONS** for internal monorepo packages
- **Example of CORRECT usage:**
  ```json
  {
    "dependencies": {
      "@elizaos/core": "workspace:*",
      "@elizaos/plugin-sql": "workspace:*",
      "@elizaos/server": "workspace:*"
    }
  }
  ```
- **Example of INCORRECT usage:**
  ```json
  {
    "dependencies": {
      "@elizaos/core": "1.4.2", // ❌ Don't use hardcoded versions
      "@elizaos/plugin-sql": "^1.4.0", // ❌ Don't use version ranges
      "@elizaos/server": "latest" // ❌ Don't use version tags
    }
  }
  ```
- **RATIONALE:** Workspace references ensure proper monorepo dependency resolution and prevent version conflicts

### Process Execution

- **NEVER USE `execa` OR OTHER PROCESS EXECUTION LIBRARIES**
- **NEVER USE NODE.JS APIS LIKE `execSync`, `spawnSync`, `exec`, `spawn` FROM `child_process`**
- **ALWAYS USE `Bun.spawn()` FOR SPAWNING PROCESSES**
- **USE THE EXISTING `bun-exec` UTILITY:** Located at `packages/cli/src/utils/bun-exec.ts` which provides:
  - `bunExec()` - Main execution function with full control
  - `bunExecSimple()` - For simple command execution
  - `bunExecInherit()` - For interactive commands
  - `commandExists()` - To check if commands exist
- **Example usage:**

  ```typescript
  import { bunExec, bunExecSimple } from '@/utils/bun-exec';

  // Simple command
  const output = await bunExecSimple('git status');

  // Full control
  const result = await bunExec('bun', ['test'], { cwd: '/path/to/dir' });
  ```

  **IMPORTANT:** Even in test files, avoid using Node.js `execSync` or other child_process APIs. Use the bun-exec utilities or Bun.spawn directly.

### Event Handling

- **NEVER USE `EventEmitter` FROM NODE.JS**
- **EventEmitter has compatibility issues with Bun and should be avoided**
- **ALWAYS USE BUN'S NATIVE `EventTarget` API INSTEAD**
- **When migrating from EventEmitter:**
  - Extend `EventTarget` instead of `EventEmitter`
  - Use `dispatchEvent(new CustomEvent(name, { detail: data }))` instead of `emit(name, data)`
  - Wrap handlers to extract data from `CustomEvent.detail`
  - Maintain backward-compatible API when possible
- **Example migration:**

  ```typescript
  // ❌ WRONG - Don't use EventEmitter
  import { EventEmitter } from 'events';
  class MyClass extends EventEmitter {
    doSomething() {
      this.emit('event', { data: 'value' });
    }
  }

  // ✅ CORRECT - Use EventTarget
  class MyClass extends EventTarget {
    private handlers = new Map<string, Map<Function, EventListener>>();

    emit(event: string, data: any) {
      this.dispatchEvent(new CustomEvent(event, { detail: data }));
    }

    on(event: string, handler: (data: any) => void) {
      const wrappedHandler = ((e: CustomEvent) => handler(e.detail)) as EventListener;
      if (!this.handlers.has(event)) {
        this.handlers.set(event, new Map());
      }
      this.handlers.get(event)!.set(handler, wrappedHandler);
      this.addEventListener(event, wrappedHandler);
    }
  }
  ```

### Git & GitHub

- **ALWAYS USE `gh` CLI FOR GIT AND GITHUB OPERATIONS**
- Use `gh` commands for creating PRs, issues, releases, etc.
- **WHEN USER PROVIDES GITHUB WORKFLOW RUN LINK:** Use `gh run view <run-id>` and `gh run view <run-id> --log` to get workflow details and failure logs
- **NEVER ADD CO-AUTHOR CREDITS:** Do not include "Co-Authored-By: Claude" or similar co-authoring credits in commit messages or PR descriptions

### Development Branch Strategy

- **Base Branch:** `develop` (NOT `main`)
- **Create PRs against `develop` branch**
- **Main branch is used for releases only**

### ElizaOS CLI Usage

- **The `elizaos` CLI** is built from `packages/cli`
- **INTENDED FOR:** Production use by developers/users of the project
- **DO NOT USE THE `elizaos` CLI WITHIN THE `eliza` MONOREPO ITSELF**
- **The `elizaos` CLI is for external consumers, NOT internal monorepo development**
- **For monorepo development:** Use `bun` commands directly

### ElizaOS Test Command

The `elizaos test` command runs tests for ElizaOS projects and plugins:

```bash
elizaos test [path]           # Run all tests (component + e2e)
elizaos test -t component     # Run only component tests
elizaos test -t e2e          # Run only e2e tests
elizaos test --name "test"   # Filter tests by name (case sensitive)
elizaos test --skip-build    # Skip building before tests
elizaos test --port <port>   # Port for e2e tests
elizaos test --skip-type-check  # Skip TypeScript validation
```

**Test Types:**

- **Component Tests:** Unit tests via `bun test` - test individual modules/components in isolation
- **E2E Tests:** Full integration tests via ElizaOS TestRunner - test complete agent runtime with server, database, and plugins

**Context Support:**

- Works in both monorepo packages and standalone projects created with `elizaos create`
- Automatically detects project type and adjusts paths accordingly
- For plugins: Creates default Eliza character as test agent
- For projects: Uses agents defined in project configuration

**Note:** The test command does NOT run Cypress or other UI tests - only ElizaOS-specific tests

---

## ARCHITECTURE PATTERNS

### Core Dependencies

- **Central Dependency:** Everything depends on `@elizaos/core` or `packages/core`
- **No Circular Dependencies:** Core cannot depend on other packages
- **Import Pattern:** Use `@elizaos/core` in package code, `packages/core` in internal references

### Key Abstractions

- **Channel → Room Mapping:** Discord/Twitter/GUI channels become "rooms"
- **Server → World Mapping:** Servers become "worlds" in agent memory
- **UUID System:** All IDs swizzled with agent's UUID into deterministic UUIDs

### Component Types

- **Actions:** Define agent capabilities and response mechanisms
- **Providers:** Supply dynamic contextual information (agent's "senses")
- **Evaluators:** Post-interaction cognitive processing
- **Tasks:** Manage deferred, scheduled, and interactive operations
- **Services:** Enable AI agents to interact with external platforms
- **Plugins:** Modular extensions for enhanced capabilities

### CRITICAL: ElizaOS Component Clarifications

**NEVER CONFUSE THESE CONCEPTS:**

#### Services vs Providers

- **Services** (`extends Service`):

  - Manage state and external integrations
  - Handle API connections, SDKs, databases
  - Perform business logic and transactions
  - Examples: `WalletService`, `DatabaseService`, `TwitterService`
  - Accessed via: `runtime.getService('serviceName')`

- **Providers** (`extends Provider`):
  - Supply READ-ONLY contextual information
  - Format data for agent prompts
  - Never modify state or call external APIs
  - Examples: `TimeProvider`, `FactProvider`, `BoredomProvider`
  - Return formatted strings via `get()` method

#### Actions vs Evaluators

- **Actions** (`extends Action`):

  - Handle user commands and requests
  - Parse user input and validate parameters
  - Execute operations (via Services)
  - Return responses to users
  - **MUST return `Promise<ActionResult>`** for proper action chaining
  - Use `callback()` to send messages to users
  - Return `ActionResult` to pass data to next action in chain

- **Evaluators** (`extends Evaluator`):
  - Process AFTER interactions complete
  - Enable agent learning and reflection
  - Analyze interaction outcomes
  - Update agent memory/knowledge
  - NOT for parsing input or monitoring

#### Correct Architecture Pattern

```
User Input → Action → Service → External API/SDK
                ↓
            Provider → Context for prompts
                ↓
        Post-interaction → Evaluator → Learning
```

#### Plugin Structure

```typescript
interface Plugin {
  name: string;
  description: string;
  actions: Action[]; // User interactions
  services: Service[]; // Stateful integrations (REQUIRED for external APIs)
  providers: Provider[]; // Context suppliers (read-only)
  evaluators?: Evaluator[]; // Post-interaction processors (optional)
}
```

#### Action Handler Example

```typescript
handler: async (runtime, message, state, options, callback): Promise<ActionResult> => {
  try {
    // 1. Get service and process
    const service = runtime.getService<MyService>('myService');
    const result = await service.process(message.content);

    // 2. Send message to user via callback
    await callback({
      text: `Processed successfully: ${result}`,
      action: 'MY_ACTION',
    });

    // 3. Return ActionResult for action chaining
    return {
      success: true,
      text: 'Operation completed',
      values: { processedData: result },
      data: { actionName: 'MY_ACTION', result },
    };
  } catch (error) {
    await callback({ text: 'Error occurred', error: true });
    return { success: false, error };
  }
};
```

**Common Mistakes to Avoid:**

- Using Providers to execute transactions → Use Services
- Using Evaluators to parse user input → Use Actions
- Direct Action → External API calls → Always go through Services
- Providers with state-changing methods → Providers are read-only
- Forgetting to return ActionResult → Breaks action chaining
- Confusing callback vs return → Callback for chat, return for chaining

### Database Architecture

- **ORM:** Drizzle ORM 0.45.0 with IDatabaseAdapter interface
- **Adapters:** PGLite (local development), PostgreSQL (production)
- **Default:** PGLite for lightweight development
- **Migrations:** drizzle-kit with automated migration scripts
- **Migration Testing:** Comprehensive migration tests in `packages/plugin-sql/src/__tests__/migration/`

### Recent Architectural Changes (IMPORTANT)

These recent changes represent critical architectural decisions that must be followed:

#### 1. Process Execution Migration (v1.7.x)
- **OLD (DEPRECATED):** `execa`, Node.js `child_process` APIs (`execSync`, `spawn`, etc.)
- **NEW (REQUIRED):** Bun.spawn() API exclusively
- **Utility Location:** `packages/cli/src/utils/bun-exec.ts`
- **Available Functions:**
  - `bunExec()` - Full control over process execution
  - `bunExecSimple()` - Simple command execution with output
  - `bunExecInherit()` - Interactive command execution
  - `commandExists()` - Check if command is available
- **Rationale:** Better Bun compatibility, improved performance, reduced dependencies

#### 2. Event System Migration (v1.7.x)
- **OLD (DEPRECATED):** Node.js `EventEmitter`
- **NEW (REQUIRED):** Bun's native `EventTarget` API with `CustomEvent`
- **Pattern:**
  ```typescript
  // Extend EventTarget instead of EventEmitter
  class MyClass extends EventTarget {
    emit(event: string, data: any) {
      this.dispatchEvent(new CustomEvent(event, { detail: data }));
    }

    on(event: string, handler: (data: any) => void) {
      const wrappedHandler = ((e: CustomEvent) => handler(e.detail)) as EventListener;
      this.addEventListener(event, wrappedHandler);
    }
  }
  ```
- **Rationale:** EventEmitter has compatibility issues with Bun

#### 3. Build System Standardization
- **Each package** has a `build.ts` file using shared `build-utils.ts`
- **Dual builds** for browser + Node.js where needed (e.g., plugin-sql)
- **TypeScript declarations** compiled separately via `tsc`
- **CLI Pre-build tasks:** Version generation, template copying

#### 4. Testing Evolution
- **Moved from mocks to real integrations** in server tests
- **Increased test coverage** with migration tests in plugin-sql
- **Standardized timeout:** 60000ms for all tests (configured in bunfig.toml)

---

## DEVELOPMENT WORKFLOW

### Before Starting Any Task

1. **Understand requirement completely**
2. **Research all affected files and components**
3. **Create detailed implementation plan**
4. **Identify all possible risks and negative outcomes**
5. **ALWAYS evaluate if parallel claude code agents can be used** - Run multiple Task agents concurrently whenever possible for maximum performance

### Implementation Process

1. **Write comprehensive tests first when possible**
2. **Implement solution iteratively**
3. **Never use stubs or incomplete code**
4. **Continue until all stubs are replaced with working code**
5. **Test thoroughly - models hallucinate frequently**

### Testing Philosophy

- **Test Framework:** bun:test EXCLUSIVELY - NEVER use jest, vitest, mocha, or any other testing framework
- **All tests must pass successfully before considering code complete**
- **Prefer real integration tests that cover entire functionality flow over isolated unit tests**
- **E2E Tests:** Use actual runtime with real integrations
- **Unit Tests:** Use bun:test with standard primitives
- **Always verify tests pass before declaring changes correct**
- **First attempts are usually incorrect - test thoroughly**

---

## TASK COMPLETION VERIFICATION

### BEFORE CONSIDERING ANY TASK COMPLETE:

1. **CHECK IF ALL RELEVANT TESTS ARE PASSING**
2. **Run package-specific tests** if working on a specific package
3. **Run `bun test`** in monorepo root to test almost all packages
4. **Run `bun run build`** to ensure code builds successfully
5. **Run `bun run lint`** to check code formatting and style
6. **REFLECT:** Are all tests passing? Did you cut any corners? Are there any build issues?

### Testing Commands by Scope

```bash
# Full test suite (recommended)
bun test

# Package-specific testing (run from package directory)
cd packages/core && bun test
cd packages/cli && bun test
cd packages/client && bun test

# Run specific test files
bun test src/path/to/file.test.ts
bun test --watch                        # Watch mode for development

# Build verification
bun run build
```

---

## CODE STYLE GUIDELINES

### Language & Patterns

- **TypeScript with proper typing for all new code**
- **NEVER use any, never, or unknown types - always opt for specific types that accurately represent the data**
- **Ensure code is free of TypeScript errors or warnings - code must compile without issues**
- **Prefer iteration and modularization over code duplication**
- **Comprehensive error handling required**
- **Clear separation of concerns**

### Naming Conventions

- **Variables:** `camelCase` (e.g., `isLoading`, `hasError`)
- **Functions:** `camelCase` (e.g., `searchResults` vs `data`)
- **React Components:** `PascalCase` (e.g., `DashboardMenu`)
- **Props Interfaces:** `PascalCase` ending with `Props` (e.g., `DashboardMenuProps`)
- **File Names:** Match main export (e.g., `DashboardMenu.tsx`, `dashboardLogic.ts`)

### File Organization

- **Follow existing patterns in codebase**
- **Use descriptive variable and function names**
- **Comment complex logic**
- **Don't comment change notes**
- **Never omit code or add "// ..." as it risks breaking the codebase**

---

## ENVIRONMENT CONFIGURATION

### Required Environment Variables

```bash
# Model Provider (at least one required)
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key

# Database (optional - defaults to PGLite)
POSTGRES_URL=your_postgres_connection_string

# Logging
LOG_LEVEL=info  # Options: fatal, error, warn, info, debug, trace
```

### Optional Service Keys

```bash
# Discord
DISCORD_APPLICATION_ID=
DISCORD_API_TOKEN=

# Telegram
TELEGRAM_BOT_TOKEN=

# Twitter
TWITTER_TARGET_USERS=
TWITTER_DRY_RUN=false

# Blockchain
EVM_PRIVATE_KEY=
SOLANA_PRIVATE_KEY=
```

---

## IMPORTANT FILES & LOCATIONS

### Root Configuration Files

- **`package.json`** - Root monorepo configuration with workspace definitions
- **`turbo.json`** - Turbo build pipeline configuration with task dependencies and caching
- **`lerna.json`** - Lerna 9.0.3 publishing config (version: 1.7.1-alpha.3, branch allowlist)
- **`tsconfig.json`** - Global TypeScript configuration with path aliases
- **`bunfig.toml`** - Bun runtime config, test timeout (60000ms), coverage settings
- **`.cursorrules`** - Cursor IDE development rules (7.5KB)
- **`.npmrc`** - NPM configuration (prefer offline mode)
- **`renovate.json`** - Automated dependency updates
- **`docker-compose.yaml`** - Local development environment
- **`Dockerfile`** - Production container image

### Key Source Files

- **`packages/core/src/types/index.ts`** - All core type definitions
- **`packages/core/src/runtime.ts`** - Main runtime implementation
- **`packages/cli/src/index.ts`** - CLI entry point
- **`.env.example`** - Environment variable template

### Documentation

- **`README.md`** - Main project documentation
- **`AGENTS.md`** - Comprehensive agent documentation (45k+ tokens)
- **`CHANGELOG.md`** - Version history
- **`scripts/dev-instructions.md`** - Developer context and guidance

---

## DEVELOPMENT PRINCIPLES

### Flow - Always Plan First

- **Bug Fixes:** First identify the bug, research ALL related files, create complete change plan
- **Impact Analysis:** Identify all possible errors and negative outcomes from changes
- **Documentation:** Create thorough implementation plan BEFORE writing any code
- **Risk Assessment:** Thoroughly outline all risks and offer multiple approaches

### No Stubs or Incomplete Code

- **Never** use stubs, fake code, or incomplete implementations
- **Always** continue writing until all stubs are replaced with finished, working code
- **No POCs:** Never deliver proof-of-concepts - only finished, detailed code
- **Iteration:** Work on files until they are perfect, testing and fixing until all tests pass

### Test-Driven Development

- Models hallucinate frequently - thorough testing is critical
- Verify tests are complete and passing before declaring changes correct
- First attempts are usually incorrect - test thoroughly
- Write tests before implementation when possible

---

## IMPORTANT NOTES

### Memory System

- Each agent has a fully separate and unique set of UUIDs to describe the same world, rooms, etc
- Uses deterministic UUID generation
- All IDs swizzled with agent's UUID for consistency

### Plugin Architecture

- All components integrate through the runtime
- Services are the state management layer
- Actions drive agent behavior
- Providers supply context
- Evaluators enable learning and reflection
- HTTP routes with "public" exposed as HTML tabs (must have "name" property)

### Compatibility

- Maintain backwards compatibility in changes
- Consider migration paths for proposed changes

---

## TROUBLESHOOTING

### Common Issues

1. **Build Failures:** Check TypeScript errors with `bun run build`
2. **Test Failures:** Run `bun test` and check individual package tests
3. **Import Errors:** Verify correct use of `@elizaos/core` vs `packages/core`
4. **Environment Issues:** Check `.env` file against `.env.example`

### Performance Considerations

- Agent perspective is key for all abstractions
- Services maintain system state
- Access pattern: `getService(serviceName)`
- Services can call each other, actions can access services

### Getting Help

- Check existing documentation in `packages/docs/`
- Review `.cursorrules` for architectural guidance
- Review `scripts/dev-instructions.md` for developer context
- Review `AGENTS.md` for repository guidelines
- Look at existing patterns in similar packages
- Test changes thoroughly before considering complete

---

## CI/CD & GITHUB WORKFLOWS

### GitHub Actions Workflows

The repository uses **17 GitHub Actions workflows** for automated testing, building, and deployment:

#### Main Workflows
- **`.github/workflows/ci.yaml`** - Primary CI pipeline (test, lint, build)
- **`.github/workflows/pr.yaml`** - Pull request validation
- **`.github/workflows/release.yaml`** - Release automation
- **`.github/workflows/image.yaml`** - Docker image building

#### Package-Specific Testing
- **`.github/workflows/core-package-tests.yaml`** - @elizaos/core unit tests with coverage
- **`.github/workflows/cli-tests.yml`** - CLI tests (Linux, macOS, Windows)
- **`.github/workflows/plugin-sql-tests.yaml`** - Database plugin and migration tests
- **`.github/workflows/client-cypress-tests.yml`** - React client Cypress component/E2E tests
- **`.github/workflows/tauri-ci.yml`** - Desktop application builds

#### Specialized Workflows
- **`.github/workflows/tee-build-deploy.yml`** - TEE environment builds
- **`.github/workflows/codeql.yml`** - Security scanning (CodeQL)
- **`.github/workflows/claude-code-review.yml`** - AI-powered code review
- **`.github/workflows/jsdoc-automation.yml`** - Documentation generation
- **`.github/workflows/generate-readme-translations.yml`** - README translations
- **`.github/workflows/update-news.yml`** - News/changelog updates

### CI Pipeline Structure (ci.yaml)

```yaml
jobs:
  test:
    - Setup: Node 23, Bun 1.3.4
    - Create test environment file
    - Run: cd packages/core && bun test:coverage --timeout 60000
    - Upload coverage reports

  lint-and-format:
    - bun run format:check
    - bun run lint

  build:
    - bun run build (all packages except app/config)
```

### Required Environment Variables for CI
- `OPENAI_API_KEY` - For LLM integration tests
- `TURBO_TOKEN` - Turbo cache authentication
- `TURBO_TEAM` - Turbo team identifier

### Commit Message Conventions

Use **Conventional Commits** format:
- `feat:` - New features
- `fix:` - Bug fixes
- `chore:` - Maintenance tasks
- `docs:` - Documentation changes
- `test:` - Test additions/changes
- Optional scope: `fix(server):`, `feat(cli):`, etc.
- Use `[skip ci]` suffix for docs-only changes

### Pull Request Requirements

Before merging, PRs must:
1. ✅ Pass all CI checks (tests, lint, build)
2. ✅ Include clear description and test plan
3. ✅ Link related issues
4. ✅ Update relevant documentation
5. ✅ Include screenshots for UI changes
6. ✅ Keep changes scoped to one concern
7. ✅ Target the `develop` branch (not `main`)

---

## BUILD SYSTEM DETAILS

### Turbo Pipeline Configuration

The build system uses **Turbo 2.6.3** for orchestrating parallel builds with intelligent caching:

#### Build Task Dependencies
```
build: Depends on ^build (all dependency packages)
server#build: Depends on client#build + ^build
start/dev: Persistent tasks, depend on core build
test: Caches in coverage/ directory
migrate: Cache disabled (always fresh)
```

#### Package Build Order
1. **Core packages** built first (@elizaos/core)
2. **Plugins and utilities** built in parallel
3. **Client** built before server (server serves client static files)
4. **CLI and app** built last

### Build Utilities (build-utils.ts)

Shared build configuration located at `/home/user/BroadcastBot1/build-utils.ts`:

```typescript
interface ElizaBuildOptions {
  root?: string;              // Package root directory
  entrypoints?: string[];     // Entry files to build
  outdir?: string;            // Output directory (default: dist/)
  target?: 'node' | 'bun' | 'browser';
  external?: string[];        // External dependencies
  sourcemap?: boolean | 'linked' | 'inline' | 'external';
  minify?: boolean;
  format?: 'esm' | 'cjs';     // Module format (ESM only)
  assets?: Array<{ from: string; to: string }>;
  isCli?: boolean;            // CLI-specific handling
  generateDts?: boolean;      // Generate .d.ts files
}
```

### Build Output Structure

Each package outputs to `dist/` directory:
```
packages/*/dist/
├── index.js              # Main bundle
├── index.d.ts           # Type declarations
├── index.js.map         # Source map
└── [other modules]
```

---

## EXAMPLES & STANDALONE USAGE

The `examples/` directory contains standalone ElizaOS usage patterns:

- **`standalone.ts`** - Basic agent message processing
- **`standalone-cli-chat.ts`** - Interactive CLI chat interface
- **`jobs-api-example.ts`** - Job queue and task management
- **`jobs-api-client-example.ts`** - API client usage patterns
- **`generate-text.ts`** - Text generation examples
- **`test-addagents-auto.ts`** - Multi-agent coordination

### Running Examples

```bash
cd examples/

# Interactive chat
OPENAI_API_KEY=your_key bun run standalone-cli-chat.ts

# Basic usage
OPENAI_API_KEY=your_key bun run standalone.ts

# Job queue example
bun run jobs-api-example.ts
```

---

_This configuration file should be referenced at the start of any ElizaOS development session to ensure proper setup and adherence to project standards._
