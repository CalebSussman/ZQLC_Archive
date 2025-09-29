# CLAUDE CODE AUDIT INSTRUCTIONS - ATOL CODEBASE COMPLIANCE
**DATE**: September 28, 2025
**PURPOSE**: Systematic audit and remediation of ATOL codebase to comply with CLAUDE_CODE_RULES.md

## 🎯 INSTRUCTIONS FOR CLAUDE CODE

### Opening Statement for Claude Code:
```
Read these files in order:
1. Ref/CLAUDE_CODE_RULES.md
2. Ref/EMERGENCY_RULES.md  
3. Ref/ATOL_INTEGRATION_GUIDE.md
4. This audit instruction file

Then perform a systematic audit of the ATOL codebase following the checklist below. Create a session log named SESSION_LOG_2025_09_28_AUDIT.md to document all findings and fixes.

DO NOT DELETE ANY FUNCTIONALITY. Only refactor to comply with rules while maintaining all existing features.
```

---

## 📋 SYSTEMATIC AUDIT CHECKLIST

### PHASE 1: Console.log Elimination
```bash
# Run this command and fix EVERY occurrence:
grep -rn "console\." --include="*.tsx" --include="*.ts" app/ components/ lib/ | grep -v "console.error"

# For each console.log found:
# 1. Document location in session log
# 2. Remove the console.log statement
# 3. If it was for debugging, remove entirely
# 4. If it was for error handling, replace with console.error
# 5. Test that removal doesn't break functionality
```

**Expected Files to Check:**
- app/page.tsx
- app/browse/page.tsx
- app/log/page.tsx
- app/todo/page.tsx
- app/t/[code]/page.tsx
- components/Navigation.tsx
- components/SimpleCreateForm.tsx
- components/CSVImportDialog.tsx
- components/IndexPageContent.tsx

### PHASE 2: Component Complexity Audit

For EACH component file, calculate complexity score:
```
Score = (State Variables × 2) + (useEffects × 3) + (Nesting Depth × 4) + (Lines / 50)
```

**Audit Table Template:**
```markdown
| Component | States | Effects | Nesting | Lines | Score | Action Required |
|-----------|--------|---------|---------|-------|-------|-----------------|
| app/page.tsx | ? | ? | ? | ? | ? | ? |
| app/browse/page.tsx | ? | ? | ? | ? | ? | ? |
| app/log/page.tsx | ? | ? | ? | ? | ? | ? |
| app/todo/page.tsx | ? | ? | ? | ? | ? | ? |
| app/t/[code]/page.tsx | ? | ? | ? | ? | ? | ? |
| components/Navigation.tsx | ? | ? | ? | ? | ? | ? |
| components/IndexPageContent.tsx | ? | ? | ? | ? | ? | ? |
```

**Actions Based on Score:**
- Score > 20: IMMEDIATE REFACTOR REQUIRED
- Score 15-20: PLAN REFACTOR (document plan)
- Score 10-15: MONITOR (add TODO comments)
- Score < 10: PASS

### PHASE 3: useEffect Dependencies Audit

**Check EVERY useEffect for:**
```typescript
// VIOLATIONS TO FIX:
// 1. Function references in dependencies
useEffect(() => {}, [loadData]) // ❌ FIX THIS

// 2. Object references in dependencies  
useEffect(() => {}, [userData]) // ❌ FIX THIS

// 3. Missing dependencies
useEffect(() => {
  doSomething(value) // value must be in deps
}, []) // ❌ FIX THIS

// 4. Unnecessary dependencies
useEffect(() => {}, [stableValue, unnecessaryValue]) // ⚠️ REVIEW
```

**Fix Patterns:**
```typescript
// For function dependencies:
// Option 1: Move function inside useEffect
useEffect(() => {
  const loadData = async () => { /* ... */ }
  loadData()
}, [])

// Option 2: Use useCallback with stable deps
const loadData = useCallback(async () => { /* ... */ }, [])

// Option 3: Extract to outside component (if pure)
```

### PHASE 4: Date Handling Audit

