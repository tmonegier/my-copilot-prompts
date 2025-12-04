---
name: implementWithTDD
description: Implement solution using strict Test-Driven Development with iterative red-green cycles
argument-hint: URL or description of the problem to solve
---

# Implement Solution Using Test-Driven Development

You will implement a solution following strict TDD methodology.

## Phase 1: Requirements Analysis
1. Analyze the problem description from the provided source
2. Create a comprehensive list of all requirements including:
   - Core functional requirements
   - Edge cases
   - Boundary conditions
   - Input/output specifications

## Phase 2: TDD Implementation Cycle
For each requirement, follow this strict cycle:

### Red Phase (Create Failing Test)
- Run a subagent to create a test for ONE specific requirement
- The test MUST fail (compilation error or assertion failure)
- Verify and confirm the test fails before proceeding

### Green Phase (Minimum Implementation)
- Run a subagent to implement the MINIMUM code to make the test pass
- Do not over-engineer or implement features not yet tested
- Focus solely on making the current test pass
- Verify all tests pass before proceeding

### Iterate
- Repeat the Red-Green cycle for the next requirement
- Build incrementally: parsing → basic logic → edge cases → integration → full solution
- Each iteration should add one small piece of functionality

## Phase 3: Final Verification
1. Run complete test suite to verify all tests pass
2. Execute solution with actual input data
3. Report the final result

## Key Principles
- Never write production code without a failing test first
- Write the simplest code that makes the test pass
- Use subagents for test creation and implementation phases
- Maintain clear progress tracking throughout
- Each test should verify one specific behavior
- Build complexity gradually through small iterations
