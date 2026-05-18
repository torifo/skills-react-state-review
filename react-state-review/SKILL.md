---
name: react-state-review
description: Use when reviewing React component state design - identifies derived state that should be calculated, mutation bugs, missing keys, and proper immutable updates
---

# React State Review

## Overview

Review React state design for common anti-patterns. Catch derived state
that should be computed, mutations that bypass re-renders, missing keys,
and over-use of useEffect for sync.

## When to Use

- Reviewing a React component's state structure
- Component re-renders too often or not enough
- "State out of sync" bugs
- Before merging components with multiple useState hooks

## What to Check (Priority Order)

### 1. Derived State (Most Common Issue)

**Bad:** Storing what can be calculated.
```tsx
const [items, setItems] = useState<Item[]>([]);
const [total, setTotal] = useState(0);  // ❌ derived

useEffect(() => {
  setTotal(items.reduce((s, i) => s + i.price, 0));
}, [items]);
```

**Good:** Calculate inline.
```tsx
const [items, setItems] = useState<Item[]>([]);
const total = items.reduce((s, i) => s + i.price, 0);  // ✅ derived value
```

**Why:** Derived state can desync. Calculation can't.

### 2. Mutation Instead of New Reference

**Bad:** Mutating then setting.
```tsx
items.push(newItem);
setItems(items);  // ❌ same reference, no re-render
```

**Good:** New array.
```tsx
setItems([...items, newItem]);  // ✅ new reference
// or
setItems(prev => [...prev, newItem]);
```

### 3. Object/Array Updates

**Bad:** Mutating nested.
```tsx
user.address.city = "Tokyo";
setUser(user);  // ❌ no re-render
```

**Good:** Spread at every level.
```tsx
setUser({
  ...user,
  address: { ...user.address, city: "Tokyo" }
});
```

For deep nesting, consider Immer:
```tsx
import { produce } from 'immer';
setUser(produce(draft => { draft.address.city = "Tokyo"; }));
```

### 4. Missing/Bad Keys in Lists

**Bad:** Index as key.
```tsx
items.map((item, i) => <Item key={i} {...item} />)  // ❌ unstable
```

**Good:** Stable unique ID.
```tsx
items.map(item => <Item key={item.id} {...item} />)  // ✅
```

**Why:** Index causes re-mount on reorder, losing input state and animations.

### 5. useState Used as useRef

**Bad:** State for values that don't trigger render.
```tsx
const [timerId, setTimerId] = useState<number>();  // ❌ no UI use
```

**Good:** Use ref.
```tsx
const timerId = useRef<number>();
```

### 6. Multiple Related useState → Consider Reducer

**Bad:** Many related states.
```tsx
const [page, setPage] = useState(1);
const [pageSize, setPageSize] = useState(20);
const [sortBy, setSortBy] = useState('date');
const [sortDir, setSortDir] = useState('desc');
```

**Good:** Single state object or reducer.
```tsx
const [query, setQuery] = useState({
  page: 1, pageSize: 20, sortBy: 'date', sortDir: 'desc'
});
// or useReducer for complex transitions
```

### 7. setState in Render

**Bad:** Causes infinite loop.
```tsx
function Component() {
  const [x, setX] = useState(0);
  setX(x + 1);  // ❌ infinite re-render
  return <div>{x}</div>;
}
```

## Workflow

### Step 1: List All State

For the component, list every `useState`, `useReducer`, `useRef`.

### Step 2: For Each State, Ask

- Is it derived from other state? → calculate inline
- Does it trigger UI? If no, → useRef
- Is it mutated anywhere? → fix to immutable updates
- Is it synced via useEffect? → likely should be derived

### Step 3: For Each List Render, Check

- Does it use a stable unique `key`?
- Are items reordered? Index as key will break.

### Step 4: Suggest Refactor

Show before/after for each finding. Explain WHY (re-render, sync, mount).

### Step 5: Verify

Run the component, check React DevTools:
- Profiler shows expected re-renders only?
- "Why did this render?" shows expected reason?

## Quick Reference: When to Use What

| Need | Use |
|------|-----|
| UI value that changes | `useState` |
| Value derived from other state | calculate inline |
| Value that doesn't trigger render | `useRef` |
| Many related state transitions | `useReducer` |
| Expensive calculation | `useMemo` |
| Function passed to memoized child | `useCallback` |
| Side effect with cleanup | `useEffect` |

## Rules

1. NEVER store derived state — calculate it
2. NEVER mutate state — always new references
3. NEVER use index as key in reorderable lists
4. NEVER call setState during render
5. PREFER calculation over useEffect sync

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| useEffect to sync derived state | Just calculate inline |
| `arr.push()` then `setArr(arr)` | `setArr([...arr, x])` |
| Many useState for related values | One object or useReducer |
| useState for non-UI values | useRef |
| Index as key | Stable item.id |

## Red Flags — STOP

- "useState is the React way, use it for everything" → derived = inline
- "Mutating is faster than spreading" → React skips re-render entirely
- "Index works fine, just one list" → it works until items reorder
- "useEffect everywhere is fine" → most are derivable
