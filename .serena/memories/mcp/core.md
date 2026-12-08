# Penpot MCP

- Start at `mcp/README.md` for setup, server modes and release commands. The public high-level overview lives in `mcp/packages/server/data/initial_instructions.md`; API data generation is documented in `mcp/types-generator/README.md`.
- Plugin WebSocket, session ownership and reconnect: `mem:mcp/connections`. Save results and rollback delivery: `mem:mcp/save-and-rollback`. Remote client authorization and discovery: `mem:mcp/oauth`.

- Dedicated local app design and first-prototype scope (automatic connection, login handling, hidden editor): `mem:mcp/dedicated-app`. Read before implementing native app integration; covers component responsibilities, prototype checks and unresolved transport/lifecycle choices.

## Principles & Code Style

IMPORTANT: The mcp package use an idiomatic, object-oriented style (Java-esque principles).
* You keep each concern in exactly one home.
  A mechanism whose parts are only correct in combination is implemented as a single component/class, and its parts are private to it;
  expose a minimal public surface. Java-like encapsulation: If helper functions and constants are only used by one abstraction,
  make them internal to the respective class.
* For any non-trivial interfaces, you use functions/methods that expect explicitly typed abstractions
  rather than mere functions (i.e. use the strategy pattern, for example).
* Prefer declaring and instantiating concrete classes over defining only interfaces and using object literals.

Comments:
* When describing parameters, fields, constants, methods/functions and classes, you use a precise style, where the initial (elliptical) phrase
  clearly defines *what* it is. Any details then follow in subsequent sentences.
* When describing what blocks of code do, you also use an elliptical style and start with a lower-case letter unless
  the comment is a lengthy explanation with at least two sentences (in which case you start with a capital letter, as is
  required for sentences).

Syntax:
* Never use if blocks (or other blocks) without braces, even for single-line cases.

## Key Development Tasks

Class `PenpotMcpServer` is the key entrypoint.

### Adjusting the Prompts

The system prompt file (aka Penpot High-Level Overview) is located in
`packages/server/data/initial_instructions.md`.

### Adding a new Tool

1. Implement the tool class in `packages/server/src/tools/` by extending the `Tool` base class.
   IMPORTANT: Do not catch any exceptions in the `executeCore` method. Let them propagate to be handled centrally.
2. Register the tool in `PenpotMcpServer`.

Tools can be associated with a `PluginTask` that is executed in the plugin.
Many tools build on `ExecuteCodePluginTask`, as many operations can be reduced to code execution.

### Direct backend tools

- Use `PenpotBackendClient` for direct backend interaction; keep tool schemas aligned with the authoritative backend schemas.
- For `submit_feedback`, exclude feedback content from argument logs and report success as queued, not delivered.

## Local checks

- See `mem:scripts/ci` and `mem:testing`. Server type-checks read the built `mcp-common` package; rebuild it with `pnpm --filter mcp-common run build` from `mcp/` before diagnosing missing exports.
- Plugin tests use `ts.transpileModule`; do not upgrade past TypeScript 6 without replacing that dependency in the test harness. The Node test runner's `--experimental-strip-types` also rejects parameter properties: declare fields explicitly.
- Keep Pino transports disabled under `NODE_TEST_CONTEXT`; the transport worker can keep a child test process alive after its tests finish.
- The plugin uses published `@penpot/plugin-styles` but links `@penpot/plugin-types` from the workspace for `penpotMgmt`. Do not replace the link with a registry pin during a version bump. Verify that regenerating the lockfile produces no additional diff.