```bash
# Find ALL date manipulations not using dateUtils:
grep -rn "new Date()" --include="*.tsx" --include="*.ts" app/ components/
grep -rn "toISOString()" --include="*.tsx" --include="*.ts" app/ components/
grep -rn ".split('T')" --include="*.tsx" --include="*.ts" app/ components/
grep -rn "toLocaleDateString" --include="*.tsx" --include="*.ts" app/ components/
```

**For EACH occurrence:**
```typescript
// REPLACE:
const date = new Date().toISOString().split('T')[0]

// WITH:
import { getLocalDateString } from '@/lib/dateUtils'
const date = getLocalDateString()
```

### PHASE 5: Form Input Audit

**For EVERY input/textarea/select element:**

```typescript
// CHECK:
// 1. Is it in an isolated component? (not mixed with complex logic)
// 2. Does onChange have console.log? (remove immediately)
// 3. Can you type "HELLO WORLD" smoothly? (test each)
// 4. Is state management simple? (just value/setValue)
```

**Test Protocol:**
```markdown
| Form Location | Isolated? | No Console? | Typing Works? | Simple State? | Fix Needed |
|---------------|-----------|-------------|---------------|---------------|------------|
| app/page.tsx - task name | ? | ? | ? | ? | ? |
| app/page.tsx - task note | ? | ? | ? | ? | ? |
| app/browse/page.tsx - universe | ? | ? | ? | ? | ? |
| app/log/page.tsx - work desc | ? | ? | ? | ? | ? |
| components/SimpleCreateForm | ✓ | ? | ? | ? | ? |
```

### PHASE 6: Complex Component Refactoring

**For components with Score > 15:**

#### Refactoring Template:
```typescript
// STEP 1: Extract data logic
// Create: components/[Component]DataContainer.tsx
export function DataContainer() {
  // Move ALL useState here
  // Move ALL useEffect here
  // Move ALL data fetching here
  return <UIComponent data={data} handlers={handlers} />
}

// STEP 2: Extract UI
// Create: components/[Component]UI.tsx  
export function UIComponent({ data, handlers }) {
  // Pure display component
  // NO useState (except local UI state)
  // NO useEffect
  // NO data fetching
}

// STEP 3: Extract forms
// Create: components/[Component]Form.tsx
export function FormComponent({ onSubmit }) {
  // Isolated form state
  // Simple controlled inputs
  // No parent dependencies
}
```

### PHASE 7: Build and Type Safety

```bash
# 1. Full TypeScript check
npx tsc --noEmit > typescript_errors.txt

# 2. Fix any 'any' types marked as EMERGENCY
grep -rn "@ts-ignore" --include="*.tsx" --include="*.ts" app/ components/
grep -rn ": any" --include="*.tsx" --include="*.ts" app/ components/

# 3. Build test
npm run build > build_output.txt

# Document all errors and fixes in session log
```

### PHASE 8: Database Pattern Audit

```typescript
// CHECK for violations of single source of truth:

// 1. Find duplicate status storage
// Look for: status being stored in multiple places
// Fix: Use task_details view for computed status

// 2. Find direct calendar manipulation without task reference
// Look for: calendar_entries inserts without task_code
// Fix: Always reference task

// 3. Find computed values being stored
// Look for: Values that could be calculated being saved
// Fix: Use database views
```

### PHASE 9: Mobile Responsiveness Audit

```markdown
| Page | 320px Test | Touch Targets 44px+ | No H-Scroll | Navigation Works |
|------|------------|---------------------|-------------|------------------|
| Home (/) | ? | ? | ? | ? |
| Browse (/browse) | ? | ? | ? | ? |
| Log (/log) | ? | ? | ? | ? |
| Todo (/todo) | ? | ? | ? | ? |
| Task (/t/[code]) | ? | ? | ? | ? |
```

### PHASE 10: Testing Protocol

After ALL fixes, test EVERY feature:

```markdown
## Core Functionality Tests
- [ ] Create new task → Appears in calendar
- [ ] Change task status → Updates everywhere
- [ ] Add note to task → Appears in calendar
- [ ] Add note in calendar → Appears on task page
- [ ] Navigate between dates → Correct data loads
- [ ] CSV Export → Contains all data
- [ ] CSV Import → Creates tasks correctly
- [ ] Type in ALL forms → Can type full sentences
- [ ] Mobile navigation → Bottom tabs work
- [ ] Search overlay → Opens and searches
```

