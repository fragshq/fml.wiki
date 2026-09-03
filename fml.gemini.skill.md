---
name: fml
description: >-
  Rules, syntax specifications, scope details, and examples for FML (Frags Markup Language).
  Activate when writing, parsing, analyzing, or debugging FML plans.
---

# FML (Frags Markup Language) Specification & Skill Reference

This document defines the formal grammar, validation rules, scope mechanics, and patterns for FML, optimized for the Gemini 3 Pro agent context.

<grammar_specification>

## 1. File-Level Constructs

Root elements must appear outside any `session` blocks.

```fml
# Global system prompt (max one; supports single-line quotes "..." or multi-line backticks `...`)
system(`You are a precise research assistant.
Use your tools to gather accurate findings.
`)

# Input parameter declaration
parameter("username", type="string", default="anon", enum=anon|user|admin)
# Type keywords: string, int, bool (can be unquoted keywords or quoted strings, e.g. type="string")
# Enum parameter option: Declared using 'enum=val1|val2|val3' syntax

# Global variable assignment
set variableName = value

# External tool dependencies (mcp, collection, apicp)
# Note: 'require' statements are strictly one-liners and do NOT support block bodies/allowlists.
require mcp tool_name
require collection db_name

# Data transformer for tool functions (jmesPath OR code, not both)
transformer("transformerName") {
    onFunctionOutput = "functionName"
    jmesPath         = "jmespath_query"
    # OR
    code((args.map(x => x.id)))
}

# Reusable schema component declarations
components {
    schema("ComponentName") {
        field_name: type_expr # Description
        opt_field?: type_expr
    }
}

# Pre-execution Tool or Code Call
call("functionName") -> [vars:]outputVar {
    argName = val
}
```

## 2. Session Constructs

Sessions represent independent LLM execution context blocks.

```fml
session("session_name", after="dependency_session", expect="expr_string", iterate="array_expr_string", target="output_key") {
    # Tool declarations (local scope)
    # Note: 'allowlist' is the ONLY parameter supported in the 'use' block configuration body.
    use mcp tool_name [ { allowlist = ["func1", "func2"] } ]
    use search # Special: search tool has no name parameter

    # Pre-Prompt: Injects context, permits tool calls
    + Pre-prompt instruction text
      Supports multi-line via indentation
      {{ .params.parameter_name }}

    # Prompt: Final instruction, NO tool calls allowed (max one)
    - Prompt instruction text
      Supports multi-line via indentation

    # Context injection (max one)
    context true # injects full context as JSON
    # OR
    context "Custom context: {{ .context.session_name | json }}"

    # Session-local variable
    set localName = value

    # Session-level PreCall
    call("functionName") -> [vars:]localOutput {
        argName = val
    }

    # Structured output schema (flat by default, inline comments act as LLM descriptions)
    schema {
        field: string # Description
        listField: int[]
        enumField: low|medium|high # Enum field description
        refField: $ComponentName
    }
    # OR array shorthand (mandatory if session has 'iterate')
    schema string[]
}
```

### 2.1 The Session Execution Lifecycle & Phased Execution

FML sessions enforce a strict, phased execution order to maximize efficiency, separate concerns, and reduce formatting errors.

```mermaid
graph TD
    A[Session Start] --> B[Pre-Execution: PreCalls]
    B --> C[Phase 1: Pre-Prompts + Tool Execution]
    C --> D[Phase 2: Final Prompt - Strictly Formatting]
    D --> E[Phase 3: Schema Conformance Validation]
    E --> F[Session Complete & context Published]
```

#### Phase 1: Pre-Execution (Deterministic PreCalls)
- All `call` blocks declared at the session level are executed **synchronously and sequentially**.
- Their outputs are stored in `vars` or written directly to `context` before any prompts or LLM interaction begins.

#### Phase 2: Context Enrichment & Tool Execution (Pre-Prompts `+`)
- Pre-prompts (`+`) instruct the LLM on **information gathering**.
- **Tool Access:** The LLM is permitted to dynamically call any tool declared with `use` (e.g., calling MCP functions or executing database searches).
- **Execution:** Multiple pre-prompts are allowed. Each pre-prompt runs in sequence, and all tool execution results are dynamically appended to the conversational history of that session.
- **Goal:** Accumulate all necessary domain data, API outputs, and external facts into the model's active context window.

