Let me share some best practices for writing clear and effective git commit messages:

A good commit message should have:

1. A concise subject line (50 chars or less) that:
   - Starts with a capital letter
   - Uses imperative mood ("Add feature" not "Added feature" or "Adds feature")
   - Doesn't end with a period
   - Clearly describes what the change does

2. A blank line between the subject and body

3. A detailed body (if needed) that:
   - Wraps at ~72 characters
   - Explains the "what" and "why" (not the "how")
   - Uses bullet points for multiple notes
   - Can reference issue numbers or tickets

Here are some examples:

Good subject lines:
```
Fix memory leak in image processor
Add login rate limiting
Update user authentication flow
```

Complete example:
```
Add password strength requirements

- Require minimum 8 characters
- Must include uppercase, lowercase, and numbers
- Prevents common passwords via lookup table
- Fixes issue #123

This change improves account security and aligns with 
NIST password guidelines. The lookup table adds 50KB 
to the bundle size but prevents the top 10,000 most 
common passwords.
```

Bad examples to avoid:
```
fixed stuff
made some changes
WIP
bug fixes and updates
```

Additional tips:
- Make each commit a logical unit of change
- Don't mix multiple unrelated changes in one commit
- Write messages assuming someone else will read them later
- If struggling to write the message, the commit might be too large
