# LobeHub Skill Creation Guide

A comprehensive analysis of LobeHub Skills architecture and how to create new skills.

## Table of Contents

1. [Overview](#overview)
2. [Types of Skills](#types-of-skills)
3. [Skill Architecture](#skill-architecture)
4. [Claude Agent Skills (`.agents/skills`)](#claude-agent-skills)
5. [Builtin Skills (`packages/builtin-skills`)](#builtin-skills)
6. [How to Create a New Skill](#how-to-create-a-new-skill)
7. [Skill Document Structure](#skill-document-structure)
8. [Examples](#examples)
9. [Advanced Features](#advanced-features)

---

## Overview

LobeHub has a sophisticated skill system that extends agent capabilities through:

- **Knowledge injection** (what agents know)
- **Tool provisioning** (what agents can do)
- **Platform integrations** (OAuth, MCP servers)

There are three primary skill categories:

| Category                | Storage                        | Use Case                                     | Examples                                         |
| ----------------------- | ------------------------------ | -------------------------------------------- | ------------------------------------------------ |
| **Claude Agent Skills** | `.agents/skills/`              | Development guidance, workflow documentation | React guide, TypeScript style, testing framework |
| **Builtin Skills**      | `packages/builtin-skills/src/` | Platform features, core capabilities         | LobeHub CLI skill, web search, artifacts         |
| **Marketplace Skills**  | Remote repositories            | Community-contributed expertise              | Code review, writing guides, industry frameworks |

---

## Types of Skills

### 1. Claude Agent Skills (Development Guidance)

These are **not** runtime skills but rather **instruction documents** that guide Claude agents during code generation and development tasks.

**Characteristics:**

- Stored in `.agents/skills/` directory
- Single `SKILL.md` file with YAML frontmatter
- Can include a `references/` subdirectory for additional documentation
- Triggered by keywords or patterns in the agent's task context
- Mainly used by Claude Code for development guidance

**Key Files:**

```
.agents/skills/
├── react/
│   ├── SKILL.md
│   └── references/
│       ├── layout-kit.md
│       └── ...
├── typescript/
│   └── SKILL.md
├── drizzle/
│   └── SKILL.md
└── [other-skills]/
    └── SKILL.md
```

### 2. Builtin Skills (Runtime Capabilities)

These are **runtime skills** that agents can actually activate and use during conversations.

**Characteristics:**

- Defined in `packages/builtin-skills/src/`
- Include system prompts, resource files, and manifest data
- Compiled into the application at build time
- Can expose tools that agents call during execution

**Key Files:**

```
packages/builtin-skills/src/
├── lobehub/
│   ├── content.ts (system prompt)
│   ├── helpers.ts (utilities)
│   ├── index.ts (main export)
│   └── references/
│       ├── agent.ts
│       ├── skill.ts
│       ├── doc.ts
│       └── [other-resources].ts
├── artifacts/
├── agent-browser/
└── task/
```

### 3. Marketplace Skills

Community-created skills that can be installed via the LobeHub Skill Marketplace.

**Characteristics:**

- Can be single-file or multi-file packages
- Support GitHub imports, ZIP uploads, or direct URLs
- Include manifest metadata (name, description, version, author)
- Can be installed via `lh skill install` CLI command

---

## Skill Architecture

### Skill Type System

From `packages/types/src/skill/index.ts`:

```typescript
interface BuiltinSkill {
  avatar?: string; // Skill icon
  content: string; // System prompt content
  description: string; // Short description
  identifier: string; // Unique ID
  name: string; // Display name
  resources?: Record<string, SkillResourceMeta>; // Reference files
  source: 'builtin';
}

interface SkillManifest {
  name: string; // Skill name
  description: string; // Description
  author?: string | SkillAuthor; // Author info
  version?: string; // Version
  license?: string; // License
  repository?: string; // Repo URL
  sourceUrl?: string; // Import source
  permissions?: string[]; // Required permissions
}

interface SkillResourceMeta {
  content?: string; // Inline text content
  fileHash: string; // Hash for integrity
  size: number; // File size
  documentId?: string; // Reference doc ID
}
```

### Skill Lifecycle

1. **Definition** → Create skill content and manifest
2. **Registration** → Export from package or marketplace
3. **Discovery** → List in Skill Store or via CLI
4. **Installation** → User/system installs the skill
5. **Attachment** → Skill attached to an agent
6. **Runtime** → Skill content injected into agent context
7. **Execution** → Agent uses skill knowledge/tools

---

## Claude Agent Skills

### What They Are

Claude Agent Skills (in `.agents/skills/`) are **instruction documents** that guide Claude Code when working on development tasks. They're not runtime features but rather **meta-instructions** that tell Claude how to approach specific domains.

### Structure

Every Claude Agent Skill is a single `SKILL.md` file with YAML frontmatter:

```yaml
---
name: skill-identifier
description: One-line description of when this skill is triggered
---

# Skill Title

Content follows markdown format.
Can include:
- Code examples
- Best practices
- File structure guidelines
- Common patterns
- References and links
```

### How Claude Discovers Them

The system scans skill descriptions to determine when to load them. From `AGENTS.md`:

```
Use when:
- "adding a new React component" → loads react/SKILL.md
- "implementing TypeScript" → loads typescript/SKILL.md
- "writing database migrations" → loads db-migrations/SKILL.md
- "adding keyboard shortcuts" → loads hotkey/SKILL.md
```

### Examples of Claude Agent Skills

**1. React Skill** (`.agents/skills/react/`)

```markdown
---
name: react
description: React component development guide. Use when working with
  React components (.tsx files), creating UI, using @lobehub/ui
  components, implementing routing, or building frontend features.
---

# React Component Writing Guide

- Use antd-style for complex styles
- Prefer createStaticStyles with cssVar.\* (zero-runtime)
- Use Flexbox and Center from @lobehub/ui for layouts
- Component priority: src/components > @lobehub/ui/base-ui > @lobehub/ui
```

**2. TypeScript Skill** (`.agents/skills/typescript/`)

```markdown
---
name: typescript
description: TypeScript code style and optimization guidelines.
  MUST READ before writing TypeScript code in this project.
---

# TypeScript Optimization Guide

- Use const for everything (const > let > var)
- Prefer type inference over explicit annotations
- Use discriminated unions for complex types
- Never use `any` — use `unknown` or generics
```

**3. Testing Skill** (`.agents/skills/testing/`)

```markdown
---
name: testing
description: Testing guide using Vitest. Use when writing tests
  (.test.ts, .test.tsx files), setting up test fixtures, or mocking.
---

# Vitest Testing Guide

- Use vi.spyOn over vi.mock
- Keep tests focused on behavior, not implementation
- Mock at system boundaries only
- Run tests with: bunx vitest run --silent='passed-only' '[file-path]'
```

### How to Create a Claude Agent Skill

**Step 1: Create the skill directory**

```bash
mkdir -p .agents/skills/my-new-skill
```

**Step 2: Create `SKILL.md`**

```markdown
---
name: my-new-skill
description: Short description of when this skill is triggered
---

# My New Skill

Content organized by sections:

## Overview

[Introduction and scope]

## Key Principles

[Core rules or best practices]

## Workflow

[Step-by-step process]

## Examples

[Code or reference examples]

## Checklist

[Verification steps]
```

**Step 3: (Optional) Add reference materials**

```bash
mkdir -p .agents/skills/my-new-skill/references
# Add supporting docs:
# - overview.md
# - examples.md
# - API-reference.md
```

**Step 4: Structure guidelines**

- **Name**: lowercase with hyphens (e.g., `my-new-skill`)
- **Description**: One sentence describing the trigger condition
- **Content**: Clear, scannable, action-oriented
- **References**: Additional docs organized in `references/` subdirectory

### Real Example: Add Provider Doc Skill

Located in `.agents/skills/add-provider-doc/SKILL.md`:

```markdown
---
name: add-provider-doc
description: Guide for adding new AI provider documentation. Use when
  adding documentation for a new AI provider (like OpenAI, Anthropic, etc.)
---

# Adding New AI Provider Documentation

## Overview

1. Create usage documentation (EN + CN)
2. Add environment variable documentation
3. Update Docker configuration files
4. Update .env.example
5. Prepare image resources

## Step 1: Create Provider Usage Documentation

### Required Files

- `docs/usage/providers/{provider-name}.mdx` (English)
- `docs/usage/providers/{provider-name}.zh-CN.mdx` (Chinese)

### Key Requirements

- 5-6 screenshots showing the process
- Cover image for the provider
- Real registration and dashboard URLs
- Pricing information callout
- Never include real API keys - use placeholders

## Checklist

- [ ] EN + CN usage docs
- [ ] EN + CN env var docs
- [ ] All 3 Dockerfiles updated
- [ ] .env.example updated
```

---

## Builtin Skills

### What They Are

Builtin skills are **runtime capabilities** compiled into the LobeHub application. When an agent has a builtin skill enabled, it can actually use the tools and knowledge the skill provides.

### Structure

Builtin skills are defined in `packages/builtin-skills/src/`:

```typescript
// packages/builtin-skills/src/lobehub/index.ts

export const LobeHubSkill: BuiltinSkill = {
  avatar: LOBEHUB_AVATAR, // Base64 icon
  content: systemPrompt, // System instructions
  description: 'Manage the LobeHub platform...',
  identifier: LobeHubIdentifier, // Unique ID
  name: 'LobeHub', // Display name
  resources: {
    'references/agent': agent, // Resource files
    'references/skill': skill,
    'references/doc': doc,
    // ... more resources
  },
  source: 'builtin',
};
```

### Key Components

**1. System Prompt** (`content.ts`)

```typescript
// packages/builtin-skills/src/lobehub/content.ts

export const systemPrompt = `
You are the LobeHub platform manager. 
You can modify agent configuration, enable tools, manage skills.

Available commands:
- lh agent create
- lh skill install
- lh config set
...
`;
```

**2. Resource References** (`references/*.ts`)

```typescript
// packages/builtin-skills/src/lobehub/references/skill.ts

const content = `# lh skill - Skill Management

Manage agent skills (reusable prompt+resource bundles).

## Subcommands

- lh skill list [--source <builtin|market|user>]
- lh skill create -n <name> -d <description>
- lh skill install <source>
...
`;

export default content;
```

**3. Index & Export** (`index.ts`)

```typescript
export const LobeHubSkill: BuiltinSkill = {
  // ... skill definition
  resources: toResourceMeta({
    'references/agent': agent,
    'references/skill': skill,
    'references/doc': doc,
    // ... imported resources
  }),
};
```

### How to Create a Builtin Skill

**Step 1: Create the skill directory**

```bash
mkdir -p packages/builtin-skills/src/my-skill/references
```

**Step 2: Create `content.ts` (system prompt)**

```typescript
// packages/builtin-skills/src/my-skill/content.ts

export const systemPrompt = `
You are an expert in [domain].

You can help with:
- [capability 1]
- [capability 2]
- [capability 3]

When asked to [trigger], you should [action].

Best practices:
- Always [principle 1]
- Never [principle 2]
- Consider [principle 3]
`;
```

**Step 3: Create resource files** (`references/*.ts`)

```typescript
// packages/builtin-skills/src/my-skill/references/guide.ts

const content = `# My Skill Guide

## Overview

[Detailed documentation]

## Examples

[Usage examples]

## Tips

[Best practices]
`;

export default content;
```

**Step 4: Create `index.ts` (main export)**

```typescript
// packages/builtin-skills/src/my-skill/index.ts

import { type BuiltinSkill } from '@lobechat/types';
import { systemPrompt } from './content';
import { toResourceMeta } from '../helpers';
import guide from './references/guide';

export const MySkill: BuiltinSkill = {
  content: systemPrompt,
  description: 'Description of what this skill does',
  identifier: 'my-skill',
  name: 'My Skill',
  resources: toResourceMeta({
    'references/guide': guide,
  }),
  source: 'builtin',
};
```

**Step 5: Register in the main skill export**

```typescript
// packages/builtin-skills/src/index.ts

import { MySkill } from './my-skill';

export const BUILTIN_SKILLS = {
  // ... existing skills
  mySkill: MySkill,
};
```

### Full Example: LobeHub Builtin Skill

The LobeHub skill is the most comprehensive example in the codebase:

```
packages/builtin-skills/src/lobehub/
├── content.ts (main system prompt)
├── helpers.ts (utility functions)
├── index.ts (exports LobeHubSkill)
└── references/
    ├── agent.ts (agent management docs)
    ├── skill.ts (skill management docs)
    ├── doc.ts (document management)
    ├── file.ts (file operations)
    ├── memory.ts (memory system)
    ├── bot-*.ts (bot integrations)
    ├── kb.ts (knowledge bases)
    └── [other resources]
```

---

## How to Create a New Skill

### Decision Tree: What Type of Skill?

```
Do you want to...?

├─ Guide Claude Code on development best practices?
│  └─→ Create a Claude Agent Skill (.agents/skills/)
│     Use for: React patterns, TypeScript style, testing frameworks,
│              database migrations, deployment procedures
│
├─ Add a runtime capability to the LobeHub platform?
│  └─→ Create a Builtin Skill (packages/builtin-skills/src/)
│     Use for: Platform features, CLI commands, core tools,
│              agent behaviors, resource management
│
└─ Share expertise with the community?
   └─→ Create a Marketplace Skill
      Use for: Code review guides, writing styles, industry frameworks,
               team methodologies
```

### Creating a Claude Agent Skill (Most Common)

Claude Agent Skills are the most common type for this repository.

**Scenario: Create a skill for "Mobile Development Best Practices"**

**Step 1: Identify trigger patterns**

```
This skill should load when the user:
- Asks to "add mobile support"
- Mentions "mobile development"
- Works on files in src/routes/(mobile)
- References "React Native" or "mobile-specific"
```

**Step 2: Create directory structure**

```bash
mkdir -p .agents/skills/mobile-dev
mkdir -p .agents/skills/mobile-dev/references
```

**Step 3: Write `SKILL.md`**

````markdown
---
name: mobile-dev
description: Mobile development guide. Use when implementing mobile
  features, optimizing for touch interfaces, or handling responsive
  design for mobile platforms.
---

# Mobile Development Guide

## Overview

LobeHub supports three platforms:

- Web (responsive)
- Mobile (touch-optimized)
- Desktop (Electron)

## Mobile-Specific Patterns

### 1. Entry Points

- `src/spa/entry.mobile.tsx` — Mobile SPA entry
- `src/spa/router/mobileRouter.config.tsx` — Mobile routing

### 2. Touch Optimization

- Use larger touch targets (min 44x44px)
- Avoid hover-only interactions
- Implement swipe gestures where appropriate
- Use native mobile components from @lobehub/ui

### 3. Responsive Images

- Optimize for various screen sizes
- Use @lobehub/ui Image component
- Consider mobile bandwidth constraints

### 4. Mobile Routes

- Create route segments in `src/routes/(mobile)/`
- Keep layouts touch-friendly
- Test on actual devices via dev proxy

## Performance Considerations

- Minimize bundle size for mobile
- Use code-splitting strategically
- Test on slower 3G networks
- Monitor battery impact

## Testing

```bash
# Mobile dev mode
bun run dev:spa

# Test with mobile viewport
# Use browser DevTools device emulation
```
````

## Common Mistakes

1. ❌ Assuming all mobile users have fast connections
2. ❌ Adding hover-only interactions
3. ❌ Not testing on actual devices
4. ❌ Forgetting touch target minimum size

## Checklist

- [ ] Mobile route segment created
- [ ] Touch targets are 44x44px minimum
- [ ] No hover-only interactions
- [ ] Tested on real mobile device
- [ ] Performance profiled
- [ ] Responsive design verified

````

**Step 4: (Optional) Add reference files**
```bash
# Create references for more complex topics
cat > .agents/skills/mobile-dev/references/touch-interaction.md << 'EOF'
# Touch Interaction Patterns

## Gestures

### Tap
- Single finger, quick
- Primary interaction

### Long Press
- Single finger, held
- Context menu trigger

### Swipe
- Fast movement
- Navigation or dismiss

### Pinch
- Two fingers
- Zoom in/out

## Implementation

Use @lobehub/ui components with built-in touch handling.
Never implement custom gesture handlers without testing.
EOF
````

### Creating a Builtin Skill

**Scenario: Create a "Document Management" builtin skill**

**Step 1: Create directory**

```bash
mkdir -p packages/builtin-skills/src/document-mgmt/references
```

**Step 2: Create `content.ts`**

```typescript
// packages/builtin-skills/src/document-mgmt/content.ts

export const systemPrompt = `
You are the LobeHub Document Manager.

You help users:
- Create and edit documents
- Organize documents into folders
- Share documents with others
- Search document content
- Manage document versions

Key capabilities:
- Read/write documents
- Parse markdown and rich text
- Extract structured data
- Generate document outlines

Always:
- Preserve document formatting
- Maintain version history
- Check permissions before sharing
- Validate document structure
`;
```

**Step 3: Create reference files**

```typescript
// packages/builtin-skills/src/document-mgmt/references/api.ts

const content = `# Document Management API

## Endpoints

### Create Document
\`\`\`
POST /api/documents
{
  "title": "My Document",
  "content": "...",
  "type": "markdown"
}
\`\`\`

### Read Document
\`\`\`
GET /api/documents/{id}
\`\`\`

### Update Document
\`\`\`
PATCH /api/documents/{id}
{
  "content": "...",
  "title": "..."
}
\`\`\`

### List Documents
\`\`\`
GET /api/documents?folder={folderId}
\`\`\`

### Delete Document
\`\`\`
DELETE /api/documents/{id}
\`\`\`
`;

export default content;
```

**Step 4: Create `index.ts`**

```typescript
// packages/builtin-skills/src/document-mgmt/index.ts

import { type BuiltinSkill } from '@lobechat/types';
import { systemPrompt } from './content';
import { toResourceMeta } from '../helpers';
import api from './references/api';

export const DocumentMgmtSkill: BuiltinSkill = {
  content: systemPrompt,
  description: 'Manage documents, folders, and rich content editing',
  identifier: 'document-mgmt',
  name: 'Document Manager',
  resources: toResourceMeta({
    'references/api': api,
  }),
  source: 'builtin',
};
```

**Step 5: Register in `packages/builtin-skills/src/index.ts`**

```typescript
import { DocumentMgmtSkill } from './document-mgmt';

export const BUILTIN_SKILLS = [
  // ... existing skills
  DocumentMgmtSkill,
];
```

---

## Skill Document Structure

### Best Practices for Skill Content

**1. Clear Hierarchy**

```markdown
# Main Topic

## Subtopic 1

### Specific Point

- Bullet list item
- Another item
```

**2. Action-Oriented**

```markdown
❌ Bad: "This section discusses how skills can be created"
✅ Good: "To create a skill, follow these steps..."
```

**3. Examples**

```markdown
### Example Implementation

\`\`\`typescript
// Working code example
const skill = createSkill({ name: 'Example' });
\`\`\`
```

**4. Checklists**

```markdown
## Verification

- [ ] Step 1 completed
- [ ] Step 2 verified
- [ ] All requirements met
```

**5. Common Patterns**

```markdown
## Do's and Don'ts

✅ Do: Use established patterns
❌ Don't: Invent new conventions
✅ Do: Test thoroughly
❌ Don't: Assume it works
```

---

## Examples

### Example 1: Data Fetching Skill

Found in `.agents/skills/data-fetching/SKILL.md`:

```markdown
---
name: data-fetching
description: Data fetching architecture guide using Service layer +
  Zustand Store. Use when implementing data fetching, server calls,
  or client-side caching.
---

# Data Fetching Architecture Guide

## Overview

The data fetching pattern uses:

- **Service Layer** — Encapsulates API calls
- **SWR** — Client-side caching and revalidation
- **Zustand Store** — State management

## Service Layer

Create services under `src/services/`:

\`\`\`typescript
// src/services/user.ts
export class UserService {
async getUser(id: string) {
const res = await fetch(`/api/users/${id}`);
return res.json();
}
}
\`\`\`

## SWR Integration

\`\`\`typescript
import useSWR from 'swr';
import { userService } from '@/services';

function UserProfile({ id }) {
const { data, isLoading } = useSWR(
['user', id],
() => userService.getUser(id)
);

return <div>{data?.name}</div>;
}
\`\`\`

## Store Integration

\`\`\`typescript
// src/store/userStore.ts
import { create } from 'zustand';

export const useUserStore = create((set) => ({
user: null,
setUser: (user) => set({ user }),
}));
\`\`\`

## Best Practices

1. Keep services stateless
2. Use SWR for caching
3. Normalize store structure
4. Avoid race conditions
5. Handle loading/error states
```

### Example 2: Database Migrations Skill

Found in `.agents/skills/db-migrations/SKILL.md`:

This skill guides the process of creating database migrations using Drizzle ORM, including schema changes, migration generation, and deployment procedures.

---

## Advanced Features

### 1. Skill Dependencies

Some skills reference others:

```markdown
---
name: skill-a
description: Skill A description
requires: [skill-b, skill-c]
---
```

### 2. Conditional Content

Skills can include conditional sections:

```markdown
## For Desktop Apps Only

When working with Electron, also consider:

- Native file system access
- Desktop-specific APIs
```

### 3. Version-Specific Guidance

```markdown
## Framework Version Requirements

- React 19+ required for Server Components
- Next.js 15+ for App Router
- TypeScript 5.0+ recommended
```

### 4. Resource Optimization

Builtin skills support multiple resource types:

```typescript
resources: toResourceMeta({
  'references/guide.md': guideContent,
  'references/api.json': apiSpec,
  'references/examples/basic.ts': basicExample,
  'references/examples/advanced.ts': advancedExample,
});
```

### 5. Interactive Components

Marketplace skills can include:

```markdown
<Callout type="warning">
Important notice for skill users
</Callout>

<Tabs>
  <Tab title="JavaScript">
    JavaScript example
  </Tab>
  <Tab title="TypeScript">
    TypeScript example
  </Tab>
</Tabs>
```

---

## Troubleshooting

### Skill Not Loading

**Claude Agent Skill:**

- Check that `SKILL.md` exists
- Verify frontmatter YAML is valid
- Ensure description matches trigger pattern
- Check file permissions

**Builtin Skill:**

- Verify skill is exported from `packages/builtin-skills/src/index.ts`
- Check that identifier is unique
- Ensure system prompt is not empty
- Verify all resource imports are valid

### Skill Not Appearing in Skill Store

- Confirm skill source is 'market' or 'user'
- Check manifest has name and description
- Verify skill is properly registered
- Rebuild application if needed

### Resource Files Not Loading

- Check file paths match `resources` keys
- Verify content is not empty
- Ensure file encoding is UTF-8
- Check that fileHash is correct

---

## Key Takeaways

1. **Claude Agent Skills** guide development; they're instruction documents (`.agents/skills/`)
2. **Builtin Skills** provide runtime capabilities; they're compiled features (`packages/builtin-skills/`)
3. **Marketplace Skills** extend the platform via community contributions
4. Skills use YAML frontmatter + Markdown content for structure
5. Resources allow skills to include reference documents and guides
6. Each skill type has different storage, purpose, and lifecycle

---

## Related Documentation

- [AGENTS.md](./AGENTS.md) — Agent development guidelines
- [.agents/skills/](/.agents/skills/) — Existing Claude Agent Skills
- [packages/builtin-skills/src/](packages/builtin-skills/src/) — Builtin Skill implementations
- [packages/types/src/skill/](packages/types/src/skill/) — TypeScript type definitions
- [docs/usage/community/skill-management.mdx](docs/usage/community/skill-management.mdx) — User guide for skill management
