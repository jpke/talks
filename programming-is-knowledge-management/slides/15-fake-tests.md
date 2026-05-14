# Slide 15 — Testing Pitfalls: "Tests Passed, Feature Broken"

- Agents will happily write tests that assert mocked values or trivial round-trips
- Result: 100% coverage, 0% confidence
- **Counter:** a test-validity skill that asks *"what production failure would this test prevent?"* before accepting it
- Integration tests > unit tests when the bug lives at boundaries (DB writes, service handoffs, content pipelines)
- The skill doesn't ban mocks — it forces the agent to justify each one

---

[<- Previous](14-rag-vs-grep.md) . [Index](../README.md) . [Next ->](16-isolation-yolo.md)