#### Phase 3: Final Structuring & Output Generation (Prompt `-`)
- **Strict Rule:** Exactly one prompt (`-`) is allowed per session.
- **No Tool Calls:** The LLM is strictly **forbidden** from calling tools during this phase. The execution engine enforces this by disabling tool schemas.
- **Goal:** Take the accumulated context from the pre-prompts phase and map it directly into the requested JSON shape specified by the `schema`.

#### Phase 4: Schema Conformance Validation
- The resulting JSON is validated against the `schema` constraints.
- Once validated, the JSON object is published under `context.<session_name>` (or `context.<target>`) and becomes available to all downstream sessions.

***

### 2.2 Syntax Rules for Pre-prompts (`+`) vs. Prompts (`-`)

| Aspect | Pre-Prompt (`+`) | Prompt (`-`) |
|---|---|---|
| **Syntax Prefix** | `+` (e.g. `+ Search for...`) | `-` (e.g. `- Structure the results...`) |
| **Quantity** | Zero or more per session | **Exactly one** per session |
| **Tool Execution** | **Enabled** (Model can call `use` tools) | **Disabled** (Strictly tool-free formatting) |
| **Context Access** | Yes (Go templates `{{ .vars.x }}`) | Yes (Go templates `{{ .vars.x }}`) |
| **Primary Purpose** | Information retrieval & reasoning | Data mapping, formatting, and structuring |

</grammar_specification>

<scope_resolution>

## 3. Variables & Namespaces

Three globally isolated namespaces are available in expression scopes:

| Namespace | Source | Template Access | Expr Access |
|---|---|---|---|
| `params` | Declarations with `parameter(...)` | `{{ .params.x }}` | `params.x` |
| `vars` | `set` values, PreCall `-> vars:y` | `{{ .vars.y }}` | `vars.y` |
| `context` | Outputs of completed sessions | `{{ .context.z }}` | `context.z` |
| `it` | Current item in `iterate` loop | `{{ .it }}` | `it` |

*Note: If a session specifies `target="custom_key"`, its output is stored under `context.custom_key` instead of its session name.*

### 3.1 Variable Shadowing & Scoping Rules
- Local `set` statements and PreCall output routing (`-> var` or `-> vars:var`) inside a session create or modify variables scoped exclusively to that specific session context.
- Session-scoped variables **shadow** global variables of the same name rather than mutating them globally.

</scope_resolution>

<expression_systems>

## 4. Expression Syntax & Evaluation Rules

FML integrates two distinct external engines for expression evaluation: **Go `text/template`** (for string interpolation) and **Antonmedv `expr`** (for logic and type-preserving evaluations).

### 4.1 Go Templates (`{{ ... }}`) - String Interpolation Engine
- **Underlying Engine:** Standard Go `text/template` library.
- **Used in:** Pre-prompts (`+`), Prompts (`-`), quoted string call arguments, context definitions, parameter defaults, and variable values.
- **Syntax Characteristics:**
  - Double curly braces `{{ ... }}`.
  - Variable references **must** begin with a leading dot (`.`), e.g., `{{ .params.my_param }}`.
  - Standard Go template syntax applies (e.g., pipelines, dot-chaining for sub-properties).
  - **Custom Filter:** Supports the custom `| json` filter to serialize structured data (objects/arrays) into standard JSON strings (e.g. `{{ .context.gather_session | json }}`).
  - **Strict Rule:** The output of a Go template expression is **always a string**.

### 4.2 Wrapped & Session Expressions - Antonmedv `expr` Engine
- **Underlying Engine:** Golang Expr engine (`github.com/antonmedv/expr`).
- **Used in:**
  - **Wrapped Expr (`$( ... )`)** inside `call` arguments (evaluates to native Go types: preserves arrays, objects, ints, floats, bools). Do not wrap in quotes.
  - **Session Expr** inside `expect="..."` and `iterate="..."` attributes (evaluated as raw strings, no wrapping needed).
