# Document Skill (PageAgent) - Visual Map

A quick visual reference for understanding the Document skill flow.

---

## The 5 Tools at a Glance

```
┌─────────────────────────────────────────────────────────────────┐
│                    DOCUMENT SKILL (PageAgent)                   │
│                        lobe-page-agent                          │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│   initPage()     │  │ getPageContent() │  │  editTitle()     │
├──────────────────┤  ├──────────────────┤  ├──────────────────┤
│ Create document  │  │ Read document    │  │ Change title     │
│ from Markdown    │  │ Get XML or MD    │  │                  │
│                  │  │                  │  │                  │
│ Input:           │  │ Input:           │  │ Input:           │
│  • Markdown text │  │  • format        │  │  • newTitle      │
│                  │  │    (xml/md/both) │  │                  │
│ Output:          │  │                  │  │ Output:          │
│  • rootId        │  │ Output:          │  │  • newTitle      │
│  • nodeCount     │  │  • xml content   │  │  • previousTitle │
│                  │  │  • markdown text │  │                  │
│                  │  │  • metadata      │  │                  │
└──────────────────┘  └──────────────────┘  └──────────────────┘

┌──────────────────────────────────────────┐  ┌──────────────────┐
│       modifyNodes() - CRUD All            │  │ replaceText()    │
├──────────────────────────────────────────┤  ├──────────────────┤
│ Insert / Modify / Remove nodes           │  │ Find & replace   │
│                                          │  │ text patterns    │
│ Input:                                   │  │                  │
│  • operations: [                         │  │ Input:           │
│    { action: "insert", ... },            │  │  • searchText    │
│    { action: "modify", ... },            │  │  • newText       │
│    { action: "remove", ... }             │  │  • useRegex?     │
│  ]                                       │  │  • replaceAll?   │
│                                          │  │  • nodeIds?      │
│ Output:                                  │  │                  │
│  • successCount                          │  │ Output:          │
│  • results: [...]                        │  │  • replacementCount
│  • totalCount                            │  │  • modifiedNodeIds
└──────────────────────────────────────────┘  └──────────────────┘
```

---

## Document Structure

```
┌─────────────────────────────────────┐
│           Markdown Input            │
│  # Title                            │
│  Some text                          │
│  - List item 1                      │
│  - List item 2                      │
└─────────────────────────────────────┘
           ↓ initPage()
┌─────────────────────────────────────┐
│        XML Structure Output         │
│  <root>                             │
│    <h1 id="1">Title</h1>            │
│    <p id="2">Some text</p>          │
│    <ul id="3">                      │
│      <li id="4">List item 1</li>    │
│      <li id="5">List item 2</li>    │
│    </ul>                            │
│  </root>                            │
└─────────────────────────────────────┘
        ↓ Agents can now:

   modifyNodes()      getPageContent()    replaceText()
   (Edit nodes)       (Read content)      (Batch replace)
   (by ID)            (XML or MD)         (Regex support)
```

---

## Agent Workflow

```
┌──────────────────────────────────┐
│    User Request to Agent         │
│  "Create a project plan"         │
└──────────────┬───────────────────┘
               │
               ↓
┌──────────────────────────────────┐
│  Agent thinks: "Use initPage()"  │
│  Generates Markdown:             │
│  # Project Plan 2025             │
│  ## Q1                           │
│  - Task 1                        │
│  - Task 2                        │
└──────────────┬───────────────────┘
               │
               ↓
      ┌────────────────────┐
      │  initPage(markdown) │
      └────────┬───────────┘
               │
               ↓
    ┌──────────────────────┐
    │ XML Document Created │
    │ rootId: root-1       │
    │ nodeCount: 12        │
    └──────────┬───────────┘
               │
               ↓
    ┌──────────────────────┐
    │  User says:          │
    │  "Add deadline to    │
    │   Q1 tasks"          │
    └──────────┬───────────┘
               │
               ↓
    ┌──────────────────────────┐
    │  Agent:                  │
    │  1. getPageContent('xml')│  ← Get current state
    │  2. Find Q1 node (id:5)  │
    │  3. modifyNodes() →      │  ← Insert deadline
    │     insert after id:5    │
    │  "Deadline: Mar 31"      │
    └──────────────────────────┘
```

---

## File Locations

```
lobehub/
│
├── packages/builtin-tool-page-agent/      ← Main tool code
│   └── src/
│       ├── manifest.ts                    ← Tool definition
│       ├── systemRole.ts                  ← Agent instructions
│       ├── types.ts                       ← Type definitions
│       ├── executor/                      ← Execution logic
│       │   └── index.ts
│       └── client/                        ← UI components
│           ├── Inspector/
│           │   ├── InitPage/
│           │   ├── ModifyNodes/
│           │   ├── EditTitle/
│           │   ├── ReplaceText/
│           │   └── GetPageContent/
│           └── index.ts
│
├── packages/builtin-tools/                ← Tool registry
│   └── src/
│       ├── index.ts                       ← Register all tools
│       │   Line 18: import PageAgentManifest
│       │   Lines 170-173: Add to builtinTools
│       │
│       └── identifiers.ts
│
└── DOCUMENT_SKILL_EXPLAINED.md             ← This repo
    (Complete documentation)
```

---

## Registration Flow

