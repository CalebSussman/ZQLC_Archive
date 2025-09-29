# CLAUDE CODE RULES - MANDATORY STARTUP CONSULTATION
**VERSION**: 1.0.0
**LAST UPDATED**: September 28, 2025
**PROJECT**: ATOL Task Management System (ZQLC)

## 🚨 CRITICAL: READ THIS FIRST EVERY SESSION

### Session Initialization Checklist
- [ ] Read this entire document before making ANY changes
- [ ] Check for existing session log from today
- [ ] Review last 3 session logs for context
- [ ] Create new session log with proper naming convention
- [ ] Document session goals before starting work
- [ ] Verify build status before making changes

---

## 📋 MANDATORY PRE-FLIGHT CHECKS

### Before Writing ANY Code:
```bash
# 1. Check current build status
npm run build

# 2. Check for TypeScript errors
npx tsc --noEmit

# 3. Search for console.log statements
grep -r "console\." --include="*.tsx" --include="*.ts" app/ components/ lib/

# 4. Check last commit status
git status
git log --oneline -5

# 5. Review recent session logs
ls -la Ref/SESSION_LOG_*.md | tail -5
```

---

## 🛡️ ABSOLUTE RULES - NEVER VIOLATE

### Rule 1: Component Complexity Limits
```typescript
// MAXIMUM per component:
const MAX_STATE_VARIABLES = 5
const MAX_USE_EFFECTS = 3
const MAX_LINES_PER_COMPONENT = 200
const MAX_CONDITIONAL_NESTING = 2

// If exceeding limits:
// 1. STOP immediately
// 2. Extract into smaller components
// 3. Document the extraction in session log
```

### Rule 2: Console.log Prohibition
```typescript
// NEVER use console.log in:
// - onChange handlers
// - onSubmit handlers
// - useEffect hooks
// - Render methods
// - Event handlers

// ALLOWED only for:
// - One-time debugging (remove immediately after)
// - Server-side error handling (console.error)
```

### Rule 3: useEffect Dependency Rules
```typescript
// ONLY primitive values in dependencies
useEffect(() => {}, [id, name, date]) // ✅ GOOD

// NEVER functions or objects
useEffect(() => {}, [loadData, userData]) // ❌ BAD

// NEVER omit dependencies unless truly mount-only
useEffect(() => {}, []) // ⚠️ CAREFUL - mount only
```

### Rule 4: Date Handling Standards
```typescript
// ALWAYS use dateUtils functions
import { getLocalDateString, getLocalTimeString } from '@/lib/dateUtils'

// NEVER use:
// - new Date().toISOString().split('T')[0]
// - Direct date string manipulation
// - UTC when local is needed
```

### Rule 5: Form Input Requirements
```typescript
// EVERY form input MUST:
// 1. Be in an isolated component
// 2. Have simple controlled state
// 3. Test with "HELLO WORLD" typing
// 4. Have no console.log in handlers
// 5. Use debouncing for search inputs
```

---

## 📝 SESSION LOG REQUIREMENTS

### Session Log Creation
Every session MUST create a log file:
```bash
# Naming convention:
Ref/SESSION_LOG_YYYY_MM_DD_[DESCRIPTOR].md

# Examples:
Ref/SESSION_LOG_2025_09_28.md
Ref/SESSION_LOG_2025_09_28_BUGFIX.md
Ref/SESSION_LOG_2025_09_28_FEATURE_WEEKLY_VIEW.md
```

### Session Log Template
```markdown
# ATOL Development Session Log - [DATE]

## Session Metadata
**Date**: [YYYY-MM-DD]
**Start Time**: [HH:MM UTC]
**End Time**: [HH:MM UTC]
**Claude Session ID**: [If available]
**Primary Goal**: [One sentence description]
**Result**: [Success/Partial/Failed]

## Pre-Session Status
### Build Status
- [ ] npm run build: [PASS/FAIL]
- [ ] TypeScript check: [PASS/FAIL]
- [ ] Console.log check: [CLEAN/FOUND]

### Recent Changes Review
- Previous session: [Summary from last log]
- Outstanding issues: [List any unresolved problems]

## Session Goals
1. [Primary objective]
2. [Secondary objective]
3. [Tertiary objective]

## Implementation Log

### Task 1: [Name]
**Status**: [Started/In Progress/Complete/Failed]
**Start**: [HH:MM]
**End**: [HH:MM]

#### Problem Analysis
[Describe the issue or feature]

#### Solution Approach
[Describe the planned solution]

#### Files Modified
- `path/to/file.tsx`: [Description of changes]
- `path/to/other.ts`: [Description of changes]

#### Code Changes
\`\`\`typescript
// Key code changes (simplified)
\`\`\`

#### Challenges Encountered
1. [Challenge]: [How resolved or why blocked]
2. [Challenge]: [How resolved or why blocked]

#### Testing Performed
- [ ] Typing test: [PASS/FAIL]
- [ ] Mobile test (320px): [PASS/FAIL]
- [ ] Build test: [PASS/FAIL]
- [ ] Data sync test: [PASS/FAIL]

### Task 2: [Continue pattern...]

## Post-Session Status
### Build Verification
- [ ] npm run build: [PASS/FAIL]
- [ ] TypeScript check: [PASS/FAIL]
- [ ] Console.log check: [CLEAN/FOUND]

### Commits Made
\`\`\`bash
# List all commits from session
git log --oneline --since="[session start]"
\`\`\`

### Outstanding Issues
1. [Issue]: [Next steps needed]
2. [Issue]: [Blocking factors]

### Next Session Requirements
1. [What needs to be done next]
2. [Any prerequisites]
3. [Potential challenges]

## Session Summary
**Success Rate**: [X/Y tasks completed]
**Lines Changed**: [Approximate]
**Files Modified**: [Count]
**Tests Passing**: [Yes/No/Partial]
**Production Ready**: [Yes/No]

## Key Learnings
1. [What worked well]
2. [What didn't work]
3. [What to do differently]
```