- **Syntax Characteristics:**
  - **No leading dot** for root-level variables, e.g., `$(vars.user_list)` or `expect="context.previous != nil"`.
  - Nested property access uses standard dot notation: `vars.user_list[0].id` or `context.gather.overview.sources`.
  - **Logical Operators:** `&&`, `||`, `!`.
  - **Comparison Operators:** `==`, `!=`, `<`, `>`, `<=`, `>=`, `in`, `matches`.
  - **Null checks:** Use either `nil` or `null` for null comparisons (e.g., `context.gather != nil`).
  - **Built-in Functions:** Supports standard Expr built-ins:
    - `len(array)`: returns array length (e.g., `len(context.gather.sources) > 0`).
    - Array filtering/mapping: `filter(array, #.property == value)` or `map(array, #.property)`.
  - **Strict Rule:** Preserves native typing (e.g., an array parameter remains a native array, not its string representation).

</expression_systems>

<precall_code_execution>

## 5. Call Instruction & Execution Rules

The `call` instruction is used to run deterministic tool integrations or JavaScript code blocks.

### 5.1 Call Execution Rules
1. **Execution Order:** When a session contains multiple `call` blocks, they execute **sequentially** in the exact order they are declared in the code.
2. **Error Handling:** Any failure (e.g. an uncaught error in JS code or a tool execution error) inside a `call` block **halts execution immediately**, causing the containing session and the entire plan to fail.
3. **Global Target Requirement:** Global file-level `call` statements MUST define an output target routing (`-> vars:name` or `-> name`). Omitting the target at the file level is a compiler error.
4. **Session-Level Target Omission:** Session-level `call` blocks do not require a target. If the routing target is completely omitted, the call's output is automatically injected into the current session's active context, making it directly visible to the LLM without requiring explicit templated variable references.

### 5.2 Scripted PreCalls (`code`)
PreCalls can run arbitrary Javascript using two supported formats: **Completion-Value Notation** (for simple expressions) or an **Immediately Invoked Function Expression (IIFE)** (for complex multi-statement scripts).

#### Format A: Completion-Value Notation (Simple/Expression-only)
- Wrap the entire code block or the final statement in outer parentheses `( ... )`.
- Do **not** use `return` statements at the top level of the `code(...)` block.
- Multi-line statements must end with a semicolon, and the last expression evaluated serves as the block's completion value.
- Inputs to the call are available via `args.<argName>`.
- Programmatic synchronous tool calls are made using `runFunction("functionName", { args })`.

```fml
call("processData") -> vars:processed {
    items = $(context.gather.items)
    code(
        (
            const list = args.items || [];
            const updated = list.map(item => {
                const res = runFunction("verify", { id: item.id });
                return { ...item, status: res.status };
            });
            updated; # Completion value
        )
    )
}
```

#### Format B: Immediately Invoked Function Expression (IIFE) (Complex Scripts)
- Wrap the entire script block in an outer IIFE structure: `( (() => { ... })() )`.
- Within the function body, you can write standard JavaScript using standard `return` statements, multiple execution branches (if/else), variable assignments, loops, and block scopes.
- Essential for script execution that requires early return logic or multi-step algorithms.

```fml
call("query_and_create_contacts") -> vars:sync_results {
    emails = $(context.calendar_details.external_emails)
    code(
        (
            (() => {
                if (!args.emails || args.emails.length === 0) {
                    return { missing: [], created: [] };
                }
                
                const foundContacts = runFunction("search_contacts", { list: args.emails });
                const missingEmails = args.emails.filter(e => !foundContacts.includes(e));
                
                const created = missingEmails.map(email => {
                    const res = runFunction("create_contact", { Email: email });
                    return { email, id: res.id };
                });
                
                return { missing: missingEmails, created };
            })()
        )
    )
}
```

### 5.3 Target Namespace Routing (`-> ns:var_name`)
PreCall outputs can be explicitly routed to specific namespaces using a colon (`:`) separator.

