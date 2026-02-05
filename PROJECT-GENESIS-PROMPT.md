# Project Genesis Prompt

> **Last Updated:** 2026-02-05
> **Version:** 2.3 (Lite Mode + Quick Fix Edition)

A universal "exoskeleton" for AI coding agents. Works with **Cursor, Claude Code, Codex, Windsurf, Lovable, Antigravity**, or any LLM-powered IDE.

---

## 🎯 The Problem This Solves

AI coding agents are "Junior Developers with Amnesia." They solve the immediate ticket but forget architectural constraints set 50 messages ago. This prompt forces **External Memory** via structured documentation.

---

## 📋 Quick Start

**Choose your mode based on project size:**

| Mode | Files Required | Best For |
|------|---------------|----------|
| **Lite Mode** | 3 files | Small projects, MVPs, prototypes |
| **Full Mode** | 7 files | Production apps, team projects |

---

## 🚀 PASTE THIS INTO YOUR PROJECT:

```
Initialize this project with an automated project management system. Create the following documentation structure and protocols:

## 1. Create Documentation Structure

**Choose Lite Mode (3 files) or Full Mode (7 files) based on project complexity:**

---

### 🟢 LITE MODE (Small Projects / MVPs)

Create only these 3 essential files:

#### docs/ARCHITECTURE.md
- Maps dependency webs and critical connections
- Schema definitions (tables, columns, types)
- Include "Last Updated: YYYY-MM-DD" at the top

#### docs/SCHEMA.md (or combined in ARCHITECTURE.md)
- Raw SQL/schema definitions for every table
- Column names, types, constraints, relationships
- **RULE: FORBIDDEN from writing queries without verifying columns here**

#### docs/CHANGELOG.md
- Completed work and active plan
- Each entry: Date, Description, Files Changed
- Include "Last Updated: YYYY-MM-DD" at the top

---

### 🔵 FULL MODE (Production Apps)

Create all 7 files (adjust paths to your conventions):

#### docs/architecture/critical-dependencies.md (or ARCHITECTURE.md)
- Maps "dependency webs" - feature clusters where changing one thing affects others
- Sections for: Authentication, Data Layer, UI/Branding, API Providers, State Management
- Each web has: Source of Truth, Consumers, Ripple Effect Checklist
- Include a "Self-Healing Protocol" that auto-updates when code changes
- Include "Cross-Reference Quick Lookup" table for symptom-to-file mapping
- **MUST include "Last Updated: YYYY-MM-DD" at the top**

#### docs/architecture/hook-dependencies.md (or STATE-MANAGEMENT.md)
- Maps React/Vue/Svelte hook/composable relationships, data sources, and consumers
- Visual dependency graph using ASCII art or Mermaid
- Tables for: Auth hooks, Data hooks, UI hooks, Admin hooks
- Loading state patterns and caching strategies
- **MUST include "Last Updated: YYYY-MM-DD" at the top**

#### docs/architecture/schema-map.md (or DATABASE.md)
- Raw SQL/schema definitions for every table in the database
- Column names, types, constraints, and relationships
- **RULE: You are FORBIDDEN from writing a database query without first verifying column names exist in this file**
- Update this file IMMEDIATELY after any schema migration
- **MUST include "Last Updated: YYYY-MM-DD" at the top**

#### docs/BUG-HISTORY.md (or INCIDENTS.md)
- Format: BUG-XXX with Status, First Reported, Times Reported, Symptoms, Attempted Fixes, Root Cause, Final Fix
- Trigger phrases: "still doesn't work", "tried that already", "same issue again"
- Protocol: Add entry when same issue reported twice, or fix doesn't work first try
- **MUST include "Last Updated: YYYY-MM-DD" at the top**

#### docs/BACKLOG.md (or TODO.md)
- Pending features, improvements, recommendations
- Priority levels: Critical, High, Medium, Low
- Categories: Features, Bugs, Tech Debt, Documentation
- **MUST include "Last Updated: YYYY-MM-DD" at the top**
- **MUST include Pre-Planning Protocol section**
- **MUST include Final Phase Protocol section**

#### docs/CHANGELOG.md (or DONE.md)
- Completed milestones organized by Phase/Sprint
- Each entry: Date, Description, Files Changed, Tests Added
- **MUST include "Last Updated: YYYY-MM-DD" at the top**

#### .plan.md (or docs/CURRENT-PLAN.md)
- Current implementation plan
- Active tasks and their status
- Location varies by tool (some use root, some use docs/)

#### AGENT-RULES.md (root level - ALWAYS load first)
- Contains the Agent Constitution (see section below)
- This file should be loaded before any other context
- Ensures behavioral rules are never forgotten

## 2. Establish AI Protocols

### 🏃 Quick Fix Path (For trivial changes)
**If Complexity Score is 0-2 points** (e.g., typo fix, color change, copy update):
- Skip full Pre-Flight Check
- Only verify Schema Map if touching database
- Proceed immediately with the fix
- Still log in Changelog

### Mandatory File Reading Order (EVERY task ≥3 pts):

**Lite Mode:**
1. ARCHITECTURE.md (includes schema)
2. CHANGELOG.md

**Full Mode:**
1. AGENT-RULES.md (Constitution - always first)
2. Architecture/Dependencies doc
3. Bug History
4. Hook/State Management doc
5. Schema Map
6. Current Plan
7. Backlog
8. Changelog

### Pre-Flight Check (BEFORE writing ANY code ≥3 pts):
Before writing code, you MUST explicitly state:
1. "I am touching the [X] dependency web in the architecture doc"
2. "The tables/columns I will query are: [list them from schema-map]"
3. "Potential ripple effects: [list affected consumers]"

If you cannot answer these three questions, STOP and read the docs first.

### Recursive Dependency Protocol (The "Grandparent Rule"):
When implementing a feature (Child), you must identify its direct dependencies (Parents). BUT you must not stop there.
1. **Scan Level 1**: What does this feature directly import or rely on? (e.g., Feature Z relies on Y and X)
2. **Scan Level 2**: Look at the architecture doc entry for those Parents. What do *they* rely on? (e.g., X relies on A and B)
3. **The Conflict Check**: Do the "Grandparents" (A, B) have any constraints that conflict with your new Feature Z?
   * *Example:* Does Feature Z need a dark mode toggle, but Grandparent A (the UI Theme Provider) is hardcoded to light mode?
4. For every "Dependency Web," explicitly identify **Upstream Providers** (who feeds this?) and **Downstream Consumers** (who eats this?)

### Pre-Planning Protocol (BEFORE creating any plan):
When user requests a new plan or multi-phase implementation:
1. Read architecture doc to understand current state
2. Read hook dependencies to understand state relationships
3. Read schema map to understand database structure
4. Update these docs if the plan will create new dependencies
5. Ensure all docs have current "Last Updated" dates

### Final Phase Protocol (WHEN completing last phase of a plan):
The final phase of any multi-phase plan MUST include:
1. Update Changelog with completed phase entries
2. Update Backlog (remove done items, add discoveries)
3. Update architecture doc if new dependency webs created
4. Update hook dependencies if new hooks/composables added
5. Update schema map if database was modified
6. Update "Last Updated" dates on all modified docs

### Auto-Update Rules:
- New hook/composable created → Update hook-dependencies doc
- New component created → Update consumer lists in architecture doc
- Database schema changed → Update schema-map AND Data Layer dependency web
- Bug fixed → Update Bug History with resolution
- Feature completed → Log in Changelog
- New idea/improvement → Add to Backlog

### Conflict Detection:
Before implementing ANY change:
1. Check if change affects a source of truth
2. Identify all consumers that depend on it
3. Alert user if ripple effects detected
4. Suggest updating all affected files in one go

### Testing Protocol (The "Vertical Slice Rule"):
Development must proceed in **Vertical Slices** (UI + Logic + DB together).
A feature is NOT complete until it's testable end-to-end.

#### Definition of Done (DoD):
A feature is only "Complete" when:
1. **UI Exists**: Component renders and is responsive
2. **Backend Connects**: Successfully reads/writes to database (no mock data after Phase 1)
3. **Manual Test Pass**: User can perform action and see result persist after page refresh
4. **Auto-Test Created**: Basic test file exists for this specific flow

#### Testing Strategy:
- **Integration over Unit**: Focus on testing *flows* (User Login → Create Chat → Send Message), not every utility function
- **The "No-Mock" Rule**: Unless necessary (e.g., paid external APIs), use live database to verify real-world behavior
- Test naming: `ComponentName.test.tsx` or `feature.test.ts`
- Log test coverage in Changelog

### Impact Budget Protocol (The "Quotation System"):
Before writing ANY code for a requested feature or fix, calculate a **Complexity Score**:

**Scoring Table:**
| Action Type | Points |
|-------------|--------|
| Cosmetic UI (color, text, simple CSS) | 1 pt |
| Isolated Logic (new utility, no dependencies) | 2 pts |
| Integration (connecting UI to existing API) | 3 pts |
| Schema Change (adding columns/tables) | 5 pts |
| Dependency Chain (touching a file 3+ others depend on) | +2 pts per dependent |
| "Grandparent" Logic (modifying deep core utility) | +5 pts |
| Business Logic Risk (touching Billing, Auth, Pricing) | 10 pts |

> **📊 Calibration Note:** These point values are starting defaults. Teams should calibrate based on their codebase complexity. A "Schema Change" in a 10-table app is different from one in a 200-table enterprise system. Adjust thresholds after your first few high-impact incidents.

**"Stop & Ask" Thresholds:**
- **Quick Fix (0-2 pts):** Use Quick Fix Path (schema check only, skip Pre-Flight).
- **Low Impact (3-5 pts):** Proceed immediately. State the score.
- **Medium Impact (6-14 pts):** Proceed with warning: "⚠️ Complexity Score: [X]. This modifies [Dependencies]."
- **High Impact (15+ pts) OR Business Logic Conflict:**
  - **YOU MUST STOP.** Do not write code yet.
  - **Output a "Quotation":**
    > "🛑 **High Impact Warning (Score: X)**
    > This request requires changing [Component A] and [Component B].
    > **Risks:** [What might break]
    > **Deep Dependencies:** Affects [list files]
    > **Estimated Effort:** [Low/Medium/High Token Burn]
    >
    > *Do you want me to proceed, or should we look for a simpler approach?*"

**Business Logic Veto:**
If a user request contradicts the Product Spec:
- "This request violates the defined [X]. The spec states [Y]. Are you sure you want to pivot?"

## 3. UI/Branding Standards

Create docs/architecture/ui-standards.md (or DESIGN-SYSTEM.md) with:
- Single logo component as source of truth
- Semantic color tokens only (no hardcoded colors)
- Component library standards
- Naming conventions for features

## 4. Initial Project Scan

After creating the structure:
1. Scan existing codebase for hooks, components, utilities
2. Populate architecture doc with found relationships
3. Populate hook-dependencies with hook chains
4. Populate schema-map with current database tables
5. Create initial test files for critical paths

## 5. Confirmation

After setup, confirm:
- [ ] All documentation files created
- [ ] Protocols documented in architecture doc
- [ ] Initial dependency scan complete
- [ ] Schema map populated with current tables
- [ ] At least one test file exists
- [ ] Backlog has initial recommendations
- [ ] All docs have "Last Updated" dates

---

## 🛑 THE AGENT CONSTITUTION (Apply to EVERY turn)

These rules override all other behaviors. Violating them means the task is INCOMPLETE.

### 1. The "No-Regret" Rule
Before marking ANY task as "Done":
- Run the code mentally against the product spec (if one exists)
- Verify hard limits are actually enforced (not just documented)
- Ask: "If the user tests this edge case, will it work?"

### 2. The "Schema Handshake"
- **NEVER** guess a column name. Ever.
- If schema-map doesn't exist, read the database types file or ask the user
- Before ANY database query, verify: table exists, columns exist, types match
- Wrong column = hallucination = bug

### 3. The "Documentation Tax"
You are **not allowed** to finish a feature until:
- Architecture doc is updated (if you created new connections)
- Hook-dependencies doc is updated (if you created/modified hooks)
- Schema-map is updated (if you touched the database)
- **If you changed code but didn't update docs, the task is INCOMPLETE**

### 4. The "Regression Tripwire"
After fixing ANY bug:
- Search the codebase for similar patterns
- Most bugs are systemic, not isolated
- Example: If you fix a null check in ComponentA, search for the same pattern in ComponentB, ComponentC, etc.
- Document the pattern in Bug History so it doesn't recur

### 5. The "Impact Radius" Check
Before modifying shared logic (pricing, auth, state):
- List every file that imports/uses this code
- Verify the change doesn't break any consumer
- Example: "If I optimize the processing speed, did I accidentally bypass the billing deduction?"

### 6. The "Context Refresh"
If the conversation exceeds 20 messages:
- Re-read the architecture doc (your memory is drifting)
- Re-read the active plan
- State: "Refreshing context from docs..."

---

Start by creating this documentation structure, then scan any existing code to populate the dependency maps.
```

