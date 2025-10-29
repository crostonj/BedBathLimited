# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [e.g., React 18, TypeScript 5.x, Next.js 14 or NEEDS CLARIFICATION]  
**Primary Dependencies**: [e.g., React Router, Material-UI, REST client libraries or NEEDS CLARIFICATION]  
**Storage**: [static files, external APIs, localStorage, external services or N/A]  
**Testing**: [Jest, React Testing Library, Cypress, browser testing or NEEDS CLARIFICATION]  
**Target Platform**: [static hosting (Vercel, Netlify, Azure Static Web Apps) or NEEDS CLARIFICATION]
**Project Type**: [React SPA/SSG - determines source structure]  
**Performance Goals**: [Lighthouse score >85, <1MB initial load, <3s LCP or NEEDS CLARIFICATION]  
**Constraints**: [external API dependencies, progressive enhancement, mobile-first or NEEDS CLARIFICATION]  
**Scale/Scope**: [team size ≤3, component count, concurrent users or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- [ ] **Modern Static Architecture**: Solution uses static generation or client-side rendering, deployable as static files
- [ ] **Justified Dependencies**: Dependencies documented and justified, bundle size <1MB with code splitting
- [ ] **Collaborative Development**: Modular structure supports 3-person team, clear file ownership
- [ ] **Progressive Enhancement**: Core functionality has non-JavaScript fallbacks even with React
- [ ] **Build Simplicity**: Standard React tooling (CRA, Next.js, Vite), minimal configuration

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