- **Variables namespace routing:** `-> vars:name` stores the output in `vars:name`.
- **Implicit routing:** Omitting the namespace prefix (e.g. `-> name`) defaults to the variables namespace, behaving identically to `-> vars:name`.
- **Context namespace routing:** `-> context:key` writes the output directly into the `context` namespace.
- **Omitted Target Routing (Session-level only):** Omitting the entire routing arrow and target (e.g., just `call("name") { ... }` inside a `session`) makes the output of that call directly and automatically visible to the LLM within the current session's active context, bypassing the need for explicit `{{ .vars.name }}` references in the prompts.
- **Strict Syntax Constraint:** Always use a colon (`:`) to separate the namespace prefix from the variable name (e.g. `-> vars:my_var`, `-> context:my_key`). Do NOT use a dot (`.`).

</precall_code_execution>

<validation_rules>

## 6. Compiler & Validation Constraints

1. **Search Tool:** Never write `require mcp search` or `require search`. Use only `use search` inside sessions.
2. **Session Dependencies:** Any session referencing `context.other_session` in `expect`, `iterate`, or templates MUST have `after="other_session"`.
3. **Iterate Sessions & Sequential Appending:** If a session uses `iterate`, its schema must be defined as an array (e.g. `schema type[]` or `schema { ... }[]`). The outputs generated for each individual item are sequentially appended to the final session output array in the exact order of the input array elements.
4. **Prompt Limits:** Exactly one prompt (`-`) per session. All tool calling instructions must reside in pre-prompts (`+`).
5. **Schema Nesting:** Avoid nesting properties inside a redundant top-level object named after the session. Group properties flatly at the schema root.
6. **Transformer Limits:** A transformer can define `jmesPath` or `code`, never both.
7. **Skipped Sessions Cascade:** If a session's `expect` evaluates to `false`, it is completely omitted from the final output. Any downstream sessions depending on it via `after` are automatically skipped.
8. **Schema Union/Enum Syntax:** Field type definitions support string union/enum patterns using vertical bars `|` (e.g. `status: success|failure|pending # Description` or `tags: ai|web|erp[]`).
9. **Global Call Routing:** All global `call` blocks must specify a target (e.g., `call("func") -> vars:outVar`). Session-level calls do not require one.
10. **Context Block Scope & Antipattern:** The session `context` block (e.g. `context "..."`) is evaluated during session initialization/loading. It should only refer to outputs of *completed upstream sessions* (from the `context` namespace, e.g. `{{ .context.completed_session }}`). Referencing local variables populated by PreCalls in the current session (e.g. `{{ .vars.local_call_output }}`) inside a `context` statement is an antipattern and may fail because those variables are not yet populated when the context is initialized. Instead, reference local variables directly inside the pre-prompt (`+`) or prompt (`-`) templates, or omit target routing to let the runtime inject the output automatically.
11. **Context Routing Restriction:** During plan creation via an assistant, routing tool calls directly to the context namespace (`-> context:var`) should not be used as it is too specific. Use variable namespace routing (`-> vars:var` or implicit `-> var`) or omit the target routing instead.

</validation_rules>

<architectural_patterns>

## 7. Architectural Design Patterns & Target Routing

Use these design patterns to structure plans efficiently, manage LLM token usage, and enforce deterministic logic.

### Pattern 1: Data Piping between Tools (Variable Routing)
- **Use Case:** When one tool needs an output of another tool (e.g. user ID to fetch user records).
- **Strategy:** Route the first call's output to a variable using `-> vars:name` or the implicit `-> name`. Pass the resulting variable into the second call using `$(vars.name)`.
- **FML Implementation:**
  ```fml
  # Retrieve user profiles based on a query
  call("search_users") -> vars:user_list {
      query = "{{ .params.username }}"
  }

  # Insert the retrieved profiles list directly into the database
  call("db_bulk_insert") {
      table   = "user_records"
      records = $(vars.user_list)
  }
  ```

