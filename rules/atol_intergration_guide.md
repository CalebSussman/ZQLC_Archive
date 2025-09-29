# ATOL PROJECT - CLAUDE CODE INTEGRATION GUIDE
**PROJECT**: ATOL Task Management System (ZQLC)
**CREATED**: September 28, 2025
**PURPOSE**: Link Claude Code Rules to ATOL-specific implementation

## 📁 ESSENTIAL FILES FOR CLAUDE CODE

### Must Read Every Session:
1. `/home/claude/CLAUDE_CODE_RULES.md` - Primary operational rules
2. `/home/claude/EMERGENCY_RULES.md` - When struggling
3. `/workspaces/ZQLC/Ref/SESSION_LOG_[LATEST].md` - Recent context

### Project References:
```bash
# Core documentation
/workspaces/ZQLC/Ref/
├── AI_CODING_GUIDELINES.md          # ATOL-specific patterns
├── REF_DEBUGGING_REACT_TYPING_ISSUES.md  # Typing problem solutions
├── atol-complete-implementation-package.md  # Full specification
└── SESSION_LOG_*.md                 # Historical context

# Critical utilities
/workspaces/ZQLC/lib/
├── dateUtils.ts                     # ALWAYS use for dates
├── supabase.ts                      # Database client
└── csvImport.ts                     # Import/export logic
```

## 🎯 ATOL-SPECIFIC RULES

### Task Code Format Rules
```typescript
// ATOL uses specific code formats:
// Core format: UFP-##.##
// With status: S-YYYY.MM.DD_HH:MM=UFP-##.##

// ALWAYS use these patterns:
const TASK_CODE_PATTERN = /^[A-Z]{1}-[A-Z]{1,2}-\d{2}\.\d{2}$/
const STATUS_PREFIX_PATTERN = /^[RPDCFX]-\d{4}\.\d{2}\.\d{2}_\d{2}:\d{2}$/

// URL format (lowercase, no prefix):
// /t/ufp-12.03 NOT /t/UFP-12.03
```

### Component Complexity Limits (ATOL-Specific)
```typescript
// Known complex components (BE CAREFUL):
// - /app/page.tsx (Create page) - 400+ lines
// - /app/browse/page.tsx - Multiple forms
// - /app/log/page.tsx - Calendar logic

// Maximum complexity scores:
// Simple pages (todo, t/[code]): Score < 10
// Medium pages (browse): Score < 15  
// Complex pages (page, log): Score < 20 (refactor if exceeded)
```

### Database Patterns
```typescript
// ATOL Single Source of Truth:
// 1. tasks table is canonical
// 2. task_entries determine current_status
// 3. calendar_entries reference tasks
// 4. Never duplicate computed data

// Always use views for computed values:
const { data } = await supabase
  .from('task_details') // View, not table
  .select('*')

// Never store what can be computed:
// BAD: storing current_status in multiple places
// GOOD: computing from task_entries.entry_timestamp
```

## 🚨 ATOL DANGER ZONES

### Components Prone to Breaking:
1. **Universe Creation Form** (`/app/browse/page.tsx`)
   - History of typing issues
   - Extract to SimpleCreateForm pattern

2. **Calendar Entries** (`/app/log/page.tsx`)
   - Complex date/time handling
   - Timezone issues common
   - Always use dateUtils.ts

3. **Task Creation** (`/app/page.tsx`)
   - Complex status calculations
   - Bidirectional sync requirements

### Common ATOL Pitfalls:
```typescript
// ❌ NEVER: Direct date manipulation
const date = new Date().toISOString().split('T')[0]

// ✅ ALWAYS: Use dateUtils
import { getLocalDateString } from '@/lib/dateUtils'
const date = getLocalDateString()

// ❌ NEVER: Console.log in task forms
onChange={(e) => {
  console.log(e.target.value) // Breaks typing!
  setValue(e.target.value)
}}

// ✅ ALWAYS: Clean handlers
onChange={(e) => setValue(e.target.value)}
```

## 📋 ATOL SESSION LOG TEMPLATE

```markdown
# ATOL Development Session Log - [DATE]

## Session Metadata
**Date**: [YYYY-MM-DD]
**Component Focus**: [page/browse/log/todo/etc]
**ATOL Version**: [from package.json]
**Database Schema**: [version if known]

## ATOL-Specific Checks
- [ ] dateUtils.ts used for all dates
- [ ] Task codes follow UFP-##.## format
- [ ] Status codes are [R/P/D/F/C/X]
- [ ] Single source of truth maintained
- [ ] Calendar entries reference tasks

## Implementation Log
[Standard session log content]

## ATOL Integration Tests
- [ ] Task creation → Calendar entry created
- [ ] Status change → Reflected everywhere
- [ ] Notes sync → Bidirectional flow works
- [ ] CSV export → Includes all data
- [ ] Mobile nav → Bottom tabs work
```

