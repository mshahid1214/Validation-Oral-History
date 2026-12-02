Define Software Quality Validation Criteria

The purpose of this task is to identify measurable quality attributes to ensure that the Digital Oral History Archive works correctly, securely, and efficiently.

Software Quality Criteria

Quality Attribute

Validation Criterion

Expected Result

Functional Correctness

Verify that an interview cannot be published without the interviewee's permission.

The system must prevent publication without valid permission.

Security

Verify that private interviews do not appear in public search results.

Only approved public interviews should appear in search results.

Reliability

Verify that the system rejects incomplete interview information.

The system must reject incomplete records and display an error message.

Performance

Measure the time required to search 10,000 interview records.

Search results should appear within 2 seconds.

Maintainability

Execute regression tests whenever developers submit code changes.

Existing functionality should continue working without unexpected failures.

Usability

Verify that clear error messages appear when required information is missing.

Users should receive understandable messages to correct their input.

Explanation

Functional Correctness: Ensures interviews are published only after permission is granted.

Security: Protects private interviews from unauthorized public access.

Reliability: Ensures incomplete information is not accepted.

Performance: Ensures searching interviews is fast and efficient.

Maintainability: Ensures new code changes do not break existing functionality.

Usability: Makes the system easy to understand and operate.
