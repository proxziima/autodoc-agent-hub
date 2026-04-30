# LobeHub Skills Documentation - Navigation Guide

Complete documentation about LobeHub Skills and Tools, created to answer: **"How can I create a new LobeHub Skill?"** and **"What is the Document Skill?"**

---

## 📚 Documentation Files Created

### 1. **SKILL_CREATION_GUIDE.md** (Start Here!)

**Best for:** Complete understanding of skill architecture\
**Length:** \~400 lines\
**Contains:**

- Overview of all 3 skill types
- Claude Agent Skill creation (easiest)
- Builtin Skill creation (advanced)
- Real examples from codebase
- Best practices and patterns

**When to read:** You want to understand how skills work end-to-end

---

### 2. **DOCUMENT_SKILL_EXPLAINED.md** (Start Here if Asked About Document Skill!)

**Best for:** Deep dive into the Document/PageAgent tool\
**Length:** \~500 lines\
**Contains:**

- What the Document skill really is (PageAgent tool)
- The 5 core APIs (initPage, getPageContent, modifyNodes, editTitle, replaceText)
- XML document structure
- How agents use it
- Real use cases
- Code location in repo
- LiteXML format reference

**When to read:** You want to understand the Document skill specifically

---

### 3. **DOCUMENTS_SKILL_ANALYSIS.md** (Detailed Reference)

**Best for:** Complete reference on Documents feature\
**Length:** \~600 lines\
**Contains:**

- Document management architecture
- All CLI commands (lh doc, lh kb)
- Data model and relationships
- Knowledge bases integration
- Topic organization
- Use cases and patterns
- TypeScript types
- Performance tips

**When to read:** You want to use or extend Document features

---

### 4. **SKILL_QUICK_START.md** (Quick Reference)

**Best for:** Fast lookup and copy-paste examples\
**Length:** \~300 lines\
**Contains:**

- TL;DR comparison tables
- Quick decision tree
- Complete working examples
- File structure templates
- Common patterns
- Copy-paste ready code

**When to read:** You need quick answers and example code

---

### 5. **DOCUMENT_SKILL_VISUAL_MAP.md** (Visual Learning)

**Best for:** Understanding flows and relationships\
**Length:** \~400 lines\
**Contains:**

- Visual diagrams of the 5 tools
- Document structure visualization
- Agent workflow diagrams
- File location maps
- Registration flow diagrams
- Node operation examples

**When to read:** You prefer visual representations

---

### 6. **COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md** (The Master Document)

**Best for:** Understanding all 3 types of skills and how they differ\
**Length:** \~400 lines\
**Contains:**

- Comparison of Claude Agent Skill vs Builtin Skill vs Builtin Tool
- Detailed table of differences
- When to create each type
- Real examples from codebase
- Complete hierarchy diagram
- Flow from creation to use
- Quick decision guides

**When to read:** You're confused about which type of skill to create

---

## 🎯 How to Use This Documentation

### Question 1: "How do I create a new LobeHub Skill?"

**Path A: I want to guide Claude Code on development**

1. Read: SKILL_QUICK_START.md (first 2 pages)
2. Read: SKILL_CREATION_GUIDE.md (Claude Agent Skills section)
3. Copy: Example from SKILL_CREATION_GUIDE.md
4. Create: Your `.agents/skills/my-skill/SKILL.md`

**Path B: I want to give agents runtime capabilities**

1. Read: COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md (understand the difference)
2. Read: SKILL_CREATION_GUIDE.md (Builtin Skill section)
3. Copy: Example from SKILL_CREATION_GUIDE.md
4. Create: Your `packages/builtin-skills/src/` package

**Path C: I want to give agents executable functions**

1. Read: COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md
2. Read: DOCUMENT_SKILL_EXPLAINED.md (see PageAgent as example)
3. Study: Real code in `packages/builtin-tool-page-agent/`
4. Create: Your `packages/builtin-tool-*/` package

