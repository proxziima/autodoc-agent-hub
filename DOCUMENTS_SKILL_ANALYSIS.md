# LobeHub Documents Skill - Comprehensive Analysis

## Overview

LobeHub includes a comprehensive **Documents Management** system built into the core **LobeHub Builtin Skill**. This document provides a detailed analysis of how the Documents feature works and how it's integrated into the skill system.

---

## Documents Skill Architecture

### Location

The Documents skill is defined as part of the main **LobeHub Builtin Skill**:

```
packages/builtin-skills/src/lobehub/
├── references/
│   ├── doc.ts  ← Documents Management CLI Reference
│   ├── kb.ts   ← Knowledge Base (related)
│   ├── file.ts ← File Management (related)
│   └── [other references]
```

### System Prompt Integration

The LobeHub skill system prompt includes instructions for document management. When an agent has the LobeHub skill enabled, it can execute document commands through the `lh doc` CLI interface.

---

## Documents CLI Commands

### Complete Command Reference

From `packages/builtin-skills/src/lobehub/references/doc.ts`:

```bash
# List Documents
lh doc list [-L <limit>] [--file-type <type>] [--source-type <type>]

# View Document
lh doc view <id>

# Create Document
lh doc create -t <title> -b <body> [--kb <kbId>] [--parent <folderId>]

# Batch Create
lh doc batch-create <jsonFile>

# Edit Document
lh doc edit <id> [-t <title>] [-b <body>]

# Delete Documents
lh doc delete <ids...> [--yes]

# Parse File
lh doc parse <fileId> [--with-pages]

# Link to Topic
lh doc link-topic <docId> <topicId>

# List Topic Documents
lh doc topic-docs <topicId> [--type <type>]
```

### Usage Examples

**1. Creating a document**

```bash
# Simple document
lh doc create -t "My Notes" -b "This is the content"

# From file
lh doc create -t "Full Report" -F report.txt --kb <kbId>

# In a folder
lh doc create -t "Chapter 1" -b "..." --parent <folderId>
```

**2. Listing documents**

```bash
# All documents (limit 20)
lh doc list

# With custom limit
lh doc list -L 50

# Filter by file type
lh doc list --file-type pdf

# Filter by source
lh doc list --source-type markdown
```

**3. Batch operations**

```bash
# Create multiple documents from JSON
lh doc batch-create documents.json

# JSON format:
# [
#   { "title": "Doc 1", "body": "Content 1" },
#   { "title": "Doc 2", "body": "Content 2" }
# ]
```

**4. Parsing uploaded files**

```bash
# Extract text from uploaded file
lh doc parse <fileId>

# Include page breaks
lh doc parse <fileId> --with-pages
```

**5. Organization**

```bash
# Link document to a topic
lh doc link-topic <docId> <topicId>

# List all documents in a topic
lh doc topic-docs <topicId>
```

---

## Documents Data Model

### Core Concept: What is a Document?

In LobeHub, a **Document** is:

- **Text content** that can be standalone or part of a Knowledge Base
- **Structured** with title, body, and metadata
- **Portable** between Knowledge Bases and Topics
- **Queryable** through search and list operations
- **Versionable** with edit history

### Document Relationships

```
Document
  ├── Knowledge Base (optional)
  ├── Parent Folder (optional)
  ├── Topics (many-to-many)
  └── File Source (if parsed from upload)
```

### Document Types

```
File Source Type | Created By | Command
─────────────────────────────────────────
markdown        | User       | lh doc create
pdf             | User       | lh doc parse <file>
docx            | User       | lh doc parse <file>
text            | User       | lh doc create -F <file>
batch           | System     | lh doc batch-create
```

---

## Related Features

### 1. Knowledge Bases (KB)

Knowledge Bases are containers for documents:

```bash
# KB Commands (related)
lh kb list
lh kb create -n "My KB"
lh kb add-doc <kbId> <docId>
```

### 2. File Management

Documents can be parsed from uploaded files:

