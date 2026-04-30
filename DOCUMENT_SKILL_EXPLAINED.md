# LobeHub Document Skill - Complete Explanation

The **Documents** skill you saw in the screenshot is a **builtin tool** called **Page Agent** that gives agents the ability to create, read, and modify structured documents.

---

## What You See vs What It Is

### What You See (UI)

```
Documents
Manage agent-scoped documents (list, create, read, edit, remove, rename)
and load rules

Tool List: 9 tools
- createDocument
- readDocument
- replaceDocumentContent
- modifyNodes
- removeDocument
```

### What It Really Is

- **Identifier**: `lobe-page-agent`
- **Type**: Builtin Tool (not a skill in the guidance sense)
- **Purpose**: Provides functional document editing capabilities to agents
- **Tools Exposed**: 5 main tools with multiple operations
- **Location in Repo**: `packages/builtin-tool-page-agent/`

---

## Where It's Defined in the Repo

### Main Package

```
packages/builtin-tool-page-agent/
├── src/
│   ├── manifest.ts          ← Tool definition (9 capabilities listed)
│   ├── systemRole.ts        ← Instructions for agents
│   ├── types.ts             ← Type definitions
│   ├── executor/            ← How it runs
│   └── client/              ← UI components for each operation
│       ├── Inspector/
│       │   ├── InitPage/
│       │   ├── ModifyNodes/
│       │   ├── ReplaceText/
│       │   ├── EditTitle/
│       │   └── GetPageContent/
│       └── index.ts
```

### Registration

```
packages/builtin-tools/src/index.ts
  ├── Line 18: Import PageAgentManifest
  └── Lines 170-173: Register in builtinTools array
      {
        discoverable: false,
        hidden: true,
        identifier: PageAgentManifest.identifier,
        manifest: PageAgentManifest,
        type: 'builtin',
      }
```

---

## The 5 Core Tools (APIs)

### 1. **initPage** - Initialize Document

Creates a new document from Markdown content, converting it to XML structure with unique node IDs.

```typescript
// Function signature
initPage(markdown: string): Promise<InitDocumentState>

// What it does:
// - Takes Markdown input
// - Converts to XML structure with unique IDs for each element
// - Returns root ID and total node count

// Example:
initPage({
  markdown: `# My Document

This is a paragraph.

- Item 1
- Item 2`
})
// Returns: { rootId: "root-123", nodeCount: 8 }
```

**Supported Markdown Elements:**

- Headings (h1-h6)
- Paragraphs
- Lists (ordered, unordered)
- Tables
- Code blocks
- Images and files
- Links
- Blockquotes
- Emphasis (bold, italic)

---

### 2. **getPageContent** - Read Document

Retrieves the current document content in XML, Markdown, or both formats.

```typescript
// Function signature
getPageContent(format?: 'xml' | 'markdown' | 'both'): Promise<GetPageContentState>

// Returns:
{
  documentId: "doc-123",
  xml: "<?xml>...",
  markdown: "# Content...",
  metadata: {
    title: "Document Title",
    totalCharCount: 1024,
    totalLineCount: 42,
    fileType: "markdown"
  }
}
```

**Format Options:**

- `xml` - Returns document structure with node IDs (best for editing)
- `markdown` - Returns plain markdown text (human-readable)
- `both` - Returns both formats

---

### 3. **modifyNodes** - CRUD Operations

The unified API for all node operations: insert, modify, and remove.

#### Insert Operation

```typescript
modifyNodes({
  operations: [
    {
      action: "insert",
      afterId: "node-4",              // Insert after this node
      litexml: "<p>New paragraph</p>"  // LiteXML content
    }
  ]
})

// Or insert before:
{
  action: "insert",
  beforeId: "node-4",
  litexml: "<h2>New Section</h2>"
}
```

#### Modify Operation

