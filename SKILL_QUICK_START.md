# LobeHub Skills - Quick Start Guide

A quick reference for understanding and creating LobeHub skills.

## TL;DR: Skill Types

| Type                   | Location                       | Purpose                          | Example                          |
| ---------------------- | ------------------------------ | -------------------------------- | -------------------------------- |
| **Claude Agent Skill** | `.agents/skills/`              | Guide Claude Code on development | React patterns, TypeScript style |
| **Builtin Skill**      | `packages/builtin-skills/src/` | Runtime platform capability      | LobeHub CLI, document management |
| **Marketplace Skill**  | Remote repo/URL                | Community expertise              | Code review guide, writing style |

---

## Quick Answer: How to Create a New LobeHub Skill?

### If you want to... → Do this:

**Guide Claude on development best practices**

```bash
mkdir .agents/skills/my-skill
cat > .agents/skills/my-skill/SKILL.md << 'EOF'
---
name: my-skill
description: Short desc. Use when [trigger pattern]
---

# My Skill

[Markdown content with guidelines, examples, checklists]
EOF
```

**Add runtime capability to the platform**

```bash
mkdir packages/builtin-skills/src/my-skill/references

# Create content.ts (system prompt)
# Create references/*.ts (documentation)
# Create index.ts (export BuiltinSkill)
# Register in packages/builtin-skills/src/index.ts
```

**Share expertise with community**

```bash
# Create GitHub repo with:
# - skill.md (system prompt + instructions)
# - manifest.json (metadata)
# - references/ (documentation)
# - examples/ (code samples)
#
# Share via LobeHub marketplace
```

---

## Existing Documents Skill

LobeHub already has built-in **Document Management** capabilities:

### Commands Available

```bash
lh doc list                              # List documents
lh doc create -t "Title" -b "Content"   # Create document
lh doc view <id>                        # View document
lh doc edit <id> -t "New Title"         # Edit document
lh doc delete <id>                      # Delete document
lh doc parse <fileId>                   # Parse PDF/DOCX to document
lh doc link-topic <docId> <topicId>     # Organize by topic
lh doc topic-docs <topicId>             # List docs in topic
lh doc batch-create documents.json      # Batch create
```

### Use Cases

- Create knowledge bases of research papers
- Parse and organize uploaded files
- Link documents to topics for discovery
- Batch import documentation

### Where It's Defined

```
packages/builtin-skills/src/lobehub/
├── references/doc.ts    ← Document management CLI
├── references/kb.ts     ← Knowledge base management
├── references/file.ts   ← File operations
```

---

## Skill File Structure

### Claude Agent Skill Example

```
.agents/skills/my-skill/
├── SKILL.md                    ← Main skill document
└── references/                 ← Optional supporting docs
    ├── guide.md
    ├── examples.md
    └── checklist.md
```

### Builtin Skill Example

```
packages/builtin-skills/src/my-skill/
├── content.ts                  ← System prompt
├── helpers.ts                  ← Utilities (optional)
├── index.ts                    ← Export BuiltinSkill
└── references/                 ← Documentation files
    ├── api.ts
    ├── guide.ts
    └── examples.ts
```

---

## SKILL.md Format

Every skill starts with YAML frontmatter:

```markdown
---
name: skill-identifier
description: One-line description of WHEN to use this skill
---

# Skill Title

## Section 1

Content here...

## Checklist

- [ ] Item 1
- [ ] Item 2
```

**Key Points:**

- `name`: lowercase with hyphens
- `description`: Describes trigger condition
- Content: Clear, scannable, action-oriented

---

## Creating a Claude Agent Skill (Easiest)

### Complete Example: Mobile Development Guide

**Step 1: Create directory**

```bash
mkdir .agents/skills/mobile-dev
```

**Step 2: Create SKILL.md**

````markdown
---
name: mobile-dev
description: Mobile development guide. Use when implementing mobile
  features, optimizing for touch interfaces, or handling responsive design.
---

# Mobile Development Guide

## Overview

LobeHub supports: Web, Mobile, Desktop (Electron)

## Mobile-Specific Patterns

### Entry Points

- `src/spa/entry.mobile.tsx` — Mobile entry point
- `src/spa/router/mobileRouter.config.tsx` — Mobile routes

### Touch Optimization

- Use 44x44px minimum touch targets
- Avoid hover-only interactions
- Implement swipe gestures
- Use mobile components from @lobehub/ui

### Performance

- Optimize for slower connections
- Minimize bundle size
- Test on real devices
- Monitor battery impact

## Testing

```bash
bun run dev:spa
# Use browser DevTools mobile emulation
# Test on real device via debug proxy
```
````

## Checklist

- [ ] Mobile route segment created
- [ ] Touch targets ≥44x44px
- [ ] No hover-only interactions
- [ ] Tested on real device
- [ ] Performance verified

````

**Step 3: (Optional) Add references**
```bash
mkdir .agents/skills/mobile-dev/references
# Add supporting files:
# - touch-interactions.md
# - performance-tips.md
# - examples.md
````

That's it! The skill is now available for Claude to load.

---

## Creating a Builtin Skill (Advanced)

### Complete Example: Document Processing Skill

**Step 1: Create directory**

```bash
mkdir -p packages/builtin-skills/src/doc-processor/references
```

**Step 2: Create content.ts**

```typescript
// packages/builtin-skills/src/doc-processor/content.ts

export const systemPrompt = `
You are a document processing expert.

You help with:
- Parsing and extracting content from files
- Organizing documents into knowledge bases
- Linking documents to research topics
- Batch document operations

Commands available:
- lh doc create      ← Create document
- lh doc parse       ← Parse file
- lh kb create       ← Create knowledge base
- lh doc link-topic  ← Organize by topic

Best practices:
- Always use knowledge bases for organization
- Link related documents to same topics
- Batch operations are more efficient
- Parse multi-page files with --with-pages
`;
```

**Step 3: Create reference files**

```typescript
// packages/builtin-skills/src/doc-processor/references/api.ts