```bash
# File Commands (related)
lh file list
lh file upload <path>
lh file parse <fileId>  # Creates document from file
```

### 3. Topic Organization

Documents can be linked to Topics:

```bash
# Topic Commands (related)
lh topic list
lh topic create -n "Research"
lh doc link-topic <docId> <topicId>
```

---

## Use Cases

### 1. Documentation Management

```bash
# Create technical documentation
lh doc create \
  -t "API Reference" \
  -F api-docs.md \
  --kb documentation-kb

# Organize by topics
lh doc link-topic < api-doc-id > research-topic
lh doc link-topic < api-doc-id > production-topic
```

### 2. Knowledge Base Building

```bash
# Batch upload research papers
lh doc batch-create papers.json --kb research-kb

# Later, search documents
lh doc topic-docs research-papers-topic
```

### 3. Content Organization

```bash
# Create nested structure
lh doc create -t "Chapter 1" -b "..." --parent book-folder
lh doc create -t "Chapter 2" -b "..." --parent book-folder

# List all in folder
lh doc list --parent book-folder
```

### 4. Multi-Source Aggregation

```bash
# Parse PDF
lh doc parse uploaded-pdf.pdf --kb research-kb

# Create manual notes
lh doc create -t "Summary" -b "..." --kb research-kb

# Link to same topic
lh doc link-topic pdf-doc summary-topic
lh doc link-topic manual-doc summary-topic
```

---

## Integration with Skill System

### How Documents Work in Agents

When an agent has the **LobeHub skill** enabled:

1. **System Prompt** includes document management instructions
2. **Skill References** provide CLI command documentation
3. **Agent can call** `lh doc` commands during execution
4. **Skill Resources** include API and examples

### Skill Resources for Documents

```typescript
// From LobeHub skill definition
resources: {
  'references/doc': docReferenceContent,
  'references/kb': knowledgeBaseContent,
  'references/file': fileManagementContent,
}
```

### Agent Workflow Example

When you ask an agent to "Create a knowledge base for AI research papers":

```
1. Agent receives task
2. Checks LobeHub skill resources
3. Reads lh doc commands
4. Creates: lh kb create -n "AI Research"
5. Batch uploads: lh doc batch-create papers.json
6. Organizes: lh doc link-topic <docId> <topicId>
7. Verifies: lh doc topic-docs research-topic
```

---

## TypeScript Type Definitions

### Document Types

From `packages/types/src/`:

```typescript
interface Document {
  id: string;
  title: string;
  content: string;
  createdAt: Date;
  updatedAt: Date;

  // Optional relationships
  kbId?: string; // Knowledge Base ID
  folderId?: string; // Parent folder
  fileSourceId?: string; // If parsed from file
  topics?: string[]; // Topic associations

  // Metadata
  fileType?: string; // pdf, docx, md, etc
  sourceType?: string; // markdown, pdf, etc
  pageCount?: number; // For multi-page docs
}

interface DocumentList {
  documents: Document[];
  total: number;
  limit: number;
  offset: number;
}
```

---

## How to Create a Documents-Focused Skill

If you want to create a skill that extends document management capabilities:

### Option 1: Claude Agent Skill (Development Guidance)

Create `.agents/skills/document-management/SKILL.md`:

```markdown
---
name: document-management
description: Document management patterns and best practices. Use when
  implementing document handling, knowledge base organization, or
  content parsing workflows.
---

# Document Management Skill

## Overview

LobeHub's document system provides:

- Text content storage
- Multi-format parsing (PDF, DOCX, Markdown)
- Knowledge base organization
- Topic-based linking
- Batch operations

## Key Patterns

### Creating Documents Programmatically

\`\`\`typescript
import { documentService } from '@/services';

await documentService.create({
title: 'My Document',
content: '# Content',
kbId: 'kb-123',
topics: ['research', 'ai']
});
\`\`\`

### Parsing Files

\`\`\`bash

# Upload file

lh file upload research.pdf

# Parse to document

lh doc parse <fileId> --with-pages
\`\`\`

## Best Practices

1. Always associate documents with a Knowledge Base
2. Use Topics for logical organization
3. Parse multi-page files with --with-pages
4. Batch create when possible
5. Link related documents to same topics
```

