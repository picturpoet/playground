# Debug Brief: Next.js Build Errors

## Environment
- Next.js 13.5.1
- Running in StackBlitz WebContainers
- Uses Supabase

---

## Issues to Fix (Priority Order)

### 1. CRITICAL: StackBlitz/Next.js SIGINT Compatibility Issue

**Error:**
```
TypeError [ERR_INVALID_ARG_TYPE]: The "code" argument must be of type number. Received type string ('SIGINT')
```

**Root Cause:** Next.js 13.5.1 has a compatibility issue with StackBlitz's WebContainers environment. The `process.exit()` call in Next.js's cleanup handler passes 'SIGINT' as a string instead of an exit code number.

**Prompt for AI:**
```
Upgrade Next.js to version 14.x or later to fix the StackBlitz WebContainers compatibility issue with SIGINT handling. Run:

npm install next@latest react@latest react-dom@latest

If upgrading causes breaking changes, alternatively downgrade to Next.js 13.4.x which doesn't have this issue:

npm install next@13.4.19
```

---

### 2. HIGH: Deprecated Dependencies

**Warnings:**
- eslint@8.49.0 (no longer supported)
- rimraf@3.0.2, glob@7.1.7, inflight@1.0.6 (deprecated)
- @humanwhocodes packages (deprecated)

**Prompt for AI:**
```
Update the project dependencies to their latest supported versions:

1. Update ESLint to v9:
   npm install eslint@latest @eslint/config-array @eslint/object-schema --save-dev

2. If ESLint 9 causes issues with your config, use ESLint 8.57.0 (last v8 release):
   npm install eslint@8.57.0 --save-dev

3. Run npm audit fix to address other deprecated packages:
   npm audit fix
```

---

### 3. MEDIUM: Supabase Realtime Critical Dependency Warning

**Warning:**
```
Critical dependency: the request of a dependency is an expression
./node_modules/@supabase/realtime-js/dist/main/RealtimeClient.js
```

**Root Cause:** Dynamic `require()` in @supabase/realtime-js that webpack can't statically analyze.

**Prompt for AI:**
```
This is a known issue with @supabase/supabase-js. To suppress this warning:

Option A - Update Supabase to latest:
npm install @supabase/supabase-js@latest

Option B - Add to next.config.js to ignore the warning:
const nextConfig = {
  webpack: (config) => {
    config.module.exprContextCritical = false;
    return config;
  },
};

The warning doesn't affect functionality - it's safe to ignore if it persists after updating.
```

---

### 4. LOW: Browserslist Database Outdated

**Warning:**
```
Browserslist: caniuse-lite is outdated
```

**Prompt for AI:**
```
Update the browserslist database:
npx update-browserslist-db@latest
```

---

## Complete Fix Prompt

Copy this entire prompt to your AI:

```
I have a Next.js 13.5.1 project running in StackBlitz with these issues:

1. SIGINT TypeError when stopping the dev server (StackBlitz compatibility)
2. Multiple deprecated dependencies (eslint, rimraf, glob)
3. Supabase realtime-js critical dependency warning
4. Outdated browserslist database

Please fix these in order:

1. Upgrade Next.js to 14.x (or 13.4.19 if 14 causes breaking changes)
2. Update ESLint to latest supported version and run npm audit fix
3. Update @supabase/supabase-js to latest and configure next.config.js to suppress the webpack warning if needed
4. Update browserslist database

Show me the exact commands to run and any config file changes needed.
```

---

## Notes

- The SIGINT error only occurs when you press Ctrl+C - it doesn't affect the actual app functionality
- The Supabase warning is cosmetic and won't break your app
- If you're not on StackBlitz, the SIGINT issue may not apply to you
