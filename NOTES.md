# Notes

## Assumptions
- Returning `0` when no valid data exists (e.g., no non-cancelled orders or no valid measurements) is treated as an acceptable default for this assignment. In production, raising an exception or returning `None` could be preferable depending on requirements.
- Input collections are assumed to be iterable and may contain unexpected or malformed elements.
- For Task 1, each order is assumed to be dictionary-like and may contain the keys `"status"` and `"amount"`. Missing keys are handled safely using `.get()` to avoid runtime errors.

## Known Limitations
- Email validation in Task 2 is intentionally minimal and not RFC-compliant; it only checks for exactly one `"@"` and non-empty local/domain parts.
- Numeric validation in Task 3 relies on `float()` conversion and does not enforce domain-specific constraints (e.g., negative measurements may be accepted).

## Alternative Approaches Considered
- Stricter validation or explicit error reporting for all tasks was considered but avoided to keep fixes minimal and aligned with the AI-generated code’s intent.
- For Task 3, returning `None` or raising an exception when no valid measurements exist was considered, but returning `0` was chosen for consistency with Task 1 and simplicity.
