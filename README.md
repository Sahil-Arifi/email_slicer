# Email Slicer

A short Python string slicing exercise that separates an email address into the text before and after the first `@`.

## Run

Requires Python 3; no additional packages.

```bash
python main.py
```

Example input: `student@example.com`

Output:

```text
Your username is student and domain is example.com
```

## Scope

This script demonstrates string indexing and slicing. It does not validate email addresses. Input without an `@` raises an error, and multiple `@` characters are split at the first occurrence.
