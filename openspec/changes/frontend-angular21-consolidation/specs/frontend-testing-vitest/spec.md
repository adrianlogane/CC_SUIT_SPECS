## ADDED Requirements

### Requirement: Vitest as the unit test runner
The system SHALL use Vitest, configured via `package.json` and `vitest.config.ts`, as the sole unit test runner for `03-frontEnd`, with test files named `*.spec.ts` alongside the component or service under test.

#### Scenario: Test suite runs via Vitest
- **WHEN** `npm test` is executed in `03-frontEnd`
- **THEN** all `*.spec.ts` files are discovered and run through Vitest, with no Karma or Jasmine configuration present

#### Scenario: Single test file can be targeted
- **WHEN** `npm test -- <filename-pattern>` is executed
- **THEN** only the matching test file(s) run

### Requirement: Service tests use isolated TestBed with mocked dependencies
The system SHALL test Angular services in isolation using `TestBed`, with external dependencies mocked rather than hitting real backends.

#### Scenario: Service test does not perform real HTTP calls
- **WHEN** a service test exercises a method that calls a backend API
- **THEN** the HTTP client dependency is mocked and no real network request is made

### Requirement: Component tests verify behavior, not implementation
The system SHALL test components by asserting on signal state changes and rendered output, not on internal implementation details.

#### Scenario: Component test asserts on observable behavior
- **WHEN** a component test triggers a user-facing action (e.g. calling a public method that updates a signal)
- **THEN** the test asserts on the resulting signal value or rendered DOM output, not on private internal calls