---

### Question 2: "What is the Document Skill?"

**Path A: Quick understanding**

1. Read: DOCUMENT_SKILL_VISUAL_MAP.md
2. Done! You understand the 5 tools and flow

**Path B: Complete understanding**

1. Read: DOCUMENT_SKILL_EXPLAINED.md
2. Reference: DOCUMENT_SKILL_VISUAL_MAP.md when needed
3. Check code: `packages/builtin-tool-page-agent/src/`

**Path C: Understand in context of all skills**

1. Read: COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md (understand it's a Builtin Tool)
2. Read: DOCUMENT_SKILL_EXPLAINED.md (how it works)
3. Reference: DOCUMENTS_SKILL_ANALYSIS.md for details

---

### Question 3: "What's the difference between Skills and Tools?"

**Answer:** Read COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md

- Explains the 3 different "skills"
- Shows comparison tables
- Clarifies terminology

---

## 🔍 Quick Facts

### The Document Skill

- **Real Name:** PageAgent
- **Identifier:** `lobe-page-agent`
- **Type:** Builtin Tool (not a Skill)
- **Location:** `packages/builtin-tool-page-agent/`
- **Provides:** 5 document editing APIs
- **Used By:** All agents automatically
- **Visible:** Hidden from UI (but available)

### Creating a Claude Agent Skill (Easiest)

- **Format:** Just Markdown (SKILL.md)
- **Location:** `.agents/skills/my-skill/`
- **Time:** 15 minutes
- **Example:** `.agents/skills/react/SKILL.md`
- **Triggers:** Pattern matching on task

### Creating a Builtin Skill (Medium)

- **Format:** TypeScript + Markdown
- **Location:** `packages/builtin-skills/src/my-skill/`
- **Time:** 1-2 hours
- **Includes:** System prompt + references
- **Examples:** LobeHub platform skill

### Creating a Builtin Tool (Advanced)

- **Format:** Full TypeScript implementation
- **Location:** `packages/builtin-tool-my-tool/src/`
- **Time:** 4-8 hours
- **Includes:** Executor + UI + tests
- **Example:** PageAgent tool

---

## 📖 Reading Paths by Interest

### For Product Managers

1. DOCUMENT_SKILL_VISUAL_MAP.md (understand workflows)
2. SKILL_QUICK_START.md (see what's possible)

### For Backend Developers

1. SKILL_CREATION_GUIDE.md (architecture)
2. DOCUMENT_SKILL_EXPLAINED.md (implementation example)
3. Explore code: `packages/builtin-tool-*/`

### For Frontend Developers

1. DOCUMENT_SKILL_EXPLAINED.md
2. DOCUMENT_SKILL_VISUAL_MAP.md
3. Code: `packages/builtin-tool-page-agent/src/client/`

### For DevOps/Infrastructure

1. COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md (system design)
2. SKILL_QUICK_START.md (registration)
3. Relevant code: `packages/builtin-tools/src/index.ts`

### For Contributors

1. SKILL_CREATION_GUIDE.md (full reference)
2. COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md (context)
3. All code examples and references

---

## 🎓 Learning Sequence

### Level 1: Basic Understanding (30 minutes)

1. SKILL_QUICK_START.md - Read first 3 sections
2. DOCUMENT_SKILL_VISUAL_MAP.md - Review diagrams
3. You now understand: What are the 5 Document APIs?

### Level 2: Type Differentiation (1 hour)

1. COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md - Full read
2. SKILL_QUICK_START.md - Review comparison tables
3. You now understand: Which type should I create?

### Level 3: Implementation Ready (2-3 hours)

1. SKILL_CREATION_GUIDE.md - Full read
2. DOCUMENT_SKILL_EXPLAINED.md - Full read
3. Explore code examples in codebase
4. You now understand: How do I actually build one?

### Level 4: Expert Deep Dive (4-6 hours)

1. All documentation files
2. Read actual code in `packages/builtin-tool-page-agent/`
3. Read actual code in `packages/builtin-skills/src/lobehub/`
4. Study registration in `packages/builtin-tools/src/index.ts`
5. You now understand: Complete architecture and can extend it

---

## 🔗 Cross-References

### All files mention these key locations:

```
.agents/skills/                    ← Claude Agent Skills (guidance)
packages/builtin-skills/           ← Builtin Skills (platform knowledge)
packages/builtin-tool-*/           ← Builtin Tools (runtime functions)
packages/builtin-tool-page-agent/  ← Document tool (specific example)
packages/builtin-tools/src/        ← Tool registry
```

### All files link to these examples:

- **React Skill:** `.agents/skills/react/SKILL.md`
- **LobeHub Skill:** `packages/builtin-skills/src/lobehub/`
- **PageAgent Tool:** `packages/builtin-tool-page-agent/`
- **Tool Registry:** `packages/builtin-tools/src/index.ts`

---

## ✅ Documentation Checklist

This documentation covers:

✅ **What are LobeHub skills?** (3 types explained)\
✅ **How do I create a new skill?** (Step-by-step guides)\
✅ **Where are they located?** (File paths and directories)\
✅ **What is the Document skill?** (Complete explanation)\
✅ **How does it work internally?** (Architecture and flow)\
✅ **How do I use it as an agent?** (APIs and examples)\
✅ **How do agents get these skills?** (Registration flow)\
✅ **Real code examples?** (Throughout all documents)\
✅ **Visual diagrams?** (DOCUMENT_SKILL_VISUAL_MAP.md)\
✅ **Quick reference?** (SKILL_QUICK_START.md)\
✅ **Comparison tables?** (COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md)

---

## 💡 Common Questions Answered

**Q: Is Document a Skill?**\
A: It's a Builtin Tool (category #3). See COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md

**Q: How do I create a skill like Document?**\
A: Create a Builtin Tool in `packages/builtin-tool-*/`. See SKILL_CREATION_GUIDE.md

**Q: What's the easiest skill to create?**\
A: Claude Agent Skill. Just create `.agents/skills/my-skill/SKILL.md`. See SKILL_QUICK_START.md

**Q: Where does the Document API come from?**\
A: `packages/builtin-tool-page-agent/src/manifest.ts`. See DOCUMENT_SKILL_EXPLAINED.md

**Q: How do agents know how to use Document?**\
A: Via system prompt in `systemRole.ts`. See DOCUMENT_SKILL_EXPLAINED.md

**Q: Can I see working code?**\
A: Yes, all docs point to actual codebase files. See file paths throughout.

---

## 📞 How to Use These Docs

### If you have 5 minutes:

→ Read: SKILL_QUICK_START.md first 2 pages

### If you have 15 minutes:

→ Read: DOCUMENT_SKILL_VISUAL_MAP.md

### If you have 1 hour:

→ Read: COMPLETE_LOBEHUB_SKILLS_OVERVIEW\.md + SKILL_QUICK_START.md

### If you have 3 hours:

→ Read: SKILL_CREATION_GUIDE.md + DOCUMENT_SKILL_EXPLAINED.md

### If you want to implement:

→ Read: SKILL_CREATION_GUIDE.md + check codebase + DOCUMENT_SKILL_EXPLAINED.md as reference

---

## 🎯 Summary

You now have access to comprehensive documentation explaining:

1. **What are skills in LobeHub?** (3 completely different types)
2. **How to create new skills?** (Step-by-step for each type)
3. **What is the Document Skill?** (PageAgent tool in detail)
4. **Where is everything?** (File locations and paths)
5. **How do they work?** (Architecture and flow diagrams)
6. **Real code examples** (Throughout all documents)

**Next step:** Open one of the documentation files and start reading!

**Recommended:** Start with `COMPLETE_LOBEHUB_SKILLS_OVERVIEW.md` to understand the 3 types, then choose your path.
