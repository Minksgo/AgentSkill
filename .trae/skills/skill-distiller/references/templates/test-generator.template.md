# Template: Test Generator
# Domain: Testing
# Completion: 65% pre-filled
# Fill in: test framework specifics, language, assertion style

---
name: <language>-test-generator
description: >
  Generate unit and integration tests for <language> functions, classes, or
  modules. Use when the user asks to write tests, add test coverage, generate
  test cases, or create test files for existing code.
triggers:
  - 写测试
  - write tests
  - generate tests
  - add test coverage
  - 生成测试
  - 单元测试
  - unit test
  - test this function
  - create test file
  - 测试用例
---

# Skill: <Language> Test Generator

## Purpose
Teach me how to generate comprehensive unit and integration tests for <language>
code. Cover happy path, edge cases, error handling, and boundary conditions.

## When to Use
- User selects a function/class/module and asks to "write tests for this"
- User mentions test coverage, unit tests, 写测试, generate tests
- A new module is created and tests are needed
- User wants to add missing test cases to existing test files

## Workflow
### Step 1: Analyze the Target Code
Read the function/class/module to test. Identify:
- Input parameters and their types
- Return type
- Side effects (API calls, file I/O, database queries)
- Conditional branches (if/else, switch, pattern matching)
- Error throwing paths

**Verify**: You can list every distinct code path through the target.

### Step 2: Generate Test Cases
For each code path, create a test case. Use this coverage matrix:

| Category | Test Case | Expected Behavior |
|----------|-----------|-------------------|
| Happy path | Valid inputs | Correct output |
| Edge case | Boundary values (null, empty, 0, -1, max) | Graceful handling |
| Error path | Invalid inputs | Throws/propagates error |
| Async | Promise resolution/rejection | Correct async behavior |
| Side effect | Mock verification | Side effect called correctly |

**Verify**: Every branch in the target code has at least one corresponding test case.

### Step 3: Determine Mock Strategy
Identify what needs mocking:
- External API calls → mock fetch/axios/HTTP client
- Database queries → mock repository/ORM
- File system → mock fs module
- Time-dependent code → mock Date/timers
- Random values → mock random/seed

**Verify**: All external dependencies have a corresponding mock.

### Step 4: Write the Test File
Generate the test file with:
- Proper imports (testing framework, target module, mocking library)
- Describe/context blocks organizing tests logically
- Before/after hooks for setup and teardown
- One test per code path
- Descriptive test names (should <behavior> when <condition>)

```<language>
// test framework: <framework>
import { <target> } from '<module-path>';
import { describe, it, expect, beforeEach, vi } from '<test-framework>';

describe('<Target>', () => {
  describe('happy path', () => {
    it('should <expected behavior> when <condition>', () => {
      // arrange
      // act
      // assert
    });
  });

  describe('edge cases', () => {
    it('should handle null input gracefully', () => { /* ... */ });
    it('should handle empty input', () => { /* ... */ });
  });

  describe('error handling', () => {
    it('should throw <ErrorType> when <invalid condition>', () => { /* ... */ });
  });
});
```

**Verify**: Test file imports resolve. Running the test suite with `--listTests` shows
the new file is recognized.

### Step 5: Run and Validate
```bash
<test-runner-command>
```

**Verify**: All new tests pass. No existing tests are broken.

## Pitfalls & Warnings
- ❌ Testing implementation details instead of behavior → ✅ Test inputs → outputs, not internal state
- ❌ Not mocking time-dependent code → ✅ Use fake timers for deterministic Date/Timeout tests
- ❌ Over-mocking (mocking the module under test) → ✅ Only mock external dependencies
- ❌ Test names that don't describe the scenario → ✅ Use "should <do X> when <condition Y>" pattern
- ❌ Forgetting async/await in async tests → ✅ Always await promises in test assertions

## References
- <Test Framework> Docs: <URL>