### Pattern 2: Context Management & Token Optimization
- **Use Case:** Avoid bloating the LLM prompt context with massive raw payloads (e.g., full databases or Slack transcripts).
- **Strategy:** Route the raw API call to a temporary variable `-> vars:raw_response`. Execute a second `call` with a `code` block to extract and summarize only the relevant elements, routing the sanitized list to `vars:critical_events` for prompt injection.
- **FML Implementation:**
  ```fml
  call("fetch_audit_logs") -> vars:raw_logs {
      limit = 500
  }

  # Clean the logs inside Javascript, extracting only errors and timestamps
  call("clean_logs") -> vars:critical_events {
      logs = $(vars.raw_logs)
      code(
          (
              args.logs
                  .filter(log => log.level === "ERROR" || log.level === "FATAL")
                  .map(log => ({ time: log.timestamp, msg: log.message }))
          )
      )
  }

  session("analyze_errors") {
      # The LLM only receives the cleaned critical_events array, not 500 full logs
      context "Errors: {{ .vars.critical_events | json }}"
      - Analyze the error patterns and suggest mitigation steps.
      schema string[]
  }
  ```

### Pattern 3: Deterministic Bypassing of the LLM (`-> context:key`)
- **Use Case:** Writing database results or tool responses straight to the output document without LLM reasoning or formatting interference.
- **Strategy:** Use `-> context:target_key` within a PreCall block inside the session. The session will write the raw call output directly into the plan's context under that key, preventing the LLM from rewriting or hallucinating values.
- **FML Implementation:**
  ```fml
  session("get_cached_analytics", target="analytics") {
      use collection database

      # Reads directly from DB and writes straight to the analytics session context
      call("read_analytics_cache") -> context:analytics {
          cache_id = "{{ .params.cache_id }}"
      }

      # Minimal prompting needed since the call populated context:analytics
      - Review the analytics cache and verify that the format is valid.
      schema {
          status: string
          data: {
              metric_name: string
              value: float
          }[]
      }
  }
  ```

### Pattern 4: Chain-of-Thought Reasoning without Tools
- **Use Case:** When performing complex logical tasks, auditing facts, or cross-referencing values already stored in the context, but formatting constraints (JSON mode) restrict the model from drafting step-by-step notes.
- **Strategy:** Invoke a pre-prompt (`+`) to instruct the model to do the complex evaluation and write down detailed text notes/reasoning first. Use the final prompt (`-`) strictly to extract those reasoning findings into the structured schema.
- **FML Implementation:**
  ```fml
  session("analyze_security_log", target="audit_report") {
      context "Raw Logs: {{ .context.fetch_logs | json }}"

      # Step 1: LLM outputs free-text reasoning, draft notes, or steps
      + Read through the gathered logs in the context.
        Identify any security events or anomalies.
        Write down your step-by-step audit notes, identifying the root cause
        and the security risk level of each anomaly.

      # Step 2: LLM cleanly maps its notes and findings directly into the schema
      - Map your audit findings and the step-by-step notes into the schema format.
      schema {
          root_cause: string # Summary of what caused the breach
          findings: {
              anomaly: string
              severity: low|medium|high
          }[]
      }
  }
  ```

</architectural_patterns>

<examples>

## 8. Reference Implementations

### Example A: Data Search, Iterate & Synthesis
```fml
system("You are an automated research analyst.")

parameter("search_term", type=string)
parameter("limit", type=int, default=3)

require mcp web_scraper

components {
    schema("PageMeta") {
        url: string
        title: string
    }
}

session("gather_links", target="links") {
    use search
    + Search the web for: {{ .params.search_term }}
    - Extract the top {{ .params.limit }} URLs found.
    schema $PageMeta[]
}

session("scrape_pages", target="scrapes", after="gather_links", iterate=context.links) {
    use mcp web_scraper
    + Call scrape_page for the URL: {{ .it.url }}
    - Summarize the main findings from the page content.
    schema {
        url: string
        summary: string # Core findings
    }
}

session("synthesize", after="scrape_pages") {
    context "Scrapes: {{ .context.scrapes | json }}"
    - Compile the summaries into a final research brief.
    schema {
        brief: string # Consolidated report
    }
}
```

### Example B: Call Output Routing & Internal Database
```fml
require mcp github
require collection internal_db

parameter("org", type=string)

call("list_org_repos") -> vars:raw_repos {
    org = "{{ .params.org }}"
}

call("internal_db_insert") {
    table = "repositories"
    records = $(vars.raw_repos)
}

session("query_db", target="selected") {
    use collection internal_db
    + Query the database table 'repositories' to find active projects.
    - Organize the matching repositories.
    schema {
        name: string
        stars: int
    }[]
}
```

</examples>
