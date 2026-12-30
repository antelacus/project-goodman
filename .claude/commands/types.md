---
description: Regenerate Supabase TypeScript types and validate compilation
---

# Types Command

Regenerate Supabase types and verify they compile correctly.

## Process

1. **Check for Supabase project ID** in environment or ask user
2. **Regenerate types** from current database schema
3. **Validate TypeScript compilation** with `tsc --noEmit`
4. **Report any type errors** that need fixing

## Commands

### Regenerate Types

Run from the repository root with the approved project ID in `PROJECT_ID`. Keep `src/lib/database/types.ts` as the handwritten export layer. Only replace the generated file after validating the candidate. Check for pending local edits first.

```bash
(
  set -eu
  : "${PROJECT_ID:?Set the approved project ID}"
  dir=src/lib/database
  tmp=$(mktemp -d "$dir/.types.XXXXXXXX")
  trap 'rm -f "$tmp/candidate.ts"; rmdir "$tmp"' EXIT
  candidate="$tmp/candidate.ts"
  npx supabase gen types typescript --project-id "$PROJECT_ID" > "$candidate"
  test -s "$candidate"
  grep -Eq '^export (type|interface) Database[ ={]' "$candidate"
  grep -Eq '^export type Json[ =]' "$candidate"
  ./node_modules/.bin/tsc --noEmit --skipLibCheck --target es2020 "$candidate"
  mv "$candidate" "$dir/database.types.ts"
)
```

Stop on failure. After a successful replacement, check the project and review the diff.

### Validate Compilation

```bash
npx tsc --noEmit
```

## When to Use

Run this command after:

- Applying database migrations
- Changing table schemas
- Adding new RLS policies
- Creating new database functions

## Output

Report:
- Whether types were regenerated successfully
- Any TypeScript compilation errors
- Files that may need updates due to schema changes

## Notes

- The project ID can be found in the Supabase dashboard
- Generated types live in `src/lib/database/database.types.ts`
- If compilation fails, review the error messages and fix affected code
