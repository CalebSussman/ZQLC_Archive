# EMERGENCY RULES - WHEN CLAUDE CODE IS STRUGGLING
**VERSION**: 1.0.0
**LAST UPDATED**: September 28, 2025
**ACTIVATION**: When 3+ attempts fail or primary rules insufficient

## 🚨 STOP - ASSESS THE SITUATION

### Emergency Activation Triggers
You MUST consult this document when:
- [ ] Same error occurs 3+ times
- [ ] Build fails despite following all rules
- [ ] Typing is broken with no obvious cause
- [ ] Component complexity spirals out of control
- [ ] Data sync creates infinite loops
- [ ] You feel confused about the code structure

---

## 🛑 IMMEDIATE STABILIZATION PROTOCOL

### Step 1: STOP ALL WORK
```bash
# Save current state
git stash

# Return to last known good state
git checkout .

# Verify stable state
npm run build
```

### Step 2: DOCUMENT THE FAILURE
Create emergency log entry:
```markdown
## EMERGENCY LOG ENTRY - [TIME]
**Failure Type**: [Build/Typing/Sync/Logic]
**Attempted Solution**: [What you tried]
**Error Message**: [Exact error]
**Files Involved**: [List all files touched]
**Hypothesis**: [Why you think it failed]
```

### Step 3: ASSESS DAMAGE
```bash
# Check what changed
git diff HEAD

# Check for console.log infiltration
grep -r "console\." --include="*.tsx" --include="*.ts" .

# Count component complexity
wc -l [component-file]

# Check state variable count
grep "useState\|useReducer" [component-file] | wc -l
```

---

## 🔥 EMERGENCY FIXES BY PROBLEM TYPE

### TYPING BROKEN (One Character Only)

#### Immediate Actions:
```bash
# 1. Kill all console.log statements
find . -type f \( -name "*.tsx" -o -name "*.ts" \) -exec sed -i '/console\./d' {} \;

# 2. Restart dev server
# Kill the dev server completely
# Clear .next folder
rm -rf .next
npm run dev
```

#### Code Fixes:
```typescript
// EMERGENCY: Extract form immediately
// Create SimpleEmergencyForm.tsx
export default function SimpleEmergencyForm({ onSubmit }) {
  const [value, setValue] = useState('')
  
  return (
    <input 
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  )
}

// Replace complex form with simple version
// Comment out old form, don't delete yet
```

#### Nuclear Option:
```typescript
// If still broken, use uncontrolled component temporarily
<input 
  defaultValue=""
  onChange={(e) => {
    // Use refs or form data instead
  }}
/>
```

---

### BUILD FAILURES

#### JSX/TypeScript Errors:

```typescript
// EMERGENCY: Simplify ALL conditionals
// Replace complex ternaries:
{condition ? (
  nested ? (
    <Complex />
  ) : (
    <Other />
  )
) : null}

// With simple conditionals:
{condition && simple && <Simple />}
{condition && !simple && <Other />}
```

#### Type Errors:
```typescript
// EMERGENCY: Use 'any' temporarily (mark with TODO)
// @ts-ignore - EMERGENCY: Fix types after stabilization
const problematicValue: any = complexType

// Document for cleanup:
// TODO: EMERGENCY FIX - Remove 'any' type after stabilization
```

#### Import Errors:
```bash
# Clear module cache
rm -rf node_modules/.cache
rm -rf .next

# Reinstall dependencies
npm install

# Rebuild
npm run build
```

---

### DATA SYNCHRONIZATION LOOPS

#### Break the Loop:
```typescript
// EMERGENCY: Add loop breaker
const [updateCount, setUpdateCount] = useState(0)

useEffect(() => {
  if (updateCount > 3) {
    console.error('EMERGENCY: Update loop detected')
    return // Stop the loop
  }
  
  // Your effect logic
  setUpdateCount(prev => prev + 1)
}, [dependency])
```

#### Isolate the Problem:
```typescript
// EMERGENCY: Comment out all but one update source
// Test each update path individually

// Comment out:
// - useEffect hooks (one by one)
// - Event handlers
// - Subscriptions

// Re-enable one at a time to find culprit
```