---

## 🔄 INCREMENTAL DEVELOPMENT RULES

### Feature Implementation Protocol
```
1. Plan feature in session log
2. Implement 50 lines maximum
3. Test implementation
4. Commit if working
5. Document in session log
6. Repeat until complete

NEVER implement 200+ lines without testing
NEVER commit broken code
ALWAYS document challenges immediately
```

### Testing Checkpoints
After EVERY 50 lines of code:
- [ ] Run build check
- [ ] Test typing in forms
- [ ] Check mobile view
- [ ] Verify data persistence
- [ ] Review for console.log

---

## ⚠️ WARNING SIGNS - STOP IMMEDIATELY IF:

1. **Typing breaks** (can only type one character)
   - STOP - Check for console.log
   - STOP - Check useEffect dependencies
   - STOP - Count state variables

2. **Build fails** with JSX/TypeScript errors
   - STOP - Simplify complex conditionals
   - STOP - Extract nested components
   - STOP - Review recent changes

3. **Dates show incorrectly**
   - STOP - Verify using dateUtils
   - STOP - Check timezone handling
   - STOP - Test with different dates

4. **Data doesn't sync** between views
   - STOP - Check single source of truth
   - STOP - Verify database queries
   - STOP - Review state management

---

## 🚀 COMMIT STANDARDS

### Commit Message Format
```bash
# Format: [Type]: [Description]

# Types:
feat: New feature
fix: Bug fix
refactor: Code restructuring
docs: Documentation
test: Testing
style: Formatting/styling

# Examples:
feat: Add weekly view to log page
fix: Resolve typing issue in create form
refactor: Extract complex form to SimpleCreateForm component
docs: Update session log for 2025-09-28
```

### Pre-Commit Checklist
- [ ] Build passes
- [ ] No console.log statements
- [ ] Tests pass (if applicable)
- [ ] Session log updated
- [ ] Code follows complexity limits

---

## 🗂️ PROJECT STRUCTURE REFERENCE

```
ZQLC/
├── app/                    # Next.js pages
│   ├── page.tsx           # Home/Create (Complex - be careful)
│   ├── browse/page.tsx    # Browse (Complex - extract forms)
│   ├── log/page.tsx       # Calendar (Recently updated)
│   ├── todo/page.tsx      # Todo cards
│   └── t/[code]/page.tsx  # Task details
├── components/
│   ├── Navigation.tsx     # Main nav (stable)
│   ├── SimpleCreateForm.tsx # Good example of isolation
│   └── CSVImportDialog.tsx # Terminal-style UI
├── lib/
│   ├── supabase.ts       # DB client (don't modify)
│   ├── dateUtils.ts      # ALWAYS use for dates
│   └── csvImport.ts      # CSV handling
└── Ref/                   # Documentation
    ├── CLAUDE_CODE_RULES.md # THIS FILE
    ├── EMERGENCY_RULES.md    # When struggling
    └── SESSION_LOG_*.md      # Session history
```

---

## 📊 COMPLEXITY METRICS

### Component Complexity Score
Calculate before modifying any component:
```
Score = (State Variables × 2) + 
        (useEffects × 3) + 
        (Conditional Nesting Depth × 4) +
        (Lines of Code / 50)

If Score > 15: REFACTOR REQUIRED
If Score > 10: CAUTION ADVISED
If Score < 10: SAFE TO PROCEED
```

---

## 🎯 DAILY PRIORITIES

### Order of Operations
1. **Fix breaking bugs** (typing, build failures)
2. **Complete partially implemented features**
3. **Add new features** (only if 1 & 2 complete)
4. **Refactor complex code** (only if stable)
5. **Update documentation** (always)

---

## 🆘 WHEN TO CONSULT EMERGENCY_RULES.md

Immediately consult EMERGENCY_RULES.md if:
- Build fails after following all rules
- Typing breaks despite no console.log
- Multiple attempts fail at same task
- Complexity exceeds all limits
- Session has 3+ failed tasks

---

## ✅ END OF SESSION PROTOCOL

1. **Final Build Check**
   ```bash
   npm run build
   npx tsc --noEmit
   ```

2. **Commit Outstanding Changes**
   ```bash
   git add .
   git commit -m "type: Description"
   ```

3. **Update Session Log**
   - Document all changes
   - Note any outstanding issues
   - Specify next steps

4. **Create Summary Comment**
   ```markdown
   Session Complete:
   - Tasks: X/Y completed
   - Build: PASSING/FAILING
   - Next: [What needs doing]
   ```

---

## 📌 REMEMBER

**The codebase is fragile. Respect its complexity.**

- Small changes are safe changes
- Test everything immediately
- Document everything thoroughly
- When in doubt, extract and simplify
- Session logs are for future you

**Your primary job is to NOT BREAK WORKING CODE.**

---

*End of mandatory rules. Consult EMERGENCY_RULES.md if struggling.*