### Option 2: Builtin Skill (Runtime Capability)

Create `packages/builtin-skills/src/doc-tools/index.ts`:

```typescript
import { type BuiltinSkill } from '@lobechat/types';

export const DocToolsSkill: BuiltinSkill = {
  content: `
You are a document processing expert.

You can:
- Create and organize documents
- Parse files and extract content
- Manage knowledge bases
- Link documents to topics

When asked to organize content:
1. Create appropriate Knowledge Base
2. Parse or create documents
3. Link documents to Topics
4. Verify organization
  `,
  description: 'Advanced document processing and organization',
  identifier: 'doc-tools',
  name: 'Document Tools',
  resources: {
    'references/guide': {
      content: '# Document Processing Guide...',
      fileHash: 'abc123',
      size: 1024,
    },
  },
  source: 'builtin',
};
```

---

## API Integration Points

### Document Service

```typescript
// src/services/document.ts
class DocumentService {
  // Create
  async create(input: CreateDocumentInput): Promise<Document>;

  // Read
  async get(id: string): Promise<Document>;
  async list(filter?: DocumentFilter): Promise<DocumentList>;

  // Update
  async update(id: string, input: UpdateDocumentInput): Promise<Document>;

  // Delete
  async delete(ids: string[]): Promise<void>;

  // Parse
  async parseFile(fileId: string, options?: ParseOptions): Promise<Document>;

  // Organization
  async linkToTopic(docId: string, topicId: string): Promise<void>;
  async listByTopic(topicId: string): Promise<Document[]>;

  // Batch
  async batchCreate(inputs: CreateDocumentInput[]): Promise<Document[]>;
}
```

### TRPC Endpoints

```typescript
// src/server/routers/document.ts
router
  .query('list', ...) // List documents
  .mutation('create', ...) // Create document
  .mutation('update', ...) // Update document
  .mutation('delete', ...) // Delete documents
  .mutation('parseFile', ...) // Parse uploaded file
  .mutation('linkToTopic', ...) // Associate with topic
  .query('byTopic', ...) // Get documents for topic
```

---

## Common Patterns

### Pattern 1: Knowledge Base with Topics

```bash
# Create KB
lh kb create -n "Research Library"

# Create documents
lh doc create -t "Paper 1" -F paper1.pdf --kb kb-123
lh doc create -t "Paper 2" -F paper2.pdf --kb kb-123
lh doc create -t "Summary" -b "..." --kb kb-123

# Organize
lh doc link-topic doc-1 machine-learning
lh doc link-topic doc-2 machine-learning
lh doc link-topic doc-3 machine-learning

# Query
lh doc topic-docs machine-learning
```

### Pattern 2: Dynamic Content Aggregation

```bash
# Start with user input
lh doc create -t "User Notes" -b "..."

# Add parsed files
lh doc parse uploaded-research.pdf

# Auto-organize by content
# (Can be done via agent reasoning)
lh doc link-topic notes-id research-topic
lh doc link-topic parsed-id research-topic
```

### Pattern 3: Multi-Format Support

```bash
# Handle different formats
lh doc create -F document.md --kb kb-1          # Markdown
lh doc parse uploaded-file.pdf --kb kb-1        # PDF
lh doc parse uploaded-file.docx --kb kb-1       # Word
lh doc create -t "Notes" -F notes.txt --kb kb-1 # Text
```

---

## Performance Considerations

### Batch Operations

```bash
# ❌ Slow: Individual creates
lh doc create -t "Doc 1" -b "..."
lh doc create -t "Doc 2" -b "..."
lh doc create -t "Doc 3" -b "..."

# ✅ Fast: Batch create
lh doc batch-create documents.json
```

### Query Optimization