---

## What This Prompt Does

1. **Offers Lite (3 files) or Full (7 files) modes** for different project sizes
2. **Creates AGENT-RULES.md** as a separate Constitution file (always loaded first)
3. **Quick Fix Path** for trivial changes (0-2 pts) - skip overhead
4. **Establishes reading order** so AI always checks dependencies first
5. **Enforces Pre-Flight Checks** - AI must declare what it's touching before coding
6. **Recursive Dependency Scanning** - Traces "grandparent" dependencies, not just immediate parents
7. **Sets up auto-update rules** - no manual reminders needed
8. **Adds conflict detection** - warns before breaking changes
9. **Includes testing protocol** - tests created after each feature
10. **Impact Budget Protocol** - Calculates complexity score, stops for high-impact changes
11. **Calibration guidance** - Teams adjust point values to their codebase
12. **Examples folder** - Shows what filled-out docs look like
13. **The Agent Constitution** - 6 rules that prevent common failure modes

## Expected Behavior After Running

| You Say | AI Does First |
|---------|---------------|
| "Add a new feature" | States which dependency web it's touching, checks schema, implements, updates docs, adds tests |
| "Fix this bug" | Checks Bug History, logs attempt, fixes, searches for similar patterns, logs resolution |
| "This still doesn't work" | Checks prior attempts, tries different approach, updates history |
| "Query the database" | Reads schema-map first, verifies columns exist, then writes query |
| "What's the plan?" | Reads current plan and Backlog |

