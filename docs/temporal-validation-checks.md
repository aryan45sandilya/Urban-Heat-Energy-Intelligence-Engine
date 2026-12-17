# Check validation without rerunning the full pipeline

For the code path behind this check, see the [walkthrough](temporal-validation.md).

1. Use the README local setup with the prepared artifacts. Open the API health endpoint and the validation endpoint listed in the API reference.
2. Pick heat or energy and identify the corresponding input features and validation interval. Check that the source timestamps are ordered before interpreting its evaluation.
3. Read the leakage test cases for exclusions and temporal fields. If you run them, use the existing project test configuration and local datasets described in the pipeline guide.

## Expected result

The health and metadata checks show whether the serving process can use its artifacts. The leakage checks cover specific data assumptions. Record which check you ran when comparing model results.

## References

- [Leakage assertions](../ml/tests/test_leakage.py)
- [Pipeline guide](../docs/pipeline.md)