---

## 📊 AUDIT REPORT TEMPLATE

Create this report at the end of the audit:

```markdown
# ATOL Codebase Audit Report
**Date**: September 28, 2025
**Auditor**: Claude Code
**Rules Version**: 1.0.0

## Executive Summary
- **Total Violations Found**: [number]
- **Critical Issues**: [number]
- **Fixed**: [number]
- **Remaining**: [number]

## Detailed Findings

### Console.log Violations
- **Found**: [number] occurrences
- **Removed**: [number]
- **Replaced with console.error**: [number]

### Component Complexity
- **Over limit (>20)**: [list]
- **Refactored**: [list]
- **Planned for refactor**: [list]

### useEffect Issues
- **Function dependencies**: [number] fixed
- **Missing dependencies**: [number] fixed
- **Unnecessary dependencies**: [number] removed

### Date Handling
- **Direct Date() usage**: [number] replaced
- **Now using dateUtils**: [percentage]%

### Form Issues
- **Typing problems fixed**: [list]
- **Forms extracted**: [list]

## Changes Made

### Files Modified
1. [file]: [summary of changes]
2. [file]: [summary of changes]
...

### New Files Created
1. [file]: [purpose]
2. [file]: [purpose]
...

### Refactoring Performed
1. [component]: Extracted into [new structure]
2. [component]: Simplified from [X] to [Y] states
...

## Testing Results
- Build: [PASS/FAIL]
- TypeScript: [PASS/FAIL]
- All forms typing: [PASS/FAIL]
- Mobile responsive: [PASS/FAIL]
- Data sync: [PASS/FAIL]

## Remaining Issues
1. [Issue]: [Why not fixed] - [Plan to address]
2. [Issue]: [Why not fixed] - [Plan to address]

## Recommendations
1. [Future improvement]
2. [Future improvement]

## Compliance Score
**Overall Compliance**: [X]% with CLAUDE_CODE_RULES.md
```

---

## 🚀 EXECUTION INSTRUCTIONS

### For Claude Code:

1. **Start Session**:
```bash
# Create session log
echo "# ATOL Development Session Log - 2025-09-28 AUDIT" > Ref/SESSION_LOG_2025_09_28_AUDIT.md

# Check starting state
npm run build
git status
```

2. **Execute Phases**:
- Complete each phase in order
- Document everything in session log
- Test after each major change
- Commit after each successful phase

3. **Priority Order**:
- CRITICAL: Remove all console.log (Phase 1)
- HIGH: Fix useEffect dependencies (Phase 3)
- HIGH: Fix date handling (Phase 4)
- MEDIUM: Refactor complex components (Phase 6)
- LOW: Type safety improvements (Phase 7)

4. **Preservation Rules**:
- DO NOT delete functionality
- DO NOT change business logic
- DO NOT modify database schema
- DO NOT alter UI appearance (only code structure)
- DO NOT break existing features

5. **Commit Strategy**:
```bash
# After each phase:
git add .
git commit -m "audit: Phase [X] - [Description]"

# Examples:
git commit -m "audit: Phase 1 - Remove all console.log statements"
git commit -m "audit: Phase 3 - Fix useEffect dependencies"
git commit -m "audit: Phase 6 - Extract complex forms to isolated components"
```

---

## ⚠️ STOP CONDITIONS

STOP the audit and consult EMERGENCY_RULES.md if:
- Build breaks and can't be fixed in 15 minutes
- Typing breaks in any form
- Data stops syncing
- More than 3 attempts to fix same issue
- Confusion about architecture

---

## ✅ SUCCESS CRITERIA

The audit is complete when:
- [ ] Zero console.log in components (except console.error)
- [ ] All components score < 20 complexity
- [ ] All useEffect deps are primitive values
- [ ] All dates use dateUtils.ts
- [ ] All forms allow smooth typing
- [ ] Build passes with no errors
- [ ] TypeScript check passes
- [ ] All existing features still work
- [ ] Complete audit report generated
- [ ] All changes committed with proper messages

---

**Remember**: The goal is COMPLIANCE without BREAKING anything. When in doubt, document the issue rather than risk breaking functionality.