```
┌─────────────────────────────────────────────────────────┐
│  Step 1: Define in Manifest                             │
│  packages/builtin-tool-page-agent/src/manifest.ts       │
│  → Export PageAgentManifest with 5 tools                │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────────────┐
│  Step 2: Import in Registry                             │
│  packages/builtin-tools/src/index.ts                    │
│  → import { PageAgentManifest } from ...                │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────────────┐
│  Step 3: Add to builtinTools Array                      │
│  packages/builtin-tools/src/index.ts (lines 170-173)    │
│  → {                                                     │
│    discoverable: false,                                 │
│    hidden: true,                                        │
│    identifier: PageAgentManifest.identifier,            │
│    manifest: PageAgentManifest,                         │
│    type: 'builtin'                                      │
│  }                                                       │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────────────┐
│  Step 4: Resolve at Runtime                             │
│  src/server/modules/Mecha/ContextEngineering/           │
│  → When agent initialized, tool manifest added to       │
│    agent's available tools                              │
└──────────────────┬──────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────────────┐
│  Step 5: Provide to Agent                               │
│  System Prompt Integration                              │
│  → Agent receives:                                      │
│    • Document structure description                     │
│    • 5 core capabilities                                │
│    • Usage guidelines and examples                      │
│    • Workflow recommendations                           │
└─────────────────────────────────────────────────────────┘
```

---

## Node Operations Visualization

### Insert Operation

```
Before:
<root>
  <p id="1">First</p>
  <p id="2">Second</p>    ← Insert after this
  <p id="3">Third</p>
</root>

Action:
modifyNodes({
  operations: [{
    action: "insert",
    afterId: "2",
    litexml: "<p>NEW</p>"
  }]
})

After:
<root>
  <p id="1">First</p>
  <p id="2">Second</p>
  <p id="new">NEW</p>      ← Inserted here
  <p id="3">Third</p>
</root>
```

### Modify Operation

```
Before:
<root>
  <p id="1">Old text</p>
</root>

Action:
modifyNodes({
  operations: [{
    action: "modify",
    litexml: '<p id="1">New text</p>'
  }]
})

After:
<root>
  <p id="1">New text</p>
</root>
```

### Remove Operation

```
Before:
<root>
  <p id="1">Keep</p>
  <p id="2">Delete</p>    ← Remove this
  <p id="3">Keep</p>
</root>

Action:
modifyNodes({
  operations: [{
    action: "remove",
    id: "2"
  }]
})

After:
<root>
  <p id="1">Keep</p>
  <p id="3">Keep</p>
</root>
```

---

## Tool Configuration in Code

```typescript
// packages/builtin-tools/src/index.ts

// Visibility flags
{
  discoverable: false,  ← Not in Skill Store
  hidden: true,        ← Not shown in UI
  ...
}

// What this means:
✓ Automatically available to all agents
✓ Not user-installable (always there)
✓ Not visible in Skill Management UI
✓ Part of default tool set

// Compare with other tools:
AgentDocumentsManifest.identifier    ← Discoverable (shown in store)
CloudSandboxManifest.identifier      ← Runtime-managed (auto-enabled)
WebBrowsingManifest.identifier       ← Runtime-managed (auto-enabled)
```

---

## Agent System Prompt Section

```xml
<document_structure>
Pages use XML-based structure where each element has a unique "id" attribute:
- Root element: <root>...</root>
- Paragraphs: <p id="...">text content</p>
- Headings: <h1 id="...">...</h1> through <h6 id="...">...</h6>
- Lists: <ul id="..."><li id="...">...</li></ul>
- Tables: <table id="..."><thead>...</thead><tbody>...</tbody></table>
...
</document_structure>

<core_capabilities>
1. **modifyNodes** - The unified API for all node CRUD operations
2. **editTitle** - Edit the title of the current document
3. **initPage** - Initialize page content from Markdown string
4. **getPageContent** - Get the latest page content in XML or markdown
5. **replaceText** - Find and replace text across the document
</core_capabilities>

<workflow>
Step 1: Plan the Approach
Step 2: Execute the Changes
Step 3: Iterate
</workflow>
```

---

## Quick Reference

| Function           | Purpose              | Use When               |
| ------------------ | -------------------- | ---------------------- |
| **initPage**       | Create from Markdown | Starting new document  |
| **getPageContent** | Read document        | Need current state     |
| **modifyNodes**    | Insert/update/delete | Precise node editing   |
| **editTitle**      | Change title         | Updating document name |
| **replaceText**    | Find & replace       | Batch text updates     |

| Format       | Best For        | Details              |
| ------------ | --------------- | -------------------- |
| **xml**      | Precise editing | Include node IDs     |
| **markdown** | Human reading   | Plain text format    |
| **both**     | Full context    | Both formats at once |

| Operation  | Syntax                       | Effect          |
| ---------- | ---------------------------- | --------------- |
| **Insert** | `beforeId` or `afterId`      | Add new node    |
| **Modify** | Include node `id` in litexml | Update content  |
| **Remove** | Just node `id`               | Delete node     |
| **Batch**  | Multiple operations array    | Atomic multi-op |

---

## Common Patterns

### Pattern 1: Create and Edit

```
1. initPage(markdown) → Get document with IDs
2. getPageContent('xml') → See current structure
3. modifyNodes([...]) → Make changes
4. Repeat steps 2-3 as needed
```

### Pattern 2: Batch Replace

```
1. getPageContent('markdown') → Get readable format
2. replaceText({searchText, newText, replaceAll: true})
3. Verify changes
```

### Pattern 3: Structured Building

```
1. initPage(markdown) → Start with outline
2. modifyNodes(insertions) → Add detailed sections
3. editTitle(newTitle) → Update metadata
4. Finalize and present
```

---

## Summary

**What?** Document editing tool for agents

**Where?** `packages/builtin-tool-page-agent/`

**How?** Via 5 core functions + XML structure

**Why?** Precise, programmatic document control

**Integration?** Registered in `packages/builtin-tools/`

**Access?** Automatic for all agents (hidden tool)

**Use?** Create, read, modify, search structured documents
