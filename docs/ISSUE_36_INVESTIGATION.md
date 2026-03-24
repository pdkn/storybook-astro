# Issue #36 Investigation: Astro Props Not Being Populated

## Summary
User reported that `Astro.props` is empty `{}` when rendering Card component in Storybook stories, despite providing valid `args` in story definition.

## Environment
- **Reporter**: stuartromanek
- **Astro Version**: 5.18.0 (user's setup)
- **Storybook Version**: 10.3.3
- **Vite Version**: 7.1.5
- **Status**: Issue marked as OPEN

## Key Findings

### ✅ Tests PASS with Astro 5.18.0
**Significant Discovery**: Created `sandbox-astro5-latest` app with Astro 5.18.0 and ALL tests pass!
- Card component props tests: ✅ PASS
- Framework correctly passes args to Astro.props
- Issue is **NOT reproducible** in this codebase with Astro 5.18.0

### Original Findings (with Astro 5.17.2)
- Framework pins Astro to `5.17.2` in `packages/components/package.json`
- Card tests pass with `5.17.2`
- Card component properly uses `Astro.props` and receives values from story args

## Code Path Analysis

The props flow through the framework correctly:

```
Story args → Renderer (render.tsx:225-268)
  ↓ (via HMR)
Middleware (middleware.ts:130-145)
  ↓ processImageMetadata(args)
  ↓ sanitizeRenderPayload({args, slots})
  ↓ container.renderToString({props: args, slots})
AstroContainer (experimental API)
  ↓
Component receives props as Astro.props
```

All code in this chain appears correct and properly tested.

## Potential Root Causes

### 1. User Environment-Specific (MOST LIKELY)
- User's project configuration differs from our test setup
- Different integration setup or versions
- Project structure may interfere with props passing
- **Status**: Cannot reproduce in isolation

### 2. Integration Conflict
- Some framework integration may be interfering with props passing
- User's complex setup with Preact, React, Vue, custom icons
- **Status**: Need user's actual project reproduction

### 3. Outdated Issue Report
- Issue might have been user error
- Or possibly already fixed in current codebase
- **Status**: No reproduction found with current code

## Actions Taken

1. ✅ Created `sandbox-astro5-latest` with Astro 5.18.0
2. ✅ Ran full test suite against Astro 5.18.0
3. ✅ Verified props are correctly passed and accessible
4. ✅ Confirmed issue is NOT reproducible in codebase

## Recommendations

1. **Request detailed reproduction from user**
   - Share minimal reproduction project
   - Provide exact error messages and screenshots
   - Share `.storybook/main.js` configuration

2. **Ask for more information**
   - Are they using any custom preview configurations?
   - Any custom Astro integrations beyond listed ones?
   - Exact Storybook command used to run dev server

3. **Consider closing as non-reproducible**
   - If no further response from user after 2 weeks
   - Note that framework code passes tests with both Astro 5.17.2 and 5.18.0
   - Suggest reopening if user can provide reproduction

## Timeline
- **Reported**: 2026-03-23
- **Initial Investigation**: 2026-03-24 (found code path is correct)
- **Reproduction Test**: 2026-03-24 (unable to reproduce with Astro 5.18.0)
- **Status**: AWAITING USER RESPONSE or CLOSE as NON-REPRODUCIBLE

## Test Evidence

### sandbox-astro5 (Astro 5.17.2)
- ✅ 6 test files
- ✅ 7 tests passing

### sandbox-astro5-latest (Astro 5.18.0)
- ✅ 6 test files  
- ✅ 7 tests passing

Both configurations correctly pass `Astro.props` through the render pipeline.
