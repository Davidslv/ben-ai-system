# Ben AI System - PARA Organization

This directory implements the **PARA (Projects, Areas, Resources, Archives)** organizational framework designed by Tiago Forte.

## Structure

```
📂 ben-ai-system/
├── 1. Projects/        (Actionable: Short-Term Goals with Deadlines)
├── 2. Areas/           (Ongoing: Standards to Maintain)
├── 3. Resources/       (Reference: Topics of Interest)
└── 4. Archives/        (Inactive: Completed or Dormant)
```

## The Actionability Hierarchy

| Priority | Category | Actionability | Description |
|----------|----------|---------------|-------------|
| 1 | **Projects** | Highest | Specific goals with deadlines |
| 2 | **Areas** | High | Ongoing responsibilities |
| 3 | **Resources** | Low | Reference materials |
| 4 | **Archives** | Zero | Inactive/historical items |

## Core Principles

### Dynamic Flow
- **Move Down:** Completed Projects → Archives
- **Move Across:** Resources → Projects/Areas when they become actionable
- **Move Up:** Resources feed Areas, which generate Projects

### File Naming Convention

```
YYYY-MM-DD-[status]-description-[tags].extension
```

**Status Prefixes:**
- `[wip]-` : Work in Progress
- `[review]-` : Pending Review
- `[final]-` : Approved Final Version
- `[ref]-` : Reference Material
- `[archived]-` : Archived Item

**Example:** `2025-11-29-[wip]-project-proposal-[marketing-strategy].docx`

## Maintenance Guidelines

1. **Just-In-Time Organization:** Organize items as they arrive (30-second rule)
2. **The "P-A" Test:** Ask "Is this a Project?" first, then "Is this an Area?"
3. **Minimize Active Projects:** Keep 10-15 active projects maximum
4. **Weekly Review:** Move completed items to Archives regularly
5. **Tool Agnostic:** Apply the same structure across all tools

## Ignore List

The following are excluded from PARA organization:
- `.git`, `.gitignore`
- `node_modules/`
- `.DS_Store`
- `tools/`

## Getting Started

1. Review each category's README file for detailed guidelines
2. Start placing new items in the appropriate category
3. Schedule a weekly review to maintain the system
4. Follow the naming conventions for all files

---

**Remember:** The goal is to maximize actionability and minimize digital clutter. When in doubt, place items in the most actionable category.

