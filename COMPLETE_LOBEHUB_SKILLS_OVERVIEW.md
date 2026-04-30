# Complete LobeHub Skills & Tools Overview

A comprehensive comparison of all skill and tool types in LobeHub.

---

## The Three Different Things Called "Skills"

LobeHub uses the word "skill" for three different things. This document clarifies them.

```
┌─────────────────────────────────────────────────────────────────┐
│                 What People Mean by "Skill"                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. Claude Agent Skill (Development Guidance)                   │
│     └─ .agents/skills/react/, .agents/skills/typescript/       │
│     └─ Instruction documents for Claude Code                   │
│     └─ "How to write React components in this repo"            │
│                                                                 │
│  2. Builtin Skill (System Capability - CLI/Platform)            │
│     └─ packages/builtin-skills/src/lobehub/                    │
│     └─ System prompt + resources that agents can access         │
│     └─ "LobeHub platform management via lh CLI"                │
│                                                                 │
│  3. Builtin Tool (Runtime Capability - Functional)              │
│     └─ packages/builtin-tool-*/src/                            │
│     └─ Executable functions agents can call                    │
│     └─ "Document editing" (PageAgent) or "Web browsing"        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Detailed Comparison Table

| Dimension                   | Claude Agent Skill                   | Builtin Skill                          | Builtin Tool                            |
| --------------------------- | ------------------------------------ | -------------------------------------- | --------------------------------------- |
| **Purpose**                 | Guide Claude Code development        | Provide CLI commands                   | Provide executable functions            |
| **Location**                | `.agents/skills/`                    | `packages/builtin-skills/src/`         | `packages/builtin-tool-*/src/`          |
| **Language**                | Markdown                             | TypeScript + Markdown                  | TypeScript only                         |
| **Format**                  | SKILL.md                             | index.ts + systemRole.ts + references/ | manifest.ts + systemRole.ts + executor/ |
| **Who Uses It?**            | Claude Code agent                    | Platform agents (via lh CLI)           | All agents during conversations         |
| **Triggering**              | Pattern matching on task description | Agent activation/command               | Automatic when relevant                 |
| **Example**                 | react/SKILL.md                       | packages/builtin-skills/src/lobehub/   | packages/builtin-tool-page-agent/       |
| **What It Gives**           | Best practices, patterns, guidelines | CLI reference + system instructions    | 5-20 functional APIs                    |
| **Complexity**              | Low (just markdown)                  | Medium (TypeScript)                    | High (full implementation)              |
| **Affects Agent Behavior?** | No (it's just info for Claude)       | Yes (via system prompt)                | Yes (callable functions)                |
| **User Sees It?**           | No (developer-only)                  | Partially (via lh CLI)                 | Maybe (some hidden)                     |
| **Registration**            | Automatic (in .agents/skills/)       | Manual (export from package)           | Manual (in builtin-tools registry)      |

---

## The Document Skill - Which Category?

The screenshot showed **"Documents"** skill with tools like:

- createDocument
- readDocument
- modifyNodes
- removeDocument

**This is a BUILTIN TOOL** (category #3), specifically the **PageAgent** tool:

```
Name in UI:          "Documents"
Identifier:          lobe-page-agent
Location:            packages/builtin-tool-page-agent/
Type:                Builtin Tool (not a skill)
What it does:        Provides 5 document editing APIs
Who can use it?:     All agents
Visibility:          Hidden (not shown in Skill Store)
                     But available to all agents automatically
```

---

## Real Examples from the Codebase

### Example 1: Claude Agent Skill

**Name:** React Component Guide\
**Location:** `.agents/skills/react/SKILL.md`\
**Purpose:** Tells Claude Code how to write React components in LobeHub

```markdown
---
name: react
description: React component development guide. Use when working with
  React components (.tsx files), creating UI...
---

# React Component Writing Guide

- Use antd-style for complex styles
- Prefer createStaticStyles with cssVar.\* (zero-runtime)
- Use Flexbox and Center from @lobehub/ui for layouts
- Component priority: src/components > @lobehub/ui/base-ui > @lobehub/ui
```

**Used by:** Claude Code only\
**Affects:** How Claude writes React code\
**User sees:** No (developer reference)

---

### Example 2: Builtin Skill

**Name:** LobeHub Platform Management\
**Location:** `packages/builtin-skills/src/lobehub/`\
**Purpose:** Provides agents with LobeHub CLI commands

```typescript
// In content.ts
export const systemPrompt = `
You are the LobeHub platform manager.
You can modify agent configuration, enable tools, manage skills.

Available commands:
- lh agent create
- lh skill install
- lh config set
...
`;

