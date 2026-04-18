# TickTick OpenAPI

An unofficial OpenAPI 3.1 specification for the [TickTick Open API v1](https://developer.ticktick.com/).

TickTick does not publish a machine-readable spec; this file fills that gap so it can be consumed by API clients, code generators, MCP bridges (e.g. [Executor](https://executor.sh)), or documentation viewers.

## What's in the spec

- **Base URL**: `https://api.ticktick.com/open/v1`
- **Auth**: OAuth2 bearer token — `Authorization: Bearer <access_token>`
  - Authorize: `https://ticktick.com/oauth/authorize`
  - Token: `https://ticktick.com/oauth/token`
  - Scopes: `tasks:read`, `tasks:write`
- **Endpoints (11)**:
  - `GET    /project` — `listProjects`
  - `POST   /project` — `createProject`
  - `GET    /project/{projectId}` — `getProject`
  - `POST   /project/{projectId}` — `updateProject`
  - `DELETE /project/{projectId}` — `deleteProject`
  - `GET    /project/{projectId}/data` — `getProjectData` (project + tasks + columns)
  - `POST   /task` — `createTask`
  - `POST   /task/{taskId}` — `updateTask`
  - `GET    /project/{projectId}/task/{taskId}` — `getTask`
  - `POST   /project/{projectId}/task/{taskId}/complete` — `completeTask`
  - `DELETE /project/{projectId}/task/{taskId}` — `deleteTask`

## Usage

### Register an app and mint a token

1. Create an app at [developer.ticktick.com/manage](https://developer.ticktick.com/manage) to obtain a client id + secret.
2. Run the OAuth2 authorization-code flow to obtain an access token with the `tasks:read tasks:write` scopes.

### Point a client at the spec

```bash
# Swagger UI preview
open "https://petstore.swagger.io/?url=https://raw.githubusercontent.com/<owner>/<repo>/main/ticktick.openapi.yaml"

# OpenAPI Generator (example: TypeScript client)
openapi-generator-cli generate \
  -i ticktick.openapi.yaml \
  -g typescript-fetch \
  -o ./client
```

### Register with Executor MCP

```bash
executor call 'return await tools.executor.sources.add({
  kind: "openapi",
  name: "TickTick",
  specUrl: "https://raw.githubusercontent.com/<owner>/<repo>/main/ticktick.openapi.yaml",
  baseUrl: "https://api.ticktick.com/open/v1",
  auth: { kind: "bearer", token: process.env.TICKTICK_TOKEN }
})'
```

## Sources

The spec was synthesized from the following references:

- [TickTick Developer Portal](https://developer.ticktick.com/)
- [zapvine/ticktick.com.yaml](https://storage.googleapis.com/zapvine-prod.appspot.com/specs/ticktick.com.yaml) — partial community spec
- [ticktick-py](https://lazeroffmichael.github.io/ticktick-py/usage/api/) — unofficial Python client, documents endpoint shapes
- [Arcade TickTick auth provider](https://docs.arcade.dev/en/references/auth-providers/ticktick) — OAuth2 flow details

## License

MIT — this repository only contains a specification authored against publicly documented behavior. TickTick is a trademark of its respective owner; this project is not affiliated with or endorsed by TickTick.