```typescript
modifyNodes({
  operations: [
    {
      action: "modify",
      litexml: '<p id="abc">Updated content</p>'  // Include node ID
    }
  ]
})

// Or modify multiple nodes:
{
  action: "modify",
  litexml: [
    '<p id="a">Updated text 1</p>',
    '<p id="b">Updated text 2</p>'
  ]
}
```

#### Remove Operation

```typescript
modifyNodes({
  operations: [
    {
      action: 'remove',
      id: 'node-abc', // ID of node to delete
    },
  ],
});
```

#### Batch Operations

```typescript
// Multiple operations in one call
modifyNodes({
  operations: [
    { action: 'insert', afterId: '4', litexml: '<h2>Section</h2>' },
    { action: 'insert', afterId: '4', litexml: '<p>Paragraph</p>' },
    { action: 'modify', litexml: '<p id="5">Updated</p>' },
    { action: 'remove', id: '10' },
  ],
});
```

---

### 4. **editTitle** - Change Document Title

Updates the document title shown in the header.

```typescript
editTitle(title: string): Promise<EditTitleState>

// Example:
editTitle("My Updated Title")

// Returns:
{
  previousTitle: "Old Title",
  newTitle: "My Updated Title"
}
```

---

### 5. **replaceText** - Find and Replace

Find and replace text patterns across the document or within specific nodes.

```typescript
replaceText({
  searchText: "old text",
  newText: "new text",
  replaceAll: true,                    // Replace all occurrences
  useRegex: false,                     // Plain text search
  nodeIds: ["node-1", "node-2"]       // Optional: limit to specific nodes
}): Promise<ReplaceTextState>

// Returns:
{
  replacementCount: 5,
  modifiedNodeIds: ["node-1", "node-3", "node-5"]
}
```

**Advanced Usage with Regex:**

```typescript
replaceText({
  searchText: '\\d{4}-\\d{2}-\\d{2}', // Regex pattern: YYYY-MM-DD
  newText: 'DATE',
  useRegex: true,
  replaceAll: true,
});
```

---

## How Agents Use It

### System Prompt Integration

When a document is active, agents receive:

```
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
1. **modifyNodes** - Insert, modify, remove nodes
2. **editTitle** - Update document title
3. **initPage** - Initialize from Markdown
4. **getPageContent** - Get current content
5. **replaceText** - Find and replace
</core_capabilities>
```

### Workflow Example

**User asks agent to:** "Create a project plan document with tasks"

**Agent's workflow:**

```
1. Call initPage() with Markdown:
   # Project Plan

   ## Q1 2025
   - Task 1
   - Task 2

   ## Q2 2025
   - Task 3

2. Receives: { rootId: "root-1", nodeCount: 12 }

3. User asks to: "Add a deadline to Task 1"

4. Agent calls getPageContent('xml')
   Gets current XML with node IDs

5. Finds node containing "Task 1"

6. Calls modifyNodes():
   {
     operations: [
       {
         action: "insert",
         afterId: "node-5",
         litexml: "<p>Deadline: March 31, 2025</p>"
       }
     ]
   }

7. User asks to: "Replace all Q1 with Quarter 1"

8. Agent calls replaceText():
   {
     searchText: "Q1",
     newText: "Quarter 1",
     replaceAll: true
   }
```

---

## How It Gets Added to Agents

### Registration Flow

```
1. Define Manifest
   └─ packages/builtin-tool-page-agent/src/manifest.ts
      Exports PageAgentManifest with:
      - identifier: 'lobe-page-agent'
      - api: [tool definitions]
      - systemRole: [agent instructions]

2. Import in Builtin Tools Registry
   └─ packages/builtin-tools/src/index.ts
      Line 18: import { PageAgentManifest } from '@lobechat/builtin-tool-page-agent'

3. Register in builtinTools Array
   └─ packages/builtin-tools/src/index.ts
      Lines 170-173: Add to builtinTools list

4. Mark as Hidden
   └─ discoverable: false
   └─ hidden: true
      (Not shown in Skill Store, automatically available)

5. Agent Receives Tool
   └─ When agent is created/loaded:
      └─ ContextEngineering resolves tools
      └─ PageAgentManifest added to agent's tool set
      └─ Agent can call these 5 functions during execution
```