```bash
# Filters reduce result set
lh doc list --file-type pdf        # Only PDFs
lh doc list --source-type markdown # Only markdown
lh doc list -L 10                  # Limit results

# Topic queries are indexed
lh doc topic-docs topic-id
```

---

## Troubleshooting

### Document Not Found

```bash
# Verify document exists
lh doc list | grep "document-id"

# Check Knowledge Base
lh kb list

# Verify topic association
lh doc topic-docs topic-id
```

### Parse Failures

```bash
# Ensure file is uploaded
lh file list

# Check file format support
# Supported: PDF, DOCX, Markdown, Text

# Verify file is readable
lh file view <fileId>
```

### Organization Issues

```bash
# Verify relationships
lh doc view <docId>

# Check topic contents
lh doc topic-docs <topicId>

# Fix associations
lh doc link-topic <docId> <topicId>
```

---

## Key Takeaways: Creating a Documents Skill

When creating a Documents-related skill in LobeHub:

1. **Leverage existing APIs** — Don't reinvent; use `lh doc` commands
2. **Understand relationships** — Documents → KB → Topics
3. **Support multiple formats** — PDF, DOCX, Markdown, Text
4. **Batch when possible** — Use `batch-create` for efficiency
5. **Organize intelligently** — Link documents to Topics for discoverability
6. **Use CLI commands** — Agents interact via `lh doc` interface
7. **Type safely** — Use TypeScript definitions from `@lobechat/types`

---

## Related Resources

- **Documents CLI**: `packages/builtin-skills/src/lobehub/references/doc.ts`
- **Knowledge Bases**: `packages/builtin-skills/src/lobehub/references/kb.ts`
- **File Management**: `packages/builtin-skills/src/lobehub/references/file.ts`
- **Type Definitions**: `packages/types/src/`
- **Document Service**: `src/services/document.ts` (if exists)
- **TRPC Router**: `src/server/routers/document.ts` (if exists)

---

## Example: Building a Research Aggregator Skill

Here's how you might create a skill that uses Documents:

```markdown
---
name: research-aggregator
description: Aggregate and organize research papers into knowledge bases.
  Use when collecting, parsing, and organizing academic papers or research documents.
---

# Research Aggregator Skill

## Overview

This skill helps you:

1. Parse research papers (PDF, DOCX)
2. Extract key information
3. Organize into Knowledge Bases
4. Link by research topics
5. Enable semantic search

## Workflow

### Step 1: Create Knowledge Base

\`\`\`bash
lh kb create -n "AI Research 2025"
\`\`\`

### Step 2: Batch Upload Papers

\`\`\`bash

# Prepare JSON manifest

cat > papers.json << 'EOF'
[
{ "title": "Attention Is All You Need", "body": "..." },
{ "title": "BERT: Pre-training", "body": "..." }
]
EOF

# Batch create

lh doc batch-create papers.json --kb kb-123
\`\`\`

### Step 3: Organize by Topic

\`\`\`bash

# Link papers to research areas

lh doc link-topic paper-1 transformers
lh doc link-topic paper-2 transformers
lh doc link-topic paper-3 language-models
\`\`\`

### Step 4: Enable Discovery

\`\`\`bash

# Query by topic

lh doc topic-docs transformers
\`\`\`

## Best Practices

- Always create a dedicated KB per research area
- Use consistent topic naming
- Include author and date in document title
- Store parsed abstracts as document content
- Link related papers across topics
```

This example demonstrates how to build a skill that leverages the core Documents capabilities.

---

## Summary

The **Documents skill** in LobeHub is:

1. **Built-in** to the LobeHub platform
2. **CLI-based** using `lh doc` commands
3. **Integrated** with Knowledge Bases and Topics
4. **Multi-format** supporting PDF, DOCX, Markdown, Text
5. **Programmable** via services and TRPC routers
6. **Extendable** through custom skills and agents

To create a new Documents-related skill, understand this architecture and build upon it rather than replacing it.
