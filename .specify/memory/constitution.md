<!--
Sync Impact Report:
- Version change: [TEMPLATE] → 1.0.0
- Initial constitution creation for Pipe Mania web game project
- Principles defined: 5 core principles focused on web game development
- Sections added: Core Principles, Development Standards, Quality Gates, Governance
- Templates requiring updates:
  ✅ .specify/templates/plan-template.md (Constitution Check section aligned)
  ✅ .specify/templates/spec-template.md (Requirements structure aligned)
  ✅ .specify/templates/tasks-template.md (Task phases aligned with principles)
- No deferred placeholders - all values defined
-->

# Pipe Mania Constitution

## Core Principles

### I. Progressive Enhancement

The game MUST work with basic HTML/CSS/JavaScript before adding advanced features.

**Rules**:
- Core game logic MUST function without framework dependencies
- Enhanced features (animations, sound, leaderboards) are additive
- Game state MUST be representable as plain JavaScript objects
- Each enhancement layer MUST degrade gracefully if unavailable

**Rationale**: Ensures broad compatibility, easier testing, and maintainable codebase.

### II. Component-Based Architecture

Game elements MUST be implemented as self-contained, reusable components.

**Rules**:
- Each game element (pipe piece, grid cell, timer, score) is an independent component
- Components MUST have clear input/output contracts
- No direct DOM manipulation outside component boundaries
- Components MUST be testable in isolation

**Rationale**: Pipe Mania has many reusable elements (different pipe types, grid
cells, UI controls). Component architecture prevents code duplication and enables
independent development.

### III. Test-First Development (NON-NEGOTIABLE)

Tests MUST be written and approved before implementation begins.

**Rules**:
- User scenarios → Draft tests → User approval → Tests fail → Implement
- Game logic tests MUST NOT depend on DOM or rendering
- Each pipe connection rule MUST have corresponding test
- Flow validation logic MUST be independently testable
- Red-Green-Refactor cycle strictly enforced

**Rationale**: Game logic bugs (incorrect pipe connections, flow validation errors)
destroy user experience. Tests ensure correctness before visual implementation.

### IV. Performance First

The game MUST maintain 60fps during active gameplay on target devices.

**Rules**:
- Render cycle MUST complete within 16ms
- Game state updates and rendering MUST be decoupled
- Animation MUST use CSS transforms or requestAnimationFrame
- Asset loading MUST not block initial gameplay
- Performance budgets: <100KB initial JS, <500KB total assets

**Rationale**: Smooth gameplay is essential for puzzle games. Frame drops distract
players and break immersion.

### V. Accessibility & Usability

The game MUST be playable by users with diverse abilities.

**Rules**:
- Keyboard navigation MUST support all game actions
- Color-blind safe palette MUST be default or available as option
- Sound effects MUST have visual alternatives
- Game MUST work on screen readers (with alternative mode if needed)
- Touch targets MUST be minimum 44×44px

**Rationale**: Gaming should be inclusive. Accessibility features often improve
usability for all players.

## Development Standards

### Technology Stack

**Approved Technologies**:
- Frontend Framework: React, Vue, or Svelte (choose one based on team expertise)
- State Management: Context API, Vuex, or Svelte stores (framework-aligned)
- Build Tool: Vite (fast development, optimized production builds)
- Testing: Vitest + Testing Library + Playwright
- CSS: CSS Modules or Tailwind CSS
- TypeScript: Mandatory for type safety

**Constraints**:
- No framework mixing (choose one and commit)
- No jQuery or legacy libraries
- Bundle size MUST stay within performance budgets
- All dependencies MUST be actively maintained

### Code Quality

- TypeScript strict mode MUST be enabled
- ESLint + Prettier MUST be configured and enforced
- All public functions MUST have JSDoc comments
- Complex game logic MUST have inline explanatory comments
- No magic numbers - use named constants

## Quality Gates

### Pre-Implementation Gates

Before starting implementation, the following MUST be validated:

1. **Game Logic Clarity**: All pipe connection rules documented
2. **Test Coverage Plan**: Test scenarios written for user approval
3. **Performance Budget**: Defined and agreed upon
4. **Accessibility Requirements**: Keyboard navigation map defined

### Implementation Gates

During development:

1. **Tests First**: All tests written, reviewed, and failing before implementation
2. **Code Review**: Minimum one peer review before merge
3. **Performance Check**: Frame rate profiling on target devices
4. **Accessibility Audit**: Keyboard + screen reader testing

### Release Gates

Before deployment:

1. **Test Coverage**: Minimum 80% coverage for game logic
2. **Performance Validation**: 60fps maintained in stress testing
3. **Cross-Browser Testing**: Chrome, Firefox, Safari, Edge (latest versions)
4. **Accessibility Compliance**: WCAG 2.1 Level AA for critical paths

## Governance

### Amendment Process

1. Proposed changes MUST be documented with rationale
2. Changes MUST be reviewed by project leads
3. Breaking changes require migration plan and team consensus
4. Version bump follows semantic versioning (MAJOR.MINOR.PATCH)

### Compliance

- All pull requests MUST verify constitutional compliance
- Architecture decisions that violate principles MUST be documented and justified
  in Complexity Tracking section of plan.md
- Constitution supersedes convenience - violations require formal exception process

### Version Management

- **MAJOR**: Principle removal, redefinition, or architectural pivot
- **MINOR**: New principle added or significant guidance expansion
- **PATCH**: Clarifications, typo fixes, non-semantic improvements

**Version**: 1.0.0 | **Ratified**: 2025-10-15 | **Last Amended**: 2025-10-15