// In references/doc.ts
const content = `# lh doc - Document Management
- lh doc list
- lh doc create
- lh doc parse
...
`;
```

**Used by:** Agents when managing platform\
**Affects:** What platform operations agents can describe\
**User sees:** Via lh CLI commands

---

### Example 3: Builtin Tool

**Name:** Document Editor (PageAgent)\
**Location:** `packages/builtin-tool-page-agent/src/`\
**Purpose:** Provides agents with functional document editing APIs

```typescript
// In manifest.ts
export const PageAgentManifest: BuiltinToolManifest = {
  api: [
    { name: 'initPage', ... },        // Initialize document
    { name: 'getPageContent', ... },  // Read document
    { name: 'modifyNodes', ... },     // Edit nodes
    { name: 'editTitle', ... },       // Change title
    { name: 'replaceText', ... },     // Find & replace
  ],
  systemRole: systemPrompt,
  identifier: 'lobe-page-agent',
};

// In systemRole.ts
export const systemPrompt = `
You have access to a set of Page tools that allows you to
manipulate XML-structured pages...

<core_capabilities>
1. modifyNodes - Insert, modify, remove nodes
2. editTitle - Edit document title
3. initPage - Initialize from Markdown
...
</core_capabilities>
`;
```

**Used by:** All agents automatically\
**Affects:** Agents can now edit documents during conversations\
**User sees:** In UI as "Documents" tool

---

## How Agents Get These

### Claude Agent Skills

```
Where: .agents/skills/
How it reaches agents: Claude Code reads the directory
Who gets it: Claude Code (not regular agents)
Effect: Guides Claude's code generation
```

### Builtin Skills

```
Where: packages/builtin-skills/src/
How it reaches agents:
  1. Exported from builtin-skills package
  2. Compiled into application
  3. Provided to agents via system prompt
Who gets it: Agents that have the skill attached
Effect: Agents can use platform commands (lh cli)
```

### Builtin Tools

```
Where: packages/builtin-tool-*/src/
How it reaches agents:
  1. Exported from builtin-tool-* package
  2. Registered in packages/builtin-tools/src/index.ts
  3. Added to agent's tool list at runtime
  4. System prompt explains how to use it
Who gets it: All agents (some hidden, some visible)
Effect: Agents can call functional APIs during execution
```

---

## When to Create Each Type

```
Do you need to...?

├─ Guide Claude Code on development best practices?
│  └─→ CREATE: Claude Agent Skill
│     Location: .agents/skills/my-skill/SKILL.md
│     Format: Markdown with YAML frontmatter
│     Example: React patterns, TypeScript style guide
│
├─ Give agents knowledge about a system/platform?
│  └─→ CREATE: Builtin Skill
│     Location: packages/builtin-skills/src/my-skill/
│     Format: TypeScript + system prompt + references
│     Example: Anthropic API knowledge, LobeHub CLI reference
│
├─ Give agents functional capabilities they can call?
│  └─→ CREATE: Builtin Tool
│     Location: packages/builtin-tool-my-tool/src/
│     Format: Full TypeScript implementation
│     Example: Document editing, web browsing, calculator
│
└─ Share knowledge with the community?
   └─→ CREATE: Marketplace Skill
      Can be any of above + manifest.json
      Shared via GitHub or LobeHub Marketplace
```

---

## Visual Hierarchy

```
┌──────────────────────────────────────────────────────────┐
│                    LobeHub Platform                      │
└──────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ↓                   ↓                   ↓
   ┌─────────┐          ┌─────────┐       ┌──────────┐
   │  Agent  │          │  Agent  │       │  Claude  │
   │    A    │          │    B    │       │   Code   │
   └────┬────┘          └────┬────┘       └────┬─────┘
        │                    │                 │
        ↓                    ↓                 ↓
   ┌─────────────────────────────────────────────┐
   │         Available Resources                 │
   ├─────────────────────────────────────────────┤
   │ Builtin Tools (Functional APIs)             │  ← Document
   │ ├─ lobe-page-agent                          │    Tool here
   │ ├─ lobe-web-browsing                        │
   │ ├─ lobe-memory                              │
   │ ├─ lobe-knowledge-base                      │
   │ └─ ... (20+ other tools)                    │
   │                                             │
   │ Builtin Skills (System Knowledge)           │
   │ ├─ LobeHub platform (lh cli)                │
   │ ├─ Task management                          │
   │ └─ Other platform skills                    │
   │                                             │
   │ Custom Marketplace Skills (if installed)    │
   └─────────────────────────────────────────────┘
                            ↑
                            │
   (Claude Code)    (Agents A & B)
        │                    │
        ↓                    ↓
   ┌──────────────────────────────────┐
   │  Claude Agent Skills            │
   │  (.agents/skills/)              │
   │  ├─ react                       │  ← Claude Code reads these
   │  ├─ typescript                  │    to guide code generation
   │  ├─ database-migrations         │
   │  └─ ... (30+ guidance skills)   │
   └──────────────────────────────────┘
