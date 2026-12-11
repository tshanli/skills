# Keel deviation log

Log a line each time an AI clearly breaks a Keel rule. Classify the cause:
- missing: no rule covers the case
- ambiguous: a rule exists but can be read the wrong way
- execution: the rule is clear and was simply not followed

Change Keel only after repeated missing/ambiguous entries on the same point. Execution errors alone are not a reason to add rules. Re-test the original failing prompt after any change.

| Date | Tool / model | Rule | What happened | Cause | Fix applied |
|---|---|---|---|---|---|