const content = `# Document Processing API

## CLI Commands

\`\`\`bash
lh doc create -t "Title" -b "Content"
lh doc parse <fileId>
lh kb create -n "Knowledge Base"
lh doc link-topic <docId> <topicId>
\`\`\`

## Examples

### Parse PDF
\`\`\`bash
lh file upload research.pdf
lh doc parse <fileId> --with-pages
\`\`\`

### Organize by Topic
\`\`\`bash
lh doc link-topic doc-1 machine-learning
lh doc link-topic doc-2 machine-learning
lh doc topic-docs machine-learning
\`\`\`
`;

export default content;
```

**Step 4: Create index.ts**

```typescript
// packages/builtin-skills/src/doc-processor/index.ts

import { type BuiltinSkill } from '@lobechat/types';
import { systemPrompt } from './content';
import { toResourceMeta } from '../helpers';
import api from './references/api';

export const DocProcessorSkill: BuiltinSkill = {
  content: systemPrompt,
  description: 'Advanced document processing and organization',
  identifier: 'doc-processor',
  name: 'Document Processor',
  resources: toResourceMeta({
    'references/api': api,
  }),
  source: 'builtin',
};
```

**Step 5: Register in index.ts**

```typescript
// packages/builtin-skills/src/index.ts

import { DocProcessorSkill } from './doc-processor';

export const BUILTIN_SKILLS = [
  // ... existing skills
  DocProcessorSkill,
];
```

---

## Skill Discovery (How Claude Finds Them)

### For Claude Agent Skills

The system reads the `description` field to determine when to load the skill:

```
"Use when implementing mobile features"
↓
Claude loads when task involves mobile development
```

### For Builtin Skills

Registered in `packages/builtin-skills/src/index.ts` and available at runtime:

```
Agent requests "manage documents"
↓
System loads matching builtin skill (LobeHub)
↓
Skill provides lh doc commands
```

---

## Key Differences

| Feature        | Claude Agent Skill         | Builtin Skill              |
| -------------- | -------------------------- | -------------------------- |
| **Purpose**    | Development guidance       | Runtime capability         |
| **Triggering** | Pattern matching           | Agent activation           |
| **Content**    | Instructions/guidelines    | System prompt + tools      |
| **Execution**  | Informs Claude's decisions | Executes commands          |
| **Storage**    | `.agents/skills/`          | `packages/builtin-skills/` |
| **Format**     | SKILL.md file              | TypeScript module          |
| **Complexity** | Simple markdown            | Complex types              |

---

## Common Patterns

### Pattern 1: Workflow Skill

```markdown
# Deployment Workflow Skill

## Overview

[Introduction]

## Prerequisites

[Requirements]

## Step-by-Step

1. [Action 1]
2. [Action 2]
3. [Action 3]

## Verification

[Checklist]
```

### Pattern 2: API Reference Skill

```markdown
# API Reference Skill

## Endpoints

[List all endpoints]

## Authentication

[Auth methods]

## Examples

[Code examples]

## Error Handling

[Common errors]
```

### Pattern 3: Best Practices Skill

```markdown
# Best Practices Skill

## Do's

✅ [Recommended approaches]

## Don'ts

❌ [Anti-patterns]

## Examples

[Real code examples]

## Checklist

[Verification steps]
```

---

## Resources & Documentation

| Resource           | Location                                    | Content                       |
| ------------------ | ------------------------------------------- | ----------------------------- |
| **Skill Types**    | `packages/types/src/skill/`                 | TypeScript definitions        |
| **Builtin Skills** | `packages/builtin-skills/src/`              | Example implementations       |
| **Agent Skills**   | `.agents/skills/`                           | Development guidance examples |
| **CLI Reference**  | `packages/builtin-skills/src/lobehub/`      | CLI command docs              |
| **User Guide**     | `docs/usage/community/skill-management.mdx` | User documentation            |

---

## Next Steps

1. **Understand your need**
   - Guidance → Claude Agent Skill
   - Runtime → Builtin Skill
   - Community → Marketplace Skill

2. **Choose your approach**
   - Start simple (single SKILL.md file)
   - Add references as needed
   - Document with examples

3. **Test thoroughly**
   - Claude Agent: Verify trigger patterns
   - Builtin: Test CLI commands
   - Marketplace: Validate manifest

4. **Share & maintain**
   - Document your skill
   - Handle edge cases
   - Update regularly

---

## Quick Checklist: Creating a Skill

- [ ] Identified skill purpose (guidance vs capability)
- [ ] Created appropriate directory structure
- [ ] Written SKILL.md with proper frontmatter
- [ ] Added clear, actionable content
- [ ] Included examples or code samples
- [ ] Created verification/checklist section
- [ ] (If builtin) Created content.ts system prompt
- [ ] (If builtin) Created reference files
- [ ] (If builtin) Created index.ts export
- [ ] (If builtin) Registered in packages/builtin-skills
- [ ] Tested with Claude or agents
- [ ] Documented in project README/CHANGELOG

---

## Summary

**To create a LobeHub Skill:**

1. **Claude Agent Skill** → Create `.agents/skills/skill-name/SKILL.md`
2. **Builtin Skill** → Create `packages/builtin-skills/src/skill-name/` with TypeScript
3. **Marketplace Skill** → Create GitHub repo + manifest.json

**Existing Documents Skill** uses `lh doc` commands for:

- Document creation and management
- File parsing (PDF, DOCX)
- Knowledge base organization
- Topic-based linking

**Start with Claude Agent Skills** — they're simpler and require only markdown!
