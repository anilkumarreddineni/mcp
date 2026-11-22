# CLAUDE.md

Guidance for Claude Code in this repo. [README.md](README.md) is the user-facing source of truth for ports, endpoints, env vars and run steps; read it before changing behavior, and keep it in sync.

## What this is

A learning/demo system where Claude answers order questions through MCP tools:

```
chat-ui (Angular, 4200) --/api proxy--> mcp-client (8082) --Claude API (Spring AI)
                                             |
                                             +--MCP Streamable HTTP /mcp--> mcp-server (8080) --REST--> order-service (8081)
```

- `order-service`: plain REST, in-memory sample orders 1001-1005 in `OrderService` (no DB).
- `mcp-server`: exposes `order-service` as MCP tools (`listOrders`, `getOrderStatus`) in `tools/OrderTools.java` via `@McpTool`; calls it through `clients/OrderServiceClient` (`RestClient`).
- `mcp-client`: API-only backend. `config/ChatClientConfig` builds the `ChatClient` (system prompt, advisors: chat memory -> tool calling -> logger, MCP tools). Conversation id = `HttpSession` id. `config/ChatRequestLogFormatter` formats the Claude request log; `config/ClaudeApiLoggingConfig` (OkHttp interceptor) logs each Claude API call's method, URL, status and duration.
- `chat-ui`: Angular 20, standalone components, signals, zoneless. Talks only to `/api/chat`.

Git root is the parent `mcp/` folder; all projects live in `java/`. Each service is an independent Maven project (no parent POM, no shared module).

## Stack

- Java 17, Spring Boot 4.1.2, Spring AI 2.0.2 (`spring-ai-bom`), Lombok, Maven wrapper per service.
- Angular 20, TypeScript 5.9, Karma/Jasmine tests, Node 20.19+.
- Default model `claude-haiku-5-5` (`ANTHROPIC_MODEL` overrides).

## Commands

Dev machine is Windows; shell is PowerShell, so use `.\mvnw.cmd` (or `./mvnw` from Git Bash).

- Test a service: `cd <service>; .\mvnw.cmd test` (no API key needed)
- Run a service: `.\mvnw.cmd spring-boot:run`
- Start/stop everything: `start-all.bat` / `stop-all.bat` (order: order-service, mcp-server, mcp-client, chat-ui)
- UI: `cd chat-ui; npm install; npm start`; tests `npm test -- --watch=false --browsers=ChromeHeadless` (set `CHROME_BIN` to Edge if Chrome is missing; see README)
- Logs (Java services only): `<service>/logs/<service>.log` (git-ignored, cleared by `start-all.bat`)

After changing a service, run its tests before saying it's done.

## Code conventions (match existing code)

Java:
- Tabs for indentation, Spring Framework style: blank line after class opening brace and before the closing one, `this.` on field access, lambda params in parentheses `(entry) -> ...`, fluent chains broken with one leading `.` per line.
- Packages under `com.pge.<service>`: `controllers`, `services`, `clients`, `model`, `tools`, `config`.
- DTOs are `record`s; enums for status. `OrderStatus`/`OrderStatusResponse` are duplicated in `order-service` and `mcp-server` on purpose, so change both together.
- Constructor injection with Lombok `@RequiredArgsConstructor` and `private final` fields; `@Slf4j` for logging. Use an explicit constructor only when `@Value` is needed.
- Errors: domain-specific `RuntimeException`s with readable messages (e.g. `OrderNotFoundException`, `OrderServiceUnavailableException`). In MCP tools, throwing becomes an `isError: true` tool result. `mcp-client` maps failures to 503 with a friendly `reply`, blank input to 400.
- Comments explain *why* (non-obvious behavior), not what.
- Keep `mcp-client` starting even when `mcp-server` is down (`spring.ai.mcp.client.initialized=false`, pass the `ToolCallbackProvider` not its tools).

Java tests:
- Class names end in `Tests`; methods are descriptive camelCase sentences (`getOrderStatusThrowsNotFoundForUnknownOrder`).
- JUnit 5 + AssertJ + BDDMockito `given(...)`. Controllers: `@WebMvcTest` + `@MockitoBean` + `MockMvc`. Plain unit tests use `mock(...)` and construct the class directly. HTTP clients (`OrderServiceClientTests`) use `MockRestServiceServer`. Each service has one `@SpringBootTest` `contextLoads` test.
- Tests never call the real Claude API; `McpClientApplicationTests` sets a fake `spring.ai.anthropic.api-key`.

Angular/TypeScript:
- 2-space indent, single quotes, print width 100 (Prettier config in `package.json`, `.editorconfig`).
- `inject()` instead of constructor injection, `signal`/`viewChild`, `takeUntilDestroyed`. Feature components use separate `.html`/`.css` files (root `App` has a one-line inline template). Specs next to sources (`*.spec.ts`).
- User-facing error strings are exported constants (see `chat.service.ts`).

## When changing things, also update

- New/changed endpoint, port, env var, or MCP tool: [README.md](README.md) tables, and the diagrams [architecture.html](architecture.html) / [tool-calling.html](tool-calling.html) if they show it.
- New service or port: `start-all.bat`, `stop-all.bat`, `mcp-microservices.code-workspace`, `chat-ui/proxy.conf.json` if relevant.
- All diagram pages are also published as Claude artifacts (links in README); republish one if its HTML changes.

## Diagram pages (standalone HTML in `java/`, linked from README)

- [architecture.html](architecture.html), [tool-calling.html](tool-calling.html): describe this system, so keep them in sync with the code.
- [claude-mcp-configuration.html](claude-mcp-configuration.html), [copilot-mcp-configuration.html](copilot-mcp-configuration.html): how to add the Atlassian MCP server to Claude Code (CLI and VS Code share `~/.claude.json`) and GitHub Copilot (CLI and VS Code each have their own config). Not tied to this code; change only when those tools' setup changes.

## Safety

- Never commit `ANTHROPIC_API_KEY` or any secret; it comes only from the environment. Never log it (`ClaudeApiLoggingConfig` deliberately skips headers).
- `mcp-client` logs full prompts at DEBUG (includes user input). Keep that switch documented if logging changes.

## Git

- Main branch: `2026_Nov` (remote `origin` on GitHub); base PRs on it. Commit only when asked.
- Commit subject: short imperative sentence, optionally prefixed with a ticket key (`MCP-10 Clean the MCP project`, `JAVAAI-…`). Add a body explaining what changed and why for non-trivial commits.
