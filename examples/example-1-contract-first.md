# Behavior Contract: User Registration Email Validation

## Context

Project uses TypeScript, Zod, and Vitest. Test files live adjacent to source files. Naming convention is `describe` blocks for modules and `it` blocks with behavior-focused snake_case names.

## Before: Vague Intent

"Validate email addresses."

## After: Behavior Contract

Feature: Email address validation during registration

Given the registration form has an email field
And the user enters an email address
When the user submits the form
Then the system validates the email format
And shows an error if the email is invalid
And accepts valid email addresses used by real customers

## Examples

| Input | Expected |
| --- | --- |
| `alice@example.com` | accepted |
| `user+tag@example.com` | accepted |
| `first.m.last@example.co.uk` | accepted |
| `missing-at.example.com` | rejected with `Email must contain @` |
| `alice@` | rejected with `Email must contain a domain` |
| `alice@example` | rejected with `Email must contain a valid domain` |
| `` | rejected with `Email is required` |

## Test Plan

Test layer: unit, focused on the email validation schema.

Fixture strategy: `emailCases` table with `[input, expectedResult, expectedMessage]` rows. Keep cases local to the spec until another validation behavior reuses them.

First failing test:

```ts
describe("registration_email_schema", () => {
  it.each(emailCases)("validates_email_format_for_%s", (input, expected) => {
    expect(validateRegistrationEmail(input)).toEqual(expected);
  });
});
```

Minimal production change: implement or tighten the registration email schema without changing form submission or persistence behavior.

Verification:

```bash
npm test -- registration-email
npm test
```

## Edge Cases

- Missing `@` symbol.
- Missing domain.
- Missing top-level domain.
- Empty string.
- Uppercase local or domain parts; accepted and normalized only if the product contract requires normalization.
- Plus addressing; accepted.
- Dots in local part; accepted.

## Residual Risk

Full RFC 5322 compliance is intentionally out of scope unless product requirements demand it. The contract targets common registration behavior and customer-facing error messages.
