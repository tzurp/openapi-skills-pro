
# OpenAPI Skills Pro

### Build the schema. Trust the schema. Run your API workflows from the schema.

OpenAPI Skills Pro is a self-contained OpenAPI and GraphQL CLI that extends the schema-centered workflow with code-first OpenAPI generation, schema and response validation, version comparison, local mock servers, and interactive HTML documentation. Its Skill bundle gives compatible agents the same schema-backed workflows developers use. The Annotator Skill helps teams move from API code to an OpenAPI contract; schema-first teams can validate, compare, document, and mock from that contract.

Like the Free version, Pro lets you prepare and send live API requests from OpenAPI schemas without maintaining Postman collections or code. With the Skill enabled, agents can also generate client code, tests, and other artifacts from the same schema.

**Status:** Actively maintained · **License:** Commercial ([license agreement](./LICENSE))

[View plans and purchase](https://www.bedekbyte.com/store/) · [Download installer](INSTALL.md)

![Platforms: Windows, macOS, Linux](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-blue)


![OpenAPI Skills Pro](https://raw.githubusercontent.com/tzurp/images/refs/heads/main/openapi-skills-pro-stripe.jpg)

## Who is Pro for?

- **Code-first developers:** use the Annotator Skill and `generate-openapi` to build an OpenAPI contract from API handlers.
- **Teams maintaining a contract:** validate schemas and responses, compare versions, and review potential breaking changes.
- **Teams building integrations:** generate local mock servers and interactive HTML documentation from schema artifacts.

## Why upgrade?

- **Create the missing contract:** annotate API handlers and generate an OpenAPI document from code-first projects.
- **Work with OpenAPI 3.1:** Pro supports OpenAPI 2.0, 3.0, and 3.1 schemas.
- **Check changes against the contract:** validate schemas and responses, then compare API versions to review contract changes and breaking-change findings.
- **Put the contract to work:** generate interactive docs and mock APIs, and let agents use the same schema-centered CLI workflows.

## From code-first to a schema-centered API

The `openapi-skills-annotator` Skill helps developers add OpenAPI annotations to existing API handlers. The CLI can then generate an OpenAPI document from those annotations. That document becomes the contract for schema exploration, validation, version comparison, documentation, mock servers, and agent workflows—the Annotator Skill is the bridge from source code to that shared schema-centered workflow.

## Get openapi-skills Pro

openapi-skills Pro is distributed as a self-contained installer. The installer attempts a system installation, and falls back to a per-user install if elevation is declined or unavailable. The installer prompts for your license key. The license file stays in your user profile.

These platforms are supported: Windows x64, macOS x64, macOS arm64 and Linux x64. 

After installation, verify that the CLI is available:

```bash
openapi-skills --help
```

>💡 **Code-first bootstrap tip:** If your project is still code-first and doesn’t yet have an OpenAPI schema, install the `openapi-skills-annotator` skill to annotate source code, then run `openapi-skills generate-openapi` to write the OpenAPI document.


## Pro capabilities

- OpenAPI 2.0, 3.0, and 3.1 support.
- Mock server: run a local mock API from generated schema artifacts.
- HTML schema export: generate interactive HTML documentation to share or host.
- Schema version comparison: compare API schemas operation by operation and review changes.
- Code-first OpenAPI bootstrap: generate OpenAPI annotations from API handlers and produce an OpenAPI document.
- Schema and response validation, request workflows, and agent workflows.
- Self-contained CLI installers for Windows, macOS, and Linux.

## Quick start

### Install openapi-skills Pro

Download the release package for your operating system from [your Lemon Squeezy orders](https://app.lemonsqueezy.com/my-orders). Extract it using the instructions below, then follow **INSTALL.txt** in the release directory to install and enter your license key. The installer configures the `openapi-skills` command and PATH.

#### Extract the Package

Extract the archive and open the extracted release directory. Then open **INSTALL.txt** and continue with the installation.

##### Linux/macOS

```bash
tar -xzf openapi-skills-pro-linux-*.tar.gz
# OR
tar -xzf openapi-skills-pro-macos-*.tar.gz

cd openapi-skills-pro-*-release
```

##### Windows

- Right-click the ZIP file and select **Extract All...**
- Open the extracted **openapi-skills-pro-windows-release** directory

Or in PowerShell:

```powershell
Expand-Archive -LiteralPath .\openapi-skills-pro-win-x64.zip -DestinationPath .
Set-Location .\openapi-skills-pro-windows-release
```

**Next:** Open **INSTALL.txt** in the release directory and follow the installation instructions.

At the end of installation, you’ll be prompted for your license key. Enter it to activate the CLI. If you prefer to activate later, you can do so from the installed CLI. For non-interactive activation, set `OPENAPISKILLSPRO__LICENSE_KEY` before running `openapi-skills activate`:

```powershell
$env:OPENAPISKILLSPRO__LICENSE_KEY = "your-license-key"
openapi-skills activate
```

On macOS or Linux, use `export OPENAPISKILLSPRO__LICENSE_KEY="your-license-key"` before running the activation command. The CLI also accepts the key directly with `--key` or from a file with `--license-file`:

```bash
openapi-skills activate --key YOUR_LICENSE_KEY
openapi-skills activate --license-file ./license-key.txt
```

These are options for the installed CLI's `activate` command, not options for the platform setup installer. The setup installer prompts for a key during installation.

### Install the Skill

Install the main skill with `--skills`. If your project has no OpenAPI schema yet, install the Annotator Skill too with `--skills-annotator`:

```bash
openapi-skills install --skills
openapi-skills install --skills --skills-annotator
openapi-skills install --skills --global
openapi-skills install --skills --skills-annotator --global
```
Choose a supported skill location in the prompt: `.cursor/skills/`, `.agent/skills/`, `.claude/skills/`, `.github/skills/`, or a custom path.

### Generate OpenAPI from annotations

```bash
openapi-skills generate-openapi --apis "src/routes/**/*.ts" --apis "docs/api/annotations/**/*.js" --out docs/api/generated/openapi.json --openapi-version 3.1.0
```

`--apis` is repeatable and required. `--out` and `--openapi-version` are required. The output extension determines the format: use `.json` for JSON or `.yaml`/`.yml` for YAML. Relative source patterns and output paths resolve from the current working directory unless `--project-root` is provided. The title defaults to `OpenAPI`, and the API version defaults to `1.0.0` (`--api-version` overrides it). This command writes only the OpenAPI document; it does not create `.openapi-skills` artifacts.

To generate YAML, change the output extension:

```bash
openapi-skills generate-openapi --apis "src/routes/**/*.ts" --out docs/api/generated/openapi.yaml --openapi-version 3.1.0
```

### Generate artifacts from a schema

```bash
openapi-skills generate https://petstore.swagger.io/v2/swagger.json --base-url=https://petstore.swagger.io/v2 --rename petstore
```

This creates:

```
.openapi-skills/
  petstore/
    endpoints.json
    schemas/
```

For single-API commands such as `list`, `request`, `get-env`, `set-env`, and
`mock-server`, `--api` may be omitted when exactly one API is installed. If no
API is available, generate one first. If multiple APIs are installed, the CLI
lists their names and asks you to pass `--api <apiName>`.

### Validate the schema

```bash
openapi-skills generate --validate https://petstore.swagger.io/v2/swagger.json
```

### Explore the API manually

```bash
openapi-skills list --api petstore --method POST --index 0:10
openapi-skills list --api petstore --method GET --path /pet --tag pet
openapi-skills describe addPet --api petstore
openapi-skills compare --surface --api petstore --api petstore-v2
openapi-skills compare --api petstore --api petstore-v2
openapi-skills compare --api petstore addPet --api petstore-v2 addPetV2
openapi-skills compare --api petstore --api petstore-v2 --op addPet
openapi-skills compare --api petstore --op getPetById --response
```

For response comparison, run a successful request first so the operation's
response artifact is available (you can use the built-in local mock server if no server is available to you; see below). Use `get-operation --response` to inspect that
saved artifact. It stores the response body under `body` and HTTP metadata under
`transport`. The compare command compares the body shape with the operation's
response schema:

```bash
openapi-skills request getPetById --api petstore
openapi-skills get-operation getPetById --api petstore --response
openapi-skills compare --api petstore --op getPetById --response
```

You can supply a complete response envelope inline instead. New envelopes use
`transport.status`; legacy envelopes with top-level `status` remain supported.
If the response input appears before `--op`, the directional diff is reversed;
the response schema defines the baseline shape when `--op` comes first.

```bash
openapi-skills compare --api petstore --op getPetById --response '{"body":{"id":88},"transport":{"status":200,"statusText":"OK"}}'
openapi-skills compare --api petstore --response '<base64url-json>' --response-encoded --op getPetById
```

### Prepare and execute a request manually

Use `--force-request` to regenerate the request artifact from the cached
operation schema without refreshing that schema. Use `--force` to refresh both
the operation schema and request artifact.

For simple edits, use `--patch-*` to set, append to, or delete existing request
paths. Typed flags are available for numbers and booleans; append one value at a
time by repeating the flag. For more advanced JSON updates, use
`--update-request`, `--update-request-encoded`, or `--update-request-file`
instead. Use the file option when shell quoting is unreliable. Choose exactly
one patching mode per command.

```bash
openapi-skills request addPet --api petstore --force --patch-set-num body.id=1 --patch-set body.name=Fluffy
```

Use `--update-request` when you need a JSON update such as:

```bash
openapi-skills request addPet --api petstore --force --update-request '{"body.id":1,"body.name":"Fluffy","body.status":""}' --omit-empty
```

For the same update from a JSON file, use:

```bash
openapi-skills request addPet --api petstore --force --update-request-file ./patch.json
```

The file contains the same flattened dot-notation JSON object accepted by
`--update-request`.

`--omit-empty` removes values that are exactly `""` only when the schema confirms that the field is optional. In this example, the optional empty `status` is omitted after the request updates are applied. Required fields are kept; `null`, `0`, `false`, empty arrays, and empty objects are preserved. If schema composition makes optionality unclear, the value is left unchanged. The cleaned request artifact is saved. Without `--omit-empty`, request behavior is unchanged. Use it for a single-operation request; multi-operation prepare-only requests do not support it.

To intentionally remove a specific field, use `"__delete__"` as that field's value with a JSON update option.
> 💡 **Tip**
>
> **You can also edit the request artifact directly for an operation, then run `openapi-skills request` again without `--force`**.
The response is saved in the same folder as the request:

```text
.openapi-skills/
└── petstore/
    └── schemas/
        └── getPetById/
            ├── request.json   ⟵ 💡Edit this request
            └── response.json  ⟵ Response is saved here
```

### Run a local mock server

```bash
openapi-skills mock-server --api petstore
```

The mock server serves routes from generated artifacts for the selected API and persists the running URL in `.openapi-skills/config.json` as `apis.<apiName>.mockUrl`. Once started, you can use it in either of two ways:

1. **Use any HTTP client:** Send requests directly to the reported mock server URL as if it were your API's base URL. This works with `fetch`, Axios, curl, Postman, Insomnia, or your own app.
2. **Use the CLI:** Add `--mock` to an `openapi-skills request` command to send that CLI request to the local mock server instead of the configured live `baseUrl`:

```bash
openapi-skills request addPet --api petstore --mock
```

The mock server also exposes a reserved `GET /mock-health` endpoint that returns a small JSON status payload:

```json
{ "ok": true, "apiName": "petstore", "status": "running" }
```

If a saved `response.json` exists, the mock server replays it. If it is missing, the server generates a deterministic JSON fallback from the available schema artifacts.

### Generate API docs

```bash
openapi-skills docs main-schema/openapi.json
openapi-skills docs main-schema/openapi.json --out docs/
openapi-skills docs main-schema/openapi.json --rename petstore --dark --open
openapi-skills docs https://example.com/openapi.json --out docs/
```

The `docs` command accepts an absolute path, a path relative to the project root, or an HTTP(S) URL to an OpenAPI 2/3 schema. It copies or downloads the schema into the output directory, generates an `index.html`, and starts a local HTTP server by default so the HTML Viewer can render reliably. The default output directory is `.openapi-skills/<schemaName>/out`, and `--rename` changes the schema name used in that default path.

Use `--dark` for the dark theme, `--open` to launch the browser, and `--no-serve` if you only want the generated files.

---

## Example agent request

With the Skill bundle installed, try the following prompt in Agent mode:

```text
/openapi-skills make live request to addPet with name "Fluffy" using the schema https://petstore.swagger.io/v2/swagger.json and base url https://petstore.swagger.io/v2. Show me the response.
```

The agent can:

- Parse the schema  
- Generate artifacts  
- Index endpoints  
- Prepare the request  
- Set `"name": "Fluffy"`  
- Execute it live  
- Show the response.

### Example questions you can ask the Skill if you feel stuck

To trigger the appropriate skill, invoke /openapi-skills or /openapi-skills-annotator once per session. After that, use natural-language prompts without repeating the slash command.

You can ask the active skill a question to progress in your work. For example:
 - `/openapi-skills What can you do?`
 - `How do I add an auth token to a live request?`

#### Examples for the `openapi-skills-annotator` skill (`--skills-annotator`)

The annotator can add OpenAPI annotations using the target language's comment syntax. Pass the annotated source files to `generate-openapi` with `--apis`.
After generating and validating the baseline schema, you can also ask the skill to review it for strong, evidence-backed candidates for reusable components. This helps surface worthwhile reuse without forcing one-off schemas into components.

| Natural language request | What the skill does |
|--------------------------|---------------------|
| "My API is defined in source code, but I don't have an OpenAPI file. Document its handlers using OpenAPI 3.1." | Creates API documentation from the API handlers and asks about details it cannot determine. |
| "I changed my API handlers. Update the OpenAPI file and check that it's valid." | Updates the source annotations, generates the schema, and validates it. |
| "Update the API docs to match the latest API handlers, and summarize what changed." | Refreshes the generated API reference files and reports API changes. |
| "Review the generated OpenAPI schema for strong, evidence-backed candidates for reusable components." | Identifies repeated or clearly named structures worth sharing, while keeping one-off schemas inline and preserving the contract. |
| "Create a browsable HTML reference from my finished OpenAPI file." | Passes the completed schema to `openapi-skills` to generate API documentation. |

---

## Examples of what AI agents can do when the Skill is enabled

In Agent mode, invoke the Skill with `/openapi-skills`, then describe what you want in natural language:

| Natural language request | CLI/Skill executed |
|--------------------------|--------------------|
| "Make a live request to addPet with name Fluffy." | Live API call via `request --update-request` |
| "Send addPet without optional fields that are empty strings." | Single-operation request with `request --omit-empty`; schema-required fields are preserved |
| "Show me the first POST operation." | Explore endpoints via `list` |
| "Describe the addPet operation." | Operation breakdown via `describe` |
| "Validate this API schema." | Schema validation via `generate --validate` |
| "Generate a Jest test for addPet." | Agent writes full Jest test using CLI metadata |
| "Create a Playwright API test for addPet." | Agent generates Playwright test using endpoint + schema |
| "Build a TypeScript API client for this API." | Agent generates typed client functions + models |
| "Create a 3-step scenario: add, fetch, delete pet." | Multi-step workflow via `request` |
| "Start a local mock server for petstore and send requests to it." | `mock-server`, then either use an HTTP client with the reported URL or use `request --mock` |

Agents combine CLI output with code generation to produce:
- typed API clients  
- integration & contract tests  
- Playwright API tests  
- mocks & fixtures  
- multi-step workflows  
- documentation  

Additional compare examples:

- "Compare addPet between v1 and v2." -> `compare --api ... --api ... --op addPet`
- "Show API surface changes between two specs." -> `compare --surface`

## 🎥 Video demo

A short video clip demonstrating the CLI in action is available here:

[https://github.com/tzurp/openapi-skills-cli/releases#release-video](https://github.com/tzurp/openapi-skills-cli/releases#release-video)

## Subscription Management

Manage your subscription using the customer portal link included in your purchase confirmation email.

If you no longer have the email, click [here](https://customer-portal.paddle.com/cpl_01m88mvksvpf18dgj4h7b29h96) or contact support at support@bedekbyte.com.

## Support

If you run into issues or have questions:

- Report bugs or request features via GitHub Issues: [https://github.com/tzurp/openapi-skills-pro/issues](https://github.com/tzurp/openapi-skills-pro/issues)
- General questions can be sent directly to: [support@bedekbyte.com](mailto:support@bedekbyte.com)
- Check CLI help for up-to-date usage:
  ```bash
  openapi-skills --help
  openapi-skills <command> --help
  ```

> **✨TIP**
>
> When opening an issue or sending an email, include the CLI version, the command you ran, and any relevant logs or schema snippets.

## Links

- Free openapi-skills CLI: [openapi-skills-cli](https://github.com/tzurp/openapi-skills-cli)
- Publisher website: [Bedekbyte](https://bedekbyte.com)

## Keywords

OpenAPI CLI, GraphQL CLI, API explorer, schema validation, schema diff, API version comparison, mock server, HTML API documentation, code-first OpenAPI, API testing, AI agent skills
```