```

---

## The Complete Flow: From Creation to Use

### Scenario: Creating a New Markdown Editor Tool

**Step 1: Decide the Type**

```
"I want agents to create and edit markdown files"
→ This requires executable functions
→ CREATE: Builtin Tool (not a skill)
```

**Step 2: Create the Implementation**

```
mkdir packages/builtin-tool-markdown-editor/src
```

**Step 3: Define the Manifest**

```typescript
// packages/builtin-tool-markdown-editor/src/manifest.ts
export const MarkdownEditorManifest = {
  identifier: 'lobe-markdown-editor',
  api: [
    { name: 'createFile', ... },
    { name: 'readFile', ... },
    { name: 'editFile', ... },
    { name: 'deleteFile', ... },
  ],
  systemRole: systemPrompt,
};
```

**Step 4: Register in Builtin Tools**

```typescript
// packages/builtin-tools/src/index.ts
import { MarkdownEditorManifest } from '@lobechat/builtin-tool-markdown-editor';

export const builtinTools = [
  // ... existing tools
  {
    identifier: MarkdownEditorManifest.identifier,
    manifest: MarkdownEditorManifest,
    type: 'builtin',
  },
];
```

**Step 5: Build and Deploy**

```bash
npm run build
# Tool is now available to all agents
```

**Step 6: Agents Can Now Use It**

```
Agent: "Create a README.md file"
→ Agent receives MarkdownEditorManifest in context
→ Agent calls createFile({filename: 'README.md', content: '...'})
→ Tool executes and returns result
→ Agent continues conversation with result
```

---

## Key Files to Understand Each Type

### For Claude Agent Skills

- Explore: `.agents/skills/` directory
- Read: Any `SKILL.md` file
- Example: `.agents/skills/react/SKILL.md`

### For Builtin Skills

- Explore: `packages/builtin-skills/src/` directory
- Read: `packages/builtin-skills/src/lobehub/`
  - `content.ts` - System prompt
  - `references/*.ts` - Documentation
  - `index.ts` - Export
- Compare: vs other builtin packages

### For Builtin Tools

- Explore: `packages/builtin-tool-*/src/` directories
- Read: `packages/builtin-tool-page-agent/`
  - `manifest.ts` - API definitions
  - `systemRole.ts` - Agent instructions
  - `executor/` - Implementation
  - `client/` - UI
- Registry: `packages/builtin-tools/src/index.ts`

---

## The Document Skill in Context

```
What you saw:
  ┌──────────────────────┐
  │  Documents Skill     │
  │  (UI Screenshot)     │
  └──────────┬───────────┘
             │
             ↓ "This is actually..."
             │
  ┌──────────────────────┐
  │ PageAgent Tool       │
  │ (Builtin Tool #3)    │
  │                      │
  │ Type: Runtime API    │
  │ Code: packages/      │
  │       builtin-tool-  │
  │       page-agent/    │
  │                      │
  │ Available: All agents│
  │ Purpose: Edit docs   │
  └──────────────────────┘
```

---

## Quick Decision Guide

```
Does the thing you're creating...

Provide information to Claude Code
about how to write code?
└─→ Agent Skill

Provide CLI commands that agents
can reference?
└─→ Builtin Skill

Provide executable functions agents
can call during conversations?
└─→ Builtin Tool

Work with multiple languages/
distribution methods?
└─→ Marketplace Skill
```

---

## Summary

| Thing                          | Purpose              | Location                            | For                        |
| ------------------------------ | -------------------- | ----------------------------------- | -------------------------- |
| **Claude Agent Skill**         | Development guidance | `.agents/skills/`                   | Claude Code                |
| **Builtin Skill**              | Platform knowledge   | `packages/builtin-skills/`          | Agents (via system prompt) |
| **Builtin Tool**               | Runtime functions    | `packages/builtin-tool-*/`          | Agents (callable APIs)     |
| **Document Skill (PageAgent)** | Document editing     | `packages/builtin-tool-page-agent/` | All agents (hidden tool)   |

**Most Common Question:**
"Is this a 'skill'?"

**Answer:**

- If it's guidance for Claude Code → Yes, Claude Agent Skill
- If it's system knowledge for agents → Yes, Builtin Skill
- If it's executable functions → It's a Builtin Tool (sometimes called "tool" not "skill")
- If it's document editing → It's the PageAgent Builtin Tool

---

## Next Steps

1. **Read DOCUMENT_SKILL_EXPLAINED.md** for deep dive on PageAgent
2. **Explore packages/builtin-tool-page-agent/** to see implementation
3. **Check packages/builtin-tools/src/index.ts** to see how it's registered
4. **Look at system role** in `systemRole.ts` to see agent instructions
5. **Understand XML structure** for how documents work internally
