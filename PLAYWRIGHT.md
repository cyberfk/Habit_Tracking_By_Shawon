# Playwright E2E Test Setup

This project uses Playwright for end-to-end testing.

## Quick Start

```bash
# Install Playwright browsers (first time only)
npx playwright install

# Run all E2E tests
npx playwright test

# Run tests with UI
npx playwright test --ui

# Run specific test file
npx playwright test e2e/auth.spec.ts

# View test report
npx playwright show-report
```

## Test Files Location

All E2E tests are in the `e2e/` directory:
- `auth.spec.ts` - Authentication flows
- `habits.spec.ts` - Habit CRUD operations
- `drag-drop.spec.ts` - Drag and drop functionality
- `offline.spec.ts` - Offline mode testing
- `sync.spec.ts` - Data sync and integrity
- `dashboard.spec.ts` - Dashboard and progress

See `e2e/README.md` for detailed documentation.
