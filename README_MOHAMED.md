# Student ID and Course Code Validation

**Owner:** Mohamed Miloud Askri
**Course:** SWE431 Software Testing and Validation (presentation slides 7-8)

## Files

| File | What it is |
|---|---|
| `src/main/java/com/swe431/registration/Validator.java` | `isValidStudentId()`, `isValidCourseCode()`, `requireValidStudentId()`, `requireValidCourseCode()` |
| `src/test/java/com/swe431/registration/ValidationTest.java` | 9 test methods, 28 test invocations |

## Rules

- Student ID: exactly 8 digits (`\d{8}`), e.g. `20231234`
- Course code: 2-4 capital letters + 3 digits (`[A-Z]{2,4}\d{3}`), e.g. `SWE431`
- No trimming: spaces make the input invalid; `null` and empty are invalid
- Malformed input throws `IllegalArgumentException`; well-formed but unknown ID throws `NoSuchElementException`

## Testing techniques

Equivalence partitioning, boundary value analysis (7 / 8 / 9 digits), parameterized tests
(`@CsvSource`, `@NullAndEmptySource`), exception assertions, state checks.

## Run only my tests

```bash
mvn test -Dtest=ValidationTest
```

Note: `ValidationTest` also uses `Student`, `Course` and `RegistrationSystem`, so the rest of the
project (Soliman's repository) must be present for it to compile.