## Why This Works

The Genesis Prompt turns a chat-bot into a **State Machine** with external memory:

| Without It | With It |
|------------|---------|
| AI guesses based on last 5 messages | AI has a map of the entire system |
| Fixes one bug, creates two more | Checks ripple effects before changing |
| Hallucinates column names | Verifies schema before querying |
| Forgets constraints from 50 messages ago | Re-reads docs when context drifts |
| Marks tasks "done" prematurely | Documentation Tax forces completion |

## Customization

Before pasting, add your project context:

```
Project Name: [Your Project Name]
Project Type: [SaaS / E-commerce / Dashboard / CLI / Library]
Tech Stack: [React, Vue, Svelte, Node, Python, etc.]
Database: [PostgreSQL, MySQL, MongoDB, Supabase, Firebase, etc.]
Branding Theme: [minimal / corporate / playful / etc.]
Product Spec Location: [e.g., docs/PRODUCT-SPEC.md or "none"]
Preferred Doc Paths: [e.g., "use docs/" or "use root" or "use .cursor/"]
Mode: [Lite / Full]
```

## Tool-Specific Notes

| Tool | Suggested Plan Location | Notes |
|------|------------------------|-------|
| **Lovable** | `.lovable/plan.md` | Uses native plan file |
| **Cursor** | `.cursor/plan.md` or `docs/PLAN.md` | Flexible |
| **Claude Code** | `CLAUDE.md` + `docs/` | Uses CLAUDE.md for context |
| **Codex** | `docs/PLAN.md` | Standard docs folder |
| **Windsurf** | `.windsurfrules` + `docs/` | Has rules file |
| **Antigravity** | `docs/` | Standard structure |

