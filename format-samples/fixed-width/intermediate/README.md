# Records that make sense

Fixed width · intermediate · Ixim Catalog format sample (data in Spanish, `es_MX`).

The payroll system checks that the salary is within its job's range and that there is no termination date if the employee is active. With random data the system rejects the whole batch.

- Job title → department, salary and grade.
- Status → termination date: only when “Terminated”; otherwise the field is blank.
- The termination always comes after the hire date.

Open `records-that-make-sense.fixed-width.iximx` in Ixim 2027.1.0 and generate to get `data/` again. Details and checksums: `metadata.json`.
