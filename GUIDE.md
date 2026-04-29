# Exercise Guide - QA-1

## Goal

Create end-to-end tests for the TaskFlow UI using Playwright for Python and pytest.

## Steps

1. Create `repo/tests/test_e2e.py`.
2. Ask Copilot:

```text
Generate Playwright E2E tests in Python with pytest for this Flask app.
Cover: page load, add task, high priority badge, mark done, delete task and filter by status.
Include fixtures to start the app and clear tasks between tests.
```

3. Review the generated tests with the SAFE framework:
   - Semantic.
   - Assertions.
   - Flakiness.
   - Edge cases.
4. Run the test suite:

```bash
pytest tests/test_e2e.py -v
```

5. Use Copilot to fix failures if needed.
6. Add at least one additional test manually.

## Expected Output

- At least five E2E tests.
- Coverage for add, delete, filter and mark-as-done flows.
- All tests passing.
