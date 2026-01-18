# AI Code Review Assignment (Python)

## Candidate
- Name: Sura Itana
- Approximate time spent: 40m

---

# Task 1 — Average Order Value

## 1) Code Review Findings

### Critical bugs
- The function divides by the total number of orders (`len(orders)`) while excluding cancelled orders from the sum, resulting in an incorrect average.
- A division-by-zero error can occur when the input list is empty.

### Edge cases & risks
- If all orders are cancelled, the function returns an incorrect value instead of handling the absence of valid orders.
- The code assumes every order contains both `"status"` and `"amount"` keys.
- The code assumes `"amount"` is always a numeric value.

### Code quality / design issues
- Business logic is inconsistent: filtering is applied only to the numerator, not the denominator.
- Lack of defensive programming against malformed order objects.

## 2) Proposed Fixes / Improvements

### Summary of changes
- Count only non-cancelled orders when computing the average.
- Safely handle empty input and cases where all orders are cancelled.
- Use safe dictionary access to avoid runtime errors.

### Corrected code
See `correct_task1.py`

> Note: The original AI-generated code is preserved in `task1.py`.

### Testing Considerations
If testing this function, focus on:
- An empty order list (to verify division-by-zero protection).
- A list where all orders are cancelled.
- A mix of cancelled and non-cancelled orders.
- Orders missing expected keys or containing zero-value amounts.
These scenarios validate correctness, robustness, and safety.

## 3) Explanation Review & Rewrite

### AI-generated explanation (original)
> This function calculates average order value by summing the amounts of all non-cancelled orders and dividing by the number of orders. It correctly excludes cancelled orders from the calculation.

### Issues in original explanation
- It incorrectly claims cancelled orders are excluded from the calculation, even though they are included in the divisor.
- It does not mention behavior for empty input or all-cancelled orders.
- The explanation overstates correctness given the flawed logic.

### Rewritten explanation
- This function calculates the average order value by summing the amounts of all non-cancelled orders and dividing by the number of non-cancelled orders. Cancelled orders are excluded from both the total and the count. If no non-cancelled orders are present, the function returns `0` to avoid division by zero.

## 4) Final Judgment
- Decision: Request Changes
- Justification:
  The original implementation contains a critical logical error that produces incorrect averages and a misleading explanation that does not reflect actual behavior.
- Confidence & unknowns:
  The proposed fix assumes that returning `0` is an acceptable business default when no valid orders exist; alternative handling (e.g., raising an exception) may be required depending on product requirements.



# Task 2 — Count Valid Emails

## 1) Code Review Findings

### Critical bugs
- The function treats any value containing `"@"` as a valid email address, which is incorrect (e.g., `"@"`, `"abc@"`, `"@abc"`).
- The function assumes all items in the input list are strings; non-string values (e.g., `None`, integers) will raise a `TypeError`.

### Edge cases & risks
- Mixed-type input lists can cause runtime errors.
- Emails with multiple `"@"` characters (e.g., `"a@b@c"`) are incorrectly counted as valid.
- Leading/trailing whitespace is not handled.
- The function name and explanation imply proper email validation, which is not performed.

### Code quality / design issues
- Validation logic is overly simplistic relative to the function’s stated purpose.
- No defensive checks are used despite untrusted input.
- The function conflates “contains @” with “valid email”.

## 2) Proposed Fixes / Improvements

### Summary of changes
- Ensure the input value is a string before validation.
- Perform minimal structural validation:
  - Exactly one `"@"`
  - Non-empty local and domain parts
- Safely ignore invalid or non-string entries.

### Corrected code
See `correct_task2.py`

> Note: The original AI-generated code is preserved in `task2.py`.

### Testing Considerations
If testing this function, focus on:
- An empty input list.
- Non-string values (e.g., `None`, numbers).
- Clearly invalid emails (`"@"`, `"abc@"`, `"@abc"`).
- Valid basic emails (`"user@example.com"`).
- Emails with multiple `"@"` characters.
These tests ensure correctness without overengineering validation.

## 3) Explanation Review & Rewrite

### AI-generated explanation (original)
> This function counts the number of valid email addresses in the input list. It safely ignores invalid entries and handles empty input correctly.

### Issues in original explanation
- The function does not truly validate email addresses; it only checks for the presence of `"@"`.
- It does not safely ignore invalid entries when non-string values are present.
- The explanation overstates both correctness and safety.

### Rewritten explanation
- This function counts the number of email-like strings in the input list by performing basic structural validation. An entry is considered valid if it is a string containing exactly one `"@"` character with non-empty text on both sides. Non-string and invalid entries are ignored, and an empty input list results in a count of zero.

## 4) Final Judgment
- Decision: Request Changes
- Justification:
  The original implementation uses insufficient validation logic and includes a misleading explanation that overclaims correctness and safety.
- Confidence & unknowns:
  The fix intentionally avoids full RFC-compliant email validation; stricter validation rules may be required depending on product or security requirements.

---

# Task 3 — Aggregate Valid Measurements

## 1) Code Review Findings

### Critical bugs
- The function divides by `len(values)` even though `None` values are excluded from the sum, resulting in an incorrect average.
- A division-by-zero error occurs when the input list is empty.
- A division-by-zero error also occurs when all values are `None` or otherwise invalid.

### Edge cases & risks
- Calling `float(v)` on non-numeric values raises `TypeError` or `ValueError`.
- Mixed input types are not safely handled, despite claims in the explanation.
- Invalid values cause the function to crash instead of being ignored.

### Code quality / design issues
- The denominator does not represent the number of valid measurements.
- There is no defensive handling for malformed or unexpected inputs.
- The implementation does not match the stated intent of the function.

## 2) Proposed Fixes / Improvements

### Summary of changes
- Count only values that can be successfully converted to floats.
- Safely ignore `None` and non-numeric values.
- Prevent division by zero when no valid measurements are present.

### Corrected code
See `correct_task3.py`

> Note: The original AI-generated code is preserved in `task3.py`.

### Testing Considerations
If testing this function, focus on:
- An empty input list.
- A list containing only `None` values.
- Mixed valid numeric values and `None`.
- Mixed valid numeric values and non-numeric values.
- Inputs containing integers, floats, and numeric strings.
These cases validate correctness, robustness, and error handling.

## 3) Explanation Review & Rewrite

### AI-generated explanation (original)
> This function calculates the average of valid measurements by ignoring missing values (None) and averaging the remaining values. It safely handles mixed input types and ensures an accurate average.

### Issues in original explanation
- The average is mathematically incorrect due to the wrong denominator.
- Mixed input types are not handled safely and can cause runtime errors.
- The explanation overstates both correctness and safety.

### Rewritten explanation
- This function calculates the average of valid measurements by converting each non-`None` value to a float and ignoring values that cannot be converted. Only successfully converted values are included in both the total and the count. If no valid measurements exist, the function returns `0` to avoid division by zero.

## 4) Final Judgment
- Decision: Reject
- Justification:
  The original implementation produces incorrect results, fails on common inputs, and includes an explanation that misrepresents the function’s behavior.
- Confidence & unknowns:
  Returning `0` when no valid measurements are present is a reasonable default; alternative behaviors (such as returning `None` or raising an exception) may be preferable depending on business requirements.