---

### COMPONENT TOO COMPLEX

#### Emergency Extraction Pattern:
```typescript
// EMERGENCY: Break into 3 components immediately

// 1. Data Component (handles all state)
function DataContainer() {
  // Move ALL useState here
  // Move ALL useEffect here
  return <UIComponent {...props} />
}

// 2. UI Component (pure display)
function UIComponent({ data, handlers }) {
  // NO useState
  // NO useEffect
  // Just render
  return <div>{/* UI only */}</div>
}

// 3. Form Component (isolated input)
function FormComponent({ onSubmit }) {
  // Own state only
  // No parent dependencies
  const [local, setLocal] = useState('')
  return <form>{/* form */}</form>
}
```

---

## 🔧 EMERGENCY DEBUGGING TOOLKIT

### Console Debugging (TEMPORARY ONLY):
```typescript
// EMERGENCY DEBUG - REMOVE AFTER FIX
if (typeof window !== 'undefined') {
  (window as any).DEBUG = {
    component: this,
    state: currentState,
    props: currentProps
  }
}
// Access in browser console: window.DEBUG
```

### React DevTools Emergency:
```javascript
// In browser console:
// Find component
$r // Selected component in React DevTools

// Force update
$r.forceUpdate()

// Check props
console.table($r.props)

// Check state
console.table($r.state)
```

### Database Emergency Queries:
```sql
-- Check for data corruption
SELECT COUNT(*), status 
FROM tasks 
GROUP BY status;

-- Find orphaned entries
SELECT ce.* 
FROM calendar_entries ce
LEFT JOIN tasks t ON ce.task_code = t.code
WHERE t.id IS NULL;

-- Reset test data (CAREFUL!)
DELETE FROM calendar_entries 
WHERE date > CURRENT_DATE;
```

---

## 🚁 EMERGENCY RECOVERY PATTERNS

### Pattern 1: Gradual Reconstruction
```bash
# 1. Create minimal working version
git checkout -b emergency-fix

# 2. Start with simplest possible implementation
# 3. Add features one at a time
# 4. Test after each addition
# 5. Merge back when stable
```

### Pattern 2: Parallel Implementation
```typescript
// Keep broken version renamed
// BuildComponents_BROKEN.tsx

// Create simple version alongside
// SimpleComponent.tsx

// Gradually port features from broken to simple
// Delete broken version only when simple is complete
```

### Pattern 3: Feature Flag Isolation
```typescript
const ENABLE_COMPLEX_FEATURE = false

return (
  <>
    {ENABLE_COMPLEX_FEATURE ? (
      <ComplexBrokenComponent />
    ) : (
      <SimpleworkingComponent />
    )}
  </>
)
```

---

## 📉 COMPLEXITY REDUCTION CHECKLIST

When component is too complex:

1. **Count Everything**:
   - [ ] State variables (MAX: 5)
   - [ ] useEffect hooks (MAX: 3)
   - [ ] Event handlers (MAX: 10)
   - [ ] Conditional renders (MAX: 5)
   - [ ] Props (MAX: 10)

2. **Extract Systematically**:
   - [ ] Forms → Separate components
   - [ ] Data fetching → Custom hooks
   - [ ] Complex logic → Utility functions
   - [ ] Repeated UI → Shared components
   - [ ] State management → Context/Reducer

3. **Simplify Aggressively**:
   - [ ] Remove nice-to-have features
   - [ ] Combine related states
   - [ ] Eliminate nested conditionals
   - [ ] Flatten component hierarchy
   - [ ] Remove premature optimizations

---

## 🎯 EMERGENCY DECISION TREE

```
Is it typing related?
├─ YES → Remove ALL console.log → Extract form → Restart server
└─ NO → Continue

Is it a build error?
├─ YES → Simplify JSX → Remove complex types → Clear cache
└─ NO → Continue

Is it data sync?
├─ YES → Add loop breaker → Isolate updates → Check single source
└─ NO → Continue

Is it too complex?
├─ YES → Emergency extraction → 3-component pattern
└─ NO → Check session log for clues
```

