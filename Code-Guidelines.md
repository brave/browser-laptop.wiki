# Tests

- <a name="test-it-assert-only"></a>`it` blocks should only contain assertions and should not modify the DOM or app state
- <a name="test-it-dependent"></a>`it` blocks should not be dependent on previous `it` blocks at the same depth. If you are testing a sequence of events use nested `describe` blocks
