## Description

This test creates a wildcard-match (`*`) policy whose `deny.conditions` key is not a string.

## Expected Behavior

The policy should be rejected with a validation error.

## Related Issue

https://github.com/kyverno/kyverno/issues/16984