## 🔄 ATOL WORKFLOW

### Before Modifying Any ATOL Component:

1. **Check Complexity Score**:
```bash
# Count states in component
grep "useState" /workspaces/ZQLC/app/[component]/page.tsx | wc -l

# If > 5, plan extraction first
```

2. **Review Recent Sessions**:
```bash
# Check for recent work on same component
grep -l "[component]" /workspaces/ZQLC/Ref/SESSION_LOG_*.md | tail -3
```

3. **Test Critical Functions**:
```bash
# Can create tasks?
# Can add calendar entries?
# Can change status?
# Do dates display correctly?
```

### ATOL Feature Implementation Order:
1. Create session log entry
2. Review specification in `atol-complete-implementation-package.md`
3. Check if similar pattern exists (e.g., SimpleCreateForm)
4. Implement in 50-line increments
5. Test typing after each increment
6. Test mobile view
7. Verify database sync
8. Commit with proper message format

## 🛠️ ATOL UTILITY FUNCTIONS

### Always Available:
```typescript
// Date handling
import { 
  getLocalDateString,
  getLocalTimeString,
  createLocalDate,
  formatDisplayDate 
} from '@/lib/dateUtils'

// Database
import { supabase } from '@/lib/supabase'

// Types
import type { 
  Task, 
  Universe, 
  Phylum, 
  Family 
} from '@/lib/supabase'
```

### Common ATOL Patterns:
```typescript
// Create task with calendar entry
async function createTaskWithCalendar(task: TaskInput) {
  // 1. Create task
  const { data: newTask } = await supabase
    .from('tasks')
    .insert(task)
    .select()
    .single()
    
  // 2. Create calendar entry
  if (newTask) {
    await supabase
      .from('calendar_entries')
      .insert({
        task_code: newTask.code,
        date: getLocalDateString(),
        start_time: getLocalTimeString(),
        // ... etc
      })
  }
}

// Load with computed values
async function loadTaskWithStatus(code: string) {
  // Use view for computed current_status
  const { data } = await supabase
    .from('task_details') // View, not table
    .select('*')
    .eq('base_code', code)
    .single()
    
  return data
}
```

## 🚀 ATOL QUICK COMMANDS

```bash
# Start new session
cat /home/claude/CLAUDE_CODE_RULES.md
ls -la /workspaces/ZQLC/Ref/SESSION_LOG_*.md | tail -3

# Check build health
cd /workspaces/ZQLC && npm run build

# Find complex components
find /workspaces/ZQLC/app -name "*.tsx" -exec wc -l {} \; | sort -rn | head -5

# Check for console.log
grep -r "console\." --include="*.tsx" --include="*.ts" /workspaces/ZQLC/app /workspaces/ZQLC/components

# Quick date fix
grep -r "toISOString()" --include="*.tsx" --include="*.ts" /workspaces/ZQLC

# Find recent changes
cd /workspaces/ZQLC && git log --oneline -10
```

## ⚡ ATOL EMERGENCY FIXES

### If Calendar Shows Wrong Dates:
```typescript
// CHECK: Using dateUtils?
import { getLocalDateString } from '@/lib/dateUtils'
// NOT: new Date().toISOString().split('T')[0]
```

### If Typing Breaks in Forms:
```typescript
// EXTRACT immediately to simple component
// See: /components/SimpleCreateForm.tsx for pattern
```

### If Status Doesn't Sync:
```sql
-- Check task_entries for latest status
SELECT task_id, status_code, entry_timestamp 
FROM task_entries 
WHERE task_id = [id]
ORDER BY entry_timestamp DESC;
```

### If Build Fails:
```bash
# Clear and rebuild
rm -rf /workspaces/ZQLC/.next
rm -rf /workspaces/ZQLC/node_modules/.cache
cd /workspaces/ZQLC && npm run build
```

## 📚 LEARNING FROM ATOL HISTORY

### Successful Patterns:
1. **SimpleCreateForm** - Isolated form component
2. **CSVImportDialog** - Terminal-style UI
3. **dateUtils** - Centralized date handling
4. **task_details view** - Computed values in database

### Failed Patterns:
1. Complex nested conditionals in render
2. Console.log in event handlers
3. Direct date string manipulation
4. Bidirectional state updates without single source

---

## ✅ ATOL CHECKLIST FOR CLAUDE CODE

Every ATOL session must:
- [ ] Read CLAUDE_CODE_RULES.md first
- [ ] Check recent SESSION_LOGs for context
- [ ] Use dateUtils.ts for ALL dates
- [ ] Maintain UFP-##.## code format
- [ ] Keep single source of truth (tasks table)
- [ ] Test typing in all forms
- [ ] Check mobile view (320px)
- [ ] Create detailed session log
- [ ] Commit with standard message format

---

*This guide connects Claude Code rules to ATOL-specific implementation.*
*Always prioritize CLAUDE_CODE_RULES.md, then this guide, then start work.*