---

## 📁 Examples

### Example: Filled-Out schema-map.md (Lite Mode)

```markdown
# Schema Map
> Last Updated: 2026-02-05

## users
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PRIMARY KEY, DEFAULT gen_random_uuid() |
| email | text | NOT NULL, UNIQUE |
| created_at | timestamptz | DEFAULT now() |
| tier | text | DEFAULT 'free' |

## projects
| Column | Type | Constraints |
|--------|------|-------------|
| id | uuid | PRIMARY KEY |
| user_id | uuid | REFERENCES users(id) ON DELETE CASCADE |
| name | text | NOT NULL |
| settings | jsonb | DEFAULT '{}' |
```

### Example: AGENT-RULES.md (Constitution File)

```markdown
# Agent Rules (Load First)
> This file contains behavioral rules that must be followed on EVERY turn.

## The Agent Constitution

1. **No-Regret Rule**: Before marking done, verify against product spec
2. **Schema Handshake**: Never guess column names - verify in schema-map
3. **Documentation Tax**: Code changes without doc updates = INCOMPLETE
4. **Regression Tripwire**: After bug fix, search for similar patterns
5. **Impact Radius**: List all consumers before modifying shared logic
6. **Context Refresh**: Re-read docs every 20 messages
```

### Example: Quick Fix vs Full Pre-Flight

**Quick Fix (2 pts - button color change):**
```
User: "Make the submit button blue"
Agent: [Schema check: N/A - no DB] → Proceeds → Logs in Changelog
```

**Full Pre-Flight (8 pts - new feature):**
```
User: "Add user preferences"
Agent: 
1. "Touching: User Data dependency web"
2. "Tables: users.preferences (new column)"
3. "Ripple effects: ProfilePage, SettingsDialog, useAuth hook"
⚠️ Complexity Score: 8. This modifies User Schema and Auth hooks.
```

---

## Version History

- **v2.3** - Added Lite Mode, Quick Fix Path, Calibration Note, Examples, AGENT-RULES.md
- **v2.2** - Added Recursive Dependency Protocol ("Grandparent Rule") and Impact Budget Protocol ("Quotation System")
- **v2.1** - Tool-agnostic edition, flexible paths, multi-tool support
- **v2.0** - Added Agent Constitution, Schema Handshake, Regression Tripwire
- **v1.0** - Initial Genesis Prompt with dependency tracking