### Visibility Configuration

```typescript
// From packages/builtin-tools/src/index.ts line 170-173
{
  discoverable: false,      // Not findable in Skill Store
  hidden: true,            // Not shown in UI
  identifier: PageAgentManifest.identifier,
  manifest: PageAgentManifest,
  type: 'builtin',
}
```

**This means:**

- All agents have access to Document tool automatically
- Users don't see it in the Skill Store (it's built-in)
- Always available when documents are being edited
- Agents know how to use it via system prompt

---

## Document Structure (XML)

### Simple Example

```xml
<root>
  <h1 id="h1-1">My Document</h1>
  <p id="p-2">This is the introduction paragraph.</p>
  <h2 id="h2-3">Section 1</h2>
  <p id="p-4">Content of section 1.</p>
  <ul id="ul-5">
    <li id="li-5a">Item 1</li>
    <li id="li-5b">Item 2</li>
  </ul>
  <p id="p-6">Final paragraph.</p>
</root>
```

### Complex Example with Table

```xml
<root>
  <h1 id="h1-1">Project Report</h1>
  <table id="t-2">
    <thead id="t-2h">
      <tr id="tr-1">
        <th id="th-1">Task</th>
        <th id="th-2">Status</th>
        <th id="th-3">Owner</th>
      </tr>
    </thead>
    <tbody id="t-2b">
      <tr id="tr-2">
        <td id="td-1">Build API</td>
        <td id="td-2">Done</td>
        <td id="td-3">Alice</td>
      </tr>
      <tr id="tr-3">
        <td id="td-4">Write Tests</td>
        <td id="td-5">In Progress</td>
        <td id="td-6">Bob</td>
      </tr>
    </tbody>
  </table>
</root>
```

**Key Points:**

- Every element has a unique `id` attribute
- IDs used to reference nodes for operations
- Structure preserved through modifications
- Agents can target specific nodes by ID

---

## LiteXML Format

LiteXML is a simplified XML format used when creating/modifying nodes:

```xml
<!-- Valid LiteXML -->
<p>Simple paragraph</p>
<h2>Heading with <b>bold</b> and <i>italic</i></h2>
<ul><li>Item 1</li><li>Item 2</li></ul>
<table>
  <tr><td>A1</td><td>B1</td></tr>
</table>

<!-- When modifying, include node ID -->
<p id="abc">Updated content</p>
<h2 id="xyz">Updated heading</h2>
```

**Important Rules:**

- Do NOT use `<span>` tags directly (auto-generated by system)
- Include `id` attribute when modifying existing nodes
- No `id` needed when inserting new nodes
- Support standard HTML elements (p, h1-h6, ul, ol, li, table, etc.)

---

## Real-World Use Cases

### 1. **Meeting Notes**

Agent creates structured notes, reorganizes sections, adds action items:

```
User: "Create a meeting note template with attendees, discussion, and action items"
→ Agent: initPage() with template
User: "Add attendee John and summarize the discussion"
→ Agent: modifyNodes() to insert new sections
User: "Change all 'TODO' to 'In Progress'"
→ Agent: replaceText() for batch update
```

### 2. **Project Planning**

Agent maintains project document with phases and tasks:

```
User: "Create a project plan for Q1"
→ Agent: initPage() with phases, tasks, timelines
User: "Move Phase 2 before Phase 1"
→ Agent: modifyNodes() to reorder
User: "Add deadline March 31 to all Q1 tasks"
→ Agent: modifyNodes() to insert dates
```

### 3. **Content Creation**

Agent helps draft and refine written content:

