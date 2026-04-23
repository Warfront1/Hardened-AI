# Secure AI Usage

---

## The Two Extremes

Most developers fall into one of two patterns when using AI tools for coding. Both sacrifice either security or productivity:

### Extreme 1: Manual Copy-Paste (Overly Cautious)

The developer trusts nothing. Every interaction requires manually copying code snippets from their IDE into a browser-based AI chat, then copying the response back.

```mermaid
sequenceDiagram
    participant IDE as IDE (VS Code)
    participant User
    participant Browser as Chrome Browser
    participant ChatGPT

    IDE->>User: Code visible in editor
    User->>User: Select and copy code snippet
    User->>Browser: Alt+Tab to Chrome
    Browser->>ChatGPT: Paste code into chat
    User->>ChatGPT: Type prompt/question
    ChatGPT->>Browser: Generate response
    User->>User: Read and copy output
    User->>IDE: Alt+Tab back to VS Code
    User->>IDE: Paste modified code
```
**Strengths:**
- Simple, albeit tedious, workflow that even non-tech-savvy users can execute.
- Can limit the AI's ability to access sensitive code, files, and/or secrets.

**Problems:**
- Slow and tedious
- Manual transcription errors when copying/pasting
- The AI often lacks the proper context to answer requests correctly
- Scales poorly for iterative workflows
- Context switching fatigue (IDE → Browser → IDE)

### Extreme 2: Full System Access (Overly Trusting)

The developer installs an AI agent directly on their primary machine with unrestricted access to their entire codebase and file system.

```mermaid
sequenceDiagram
    participant User
    participant ClaudeCode as Claude Code
    participant FileSystem as File System
    participant Secrets as ~/.ssh/, .env, .aws/

    User->>ClaudeCode: Install on primary machine
    User->>ClaudeCode: Open project workspace
    ClaudeCode->>FileSystem: Scan entire directory
    ClaudeCode->>Secrets: Read credentials & keys
    ClaudeCode->>FileSystem: Execute shell commands
    ClaudeCode->>FileSystem: Read/write any file
```
**Strengths:**
- The development cycle is fast as the AI has powerful tooling that allows it to execute, create, read, update, delete files/code, and much more. 

**Problems:**
- Often requires the developer to watch the AI agent like a hawk
- AI will eventually prompt to access other parts of the host system.
- Developers will get tired of looped reprompts and enable "god"/"brave" modes allowing AI full access.
- AI agent can/will access sensitive files (`.env`, `.ssh/`, `.git-credentials`)
- No boundary between credentials and code
- Risk of accidental or malicious data exfiltration
- Risk of the agent deleting or modifying files you didn't intend it to.
---

## The Solution: The Balanced Approach

Run AI agents in isolated environments with controlled access to only the resources they need.

```mermaid
graph TB
    User[Developer]
    Code[Project Code]
    Secrets[Secrets & Credentials]
    Proxy[Sandbox Network Proxy]
    Provider[AI Provider<br/>AWS Bedrock, OpenAI,<br/>Anthropic, Ollama, Self-Hosted]

    subgraph Sandbox[Docker Sandbox]
        Agent[Agent Harness<br/>Claude Code, Codex, OpenCode]
    end

    User -->|Interacts with| Sandbox
    Agent -->|Read/Write| Code
    Agent -->|API calls| Proxy
    Proxy -->|Forwards to| Provider
    Secrets -.->|Isolated from| Sandbox

    style Sandbox fill:#e1f5e1
    style Proxy fill:#fff4e1
    style Secrets fill:#ffe1e1
    style Code fill:#e1e8ff
```

### Choose Your AI Provider

Consider who processes your code when selecting an AI provider:

- **Public providers** (ChatGPT and many others) may train on or share your data with third parties
- **Paid enterprise providers** typically offer stricter data usage policies
- **Existing cloud vendors** (AWS, Azure, GCP) may be preferable if you already trust them with your infrastructure
- **Self-hosted models** provide maximum control but require significant compute resources

### Rightsize Data Access

Agentic AI tools are essential for modern development — manual copy-paste workflows can't keep pace. The solution isn't to give the AI less access, but to give it *the right* access:

**Best practices:**
- Grant access to your project directory only (not your entire home directory)
- Never store secrets in version control (`.env`, API keys, credentials belong outside the repo)
- Organize directories to separate sensitive and non-sensitive data
- Don't allow AI access to sensitive data
  - It is simple and possible to secure data within a directory structure from AI, but I wouldn't advise it.
    - You will need to look up how your AI harness handles this, as the method of doing so isn't standardized yet.

### Use Sandbox Tooling

AI agents should ideally never run directly on your primary machine. Sandboxing provides:

- **Isolation** from your host filesystem, credentials, and network
- **Controlled access** to only the resources you explicitly allow
- **Containment** if the agent behaves unexpectedly

By far the most forward-thinking sandboxing tooling I have encountered for working with AI is currently Docker.

**Docker Sandboxes** ([docs](https://docs.docker.com/ai/sandboxes/)) provide the most convenient isolation:

- Spin up lightweight VMs with simple commands: `sbx run claude`
- Network controls to restrict outbound connectivity
- API key isolation — even a compromised agent can't access your real credentials
- Full filesystem separation from your host machine

For general Docker concepts, see the [Docker overview](https://docs.docker.com/get-started/docker-overview/).

Alternative sandboxing tools include:
- Docker Containers (instead of Docker Sandboxes)
- Jails and similar technologies
- Virtual Machines (VMware, Hyper-V, etc.)


### Advanced Configurations

Docker Sandboxes are still in active development, so not all provider and harness combinations are officially supported yet.
The following repositories provide working configurations for currently unsupported combinations:

- [**OpenCode + Ollama Cloud**](https://github.com/Warfront1/opencode-ollama-cloud-docker-sandbox) — Great inexpensive provider with the powerful open-source harness OpenCode
- [**Junie CLI**](https://github.com/Warfront1/junie-cli-docker-sandbox) — Command-line AI assistant by Jetbrains with support for generic OpenAI API style providers
- [**OpenCode Web + OpenRouter**](https://github.com/Warfront1/opencode-web-openrouter-docker-sandbox) — Web-based interface with multi-provider support (Uses Docker, not Docker Sandbox!)
- [**OpenCode + OpenRouter**](https://github.com/Warfront1/opencode-openrouter-docker-sandbox) — Access nearly any API model with OpenRouter as the Provider with the powerful open-source harness OpenCode

These repositories demonstrate different combinations of providers, harnesses, and sandbox configurations you can adapt for your specific needs.

---

## Code Review is Non-Negotiable

Sandboxing protects the *generation* process — it does not validate the *output*.

**Critical principle:** AI-generated code must be reviewed before it's executed in non-sandbox environments. The sandbox should contain no real credentials, so code can be safely tested within it. However, once code leaves the sandbox, unreviewed AI output becomes a security risk.

**Security boundaries:**
- **Sandbox isolation** → Protects your credentials and host system during code generation and testing
- **Code review** → Required before using/compiling/executing in any non-sandbox environment

Sandboxing enables *safe generation and testing* with AI agents. Human review ensures *safe usage* beyond the sandbox. Both are required.