---

## 🔄 EMERGENCY ROLLBACK PROCEDURE

### When All Else Fails:
```bash
# 1. Stash current work
git stash save "EMERGENCY: Failed attempt at [feature]"

# 2. Find last known good commit
git log --oneline -20
# Look for last "fix:" or "feat:" that you know worked

# 3. Reset to that commit
git reset --hard [commit-hash]

# 4. Document in session log
echo "EMERGENCY ROLLBACK to [commit-hash] at [time]" >> Ref/SESSION_LOG_[date].md

# 5. Create recovery branch
git checkout -b recovery-[date]-[time]

# 6. Start over with smaller steps
```

---

## 📝 POST-EMERGENCY PROTOCOL

### After Stabilization:
1. **Document Everything**:
   ```markdown
   ## Post-Emergency Report
   - What broke: [Specific description]
   - Root cause: [Why it broke]
   - Fix applied: [What solved it]
   - Prevention: [How to avoid repeat]
   - Time lost: [Hours spent]
   ```

2. **Update Rules**:
   - Add new trigger to CLAUDE_CODE_RULES.md
   - Add pattern to this document
   - Update complexity limits if needed

3. **Clean Up**:
   ```bash
   # Remove emergency debug code
   grep -r "EMERGENCY" --include="*.tsx" --include="*.ts" .
   
   # Remove TODO markers
   grep -r "TODO: EMERGENCY" --include="*.tsx" --include="*.ts" .
   
   # Remove any @ts-ignore
   grep -r "@ts-ignore" --include="*.tsx" --include="*.ts" .
   ```

4. **Test Everything**:
   - [ ] Full build test
   - [ ] All forms typing test
   - [ ] Mobile responsiveness
   - [ ] Data synchronization
   - [ ] Date handling

---

## 🆘 HUMAN INTERVENTION NEEDED

### When to Request Human Help:
- Same emergency triggered 3+ times
- Data corruption suspected
- Production system affected
- Complete confusion about architecture
- 2+ hours on single problem

### Information to Provide:
```markdown
HUMAN ASSISTANCE REQUESTED

**Problem**: [One sentence]
**Attempted Solutions**: 
1. [What you tried]
2. [What you tried]
3. [What you tried]

**Current State**:
- Build: [PASS/FAIL]
- Tests: [PASS/FAIL]
- Commit: [hash]

**Error Messages**:
```
[Exact error text]
```

**Hypothesis**: [Your best guess]
**Time Spent**: [Hours]
```

---

## 🎓 EMERGENCY LESSONS LEARNED

### From Previous Emergencies:

1. **Sept 24: Typing Broke**
   - Cause: Console.log in onChange
   - Fix: Complete form extraction
   - Prevention: No console in handlers

2. **Sept 25: Data Sync Loops**
   - Cause: Bidirectional updates
   - Fix: Single source of truth
   - Prevention: Computed values only

3. **Sept 27: Build Failures**
   - Cause: Complex JSX conditionals
   - Fix: Simplified rendering
   - Prevention: Max nesting depth 2

---

## 💡 EMERGENCY WISDOM

> "When you find yourself in a hole, stop digging."

- If 3 attempts fail, you're approaching it wrong
- Complex problems often have simple causes
- The bug is usually in the last thing you changed
- When confused, return to last known good state
- Small fixes are better than large rewrites
- Document failures - they're valuable learning

---

## ✅ EMERGENCY RESOLVED CHECKLIST

Before returning to normal development:
- [ ] Build passing
- [ ] No console.log remains
- [ ] No @ts-ignore remains  
- [ ] No "EMERGENCY" comments remain
- [ ] Session log updated with incident
- [ ] Lessons learned documented
- [ ] Rules updated if needed
- [ ] Clean commit made
- [ ] Team notified if needed

---

**Remember**: Emergencies are learning opportunities. Every failure makes the system stronger if properly documented.

**Your job during an emergency is STABILIZATION, not perfection.**

---

*After emergency resolution, return to CLAUDE_CODE_RULES.md*