```
User: "Write a blog post about AI"
→ Agent: initPage() with outline and sections
User: "Expand the introduction section"
→ Agent: getPageContent() then modifyNodes() to enhance
User: "Fix all grammar issues"
→ Agent: Can identify and use replaceText() for patterns
```

### 4. **Documentation**

Agent generates and maintains API documentation:

```
User: "Generate API documentation from OpenAPI spec"
→ Agent: initPage() with endpoints, parameters, examples
User: "Add deprecation notice to v1 endpoints"
→ Agent: modifyNodes() to insert notices
User: "Update all example URLs to v2"
→ Agent: replaceText() for batch updates
```

---

## Key Differences from Text Editors

| Feature        | Document Tool                       | Regular Text Editor              |
| -------------- | ----------------------------------- | -------------------------------- |
| **Structure**  | XML with node IDs                   | Plain text                       |
| **Operations** | Node-based (insert, modify, remove) | Character-based (insert, delete) |
| **Access**     | Query by node ID                    | Line/character position          |
| **Precision**  | Edit specific paragraphs/tables     | Edit anywhere                    |
| **Metadata**   | Structured document metadata        | Optional                         |
| **Agents**     | Full programmatic access            | Manual editing only              |

---

## Agent Perspective

When an agent has the Document tool, it can:

✅ **Do:**

- Create structured documents from Markdown
- Modify specific document sections by node ID
- Batch insert/update/delete operations
- Search and replace with regex
- Query document structure and content
- Maintain document metadata (title, etc.)

❌ **Cannot Do:**

- Format styling (that's done by UI)
- Create multiple documents (this tool manages one active document)
- Collaborate/merge multiple versions
- Track change history (system does this)

---

## Summary

The **Documents** skill (PageAgent) is:

1. **A builtin tool** providing document editing functions
2. **Automatically available** to all agents
3. **Defined in** `packages/builtin-tool-page-agent/`
4. **Registered in** `packages/builtin-tools/src/index.ts`
5. **Providing 5 core APIs**: initPage, getPageContent, modifyNodes, editTitle, replaceText
6. **Using XML structure** with unique node IDs for precise editing
7. **Agent-controlled** via system prompt instructions

**Location Summary:**

```
What you saw      ← ui/screenshot of Documents skill
↓
PageAgentManifest ← packages/builtin-tool-page-agent/src/manifest.ts
↓
builtinTools[]    ← packages/builtin-tools/src/index.ts
↓
Agent toolset     ← Available when agent is initialized
↓
System prompt     ← Tells agent how to use these 5 functions
```

---

## For Implementation

If you need to **create a similar tool**, follow this pattern:

```
packages/builtin-tool-your-tool/
├── src/
│   ├── manifest.ts     (Define API/tools)
│   ├── systemRole.ts   (Agent instructions)
│   ├── types.ts        (Type definitions)
│   ├── executor/       (Implementation)
│   └── client/         (UI components)
├── package.json
└── tsconfig.json
```

Then register in `packages/builtin-tools/src/index.ts`:

```typescript
import { YourManifest } from '@lobechat/builtin-tool-your-tool';

// Add to builtinTools array
{
  identifier: YourManifest.identifier,
  manifest: YourManifest,
  type: 'builtin',
}
```

---

## Files to Read for Deep Dive

1. **Manifest** - What the tool can do
   - `packages/builtin-tool-page-agent/src/manifest.ts`

2. **System Prompt** - How agents use it
   - `packages/builtin-tool-page-agent/src/systemRole.ts`

3. **Types** - Data structures
   - `packages/builtin-tool-page-agent/src/types.ts`

4. **Registration** - How it gets added
   - `packages/builtin-tools/src/index.ts`

5. **Executor** - How it runs
   - `packages/builtin-tool-page-agent/src/executor/index.ts`

6. **UI Components** - User interface
   - `packages/builtin-tool-page-agent/src/client/Inspector/`
