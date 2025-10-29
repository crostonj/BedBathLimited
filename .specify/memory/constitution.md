<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0 (minor version - new technology allowance)
- Modified principles: I. Static-First Architecture → Modern Static Architecture, II. Minimal Dependencies → Justified Dependencies
- Added sections: None
- Templates: ✅ All templates reviewed for alignment
- No follow-up TODOs
-->

# BedBathLimited E-Commerce Constitution

## Core Principles

### I. Modern Static Architecture
Website MUST be deployable as static files to CDN/static hosting services. React applications MUST use static site generation (SSG) or client-side rendering (CSR) approaches. Server-side rendering (SSR) is prohibited except for essential e-commerce functions handled by external services (payments, inventory APIs). Build output MUST be static files that work without a running server.

**Rationale**: Ensures deployment flexibility, simple hosting, and fast global delivery while allowing modern development frameworks.

### II. Justified Dependencies
Project MUST limit external dependencies to essential, well-maintained libraries with proven track records. All dependencies MUST be justified and documented. React and its ecosystem are permitted if they serve the collaborative development and user experience goals. Total bundle size SHOULD remain under 1MB for initial page load, with code splitting for larger applications.

**Rationale**: Balances modern development productivity with performance and maintenance considerations.

### III. Collaborative Development (NON-NEGOTIABLE)
All code changes MUST support concurrent development by up to 3 team members without conflicts. This requires:
- Modular file structure with clear ownership boundaries
- Feature branch workflow with pull request reviews
- Shared coding standards and automated formatting
- Clear documentation for setup and contribution

**Rationale**: Enables efficient team collaboration while maintaining code quality and preventing integration conflicts.

### IV. Progressive Enhancement
Website core functionality (product browsing, information access) MUST work with basic HTML and CSS as a fallback. JavaScript enhancements (including React components) MUST gracefully degrade when JavaScript is disabled. Critical user journeys MUST have non-JavaScript fallbacks even when using modern frameworks.

**Rationale**: Ensures accessibility, better SEO, faster initial load times, and resilience to JavaScript failures even with modern frameworks.

### V. Build Simplicity
Build process MUST use well-established, standard tools in the chosen technology stack. For React projects, use Create React App, Next.js, or Vite with minimal configuration. Development setup MUST be achievable with standard commands (npm install, npm start). Local development MUST work without external service dependencies.

**Rationale**: Reduces onboarding time, minimizes build failures, and ensures any team member can contribute quickly regardless of framework choice.

## Technology Constraints

**Allowed Technologies**:
- HTML5, CSS3, JavaScript (ES2020+)
- React with static generation (Next.js SSG, Gatsby) or client-side rendering
- Modern CSS solutions: CSS Modules, Styled Components, Tailwind CSS
- Static site generators: Next.js, Gatsby, or similar React-based tools
- Package management: npm or yarn for dependency management
- CSS preprocessors: Sass/SCSS (if build tooling supports it)

**Prohibited Technologies**:
- Server-side rendering frameworks requiring running servers
- Database dependencies for core functionality (use external APIs)
- Overly complex build configurations that require extensive maintenance
- Frameworks requiring specialized deployment infrastructure

**Hosting Requirements**:
- Static hosting compatible (Vercel, Netlify, Azure Static Web Apps, AWS S3+CloudFront)
- CDN support for global performance
- HTTPS by default
- Support for single-page application routing

## Development Workflow

**Branch Strategy**:
- Main branch: production-ready code only
- Feature branches: individual developer work using SpecKit naming (###-feature-name)
- Pull requests required for all changes with one reviewer approval

**Code Standards**:
- Prettier for automatic formatting
- ESLint for JavaScript/React quality
- Semantic HTML with proper accessibility attributes
- Mobile-first responsive design
- React best practices: hooks, functional components, proper state management

**Review Process**:
- All pull requests MUST pass automated checks (linting, formatting)
- Manual review MUST verify: accessibility compliance, mobile responsiveness, performance impact
- Constitution compliance check required for all changes

**Testing Requirements**:
- Manual testing on multiple browsers (Chrome, Firefox, Safari)
- Mobile device testing required
- Lighthouse performance score MUST remain above 85 (adjusted for React applications)
- Component testing for React components (Jest, React Testing Library)

## Governance

This constitution supersedes all other development practices. Amendments require unanimous agreement from active contributors and MUST include:
- Documentation of the change rationale
- Impact assessment on existing code
- Migration plan if breaking changes

All pull requests and code reviews MUST verify constitutional compliance. Any complexity beyond these principles MUST be explicitly justified and approved by the team.

**Version**: 1.1.0 | **Ratified**: 2025-10-24 | **Last Amended**: 2025-10-24
