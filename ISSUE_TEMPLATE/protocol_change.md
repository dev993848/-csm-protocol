---
name: 📡 Protocol Change (RFC)
about: Propose a formal change to the CSMP specification
title: '[RFC] '
labels: ['rfc', 'triage']
assignees: ''
---

> **Note:** This template is for starting an RFC discussion. For smaller changes,
> use the Feature Request template instead.

## RFC Metadata
- **RFC Number:** (leave blank, will be assigned)
- **Author(s):** @your-username
- **Status:** Draft
- **Target Version:** [e.g., 1.1, 2.0]

## Summary
One paragraph explaining the proposed change.

## Motivation
Why is this change necessary? What problems does it solve that the current
protocol cannot?

## Detailed Design

### Specification Changes
Describe exactly what would change in the protocol specification. Include:
- New/Modified container fields
- New message types
- Cryptographic considerations
- Backward compatibility strategy

### Example
Provide a concrete example of before/after.

```json
// Before (current spec)
{
  "field": "value"
}

// After (proposed)
{
  "field": "value",
  "new_field": "new_value"
}
```

### Binary Format Changes
If the binary format changes, show the new layout:
+----------------+----------------+
| New Field (X)  | Existing Field |
+----------------+----------------+

### Security Considerations
Does this introduce new attack vectors?
How does it affect metadata privacy?

Does it require new cryptographic assumptions?

### Performance Impact
Additional bytes per message
Additional CPU/memory requirements
DHT/network overhead

### Alternatives Considered
What other approaches were considered? Why is this the best option?

### Implementation Plan
(Optional) If you plan to implement this in reference libraries.

### Open Questions
List any unresolved questions for community discussion.

### References
Related issues: #XXX
Prior art in other protocols
Academic papers or standards

### Checklist
I have read the RFC process in CONTRIBUTING.md
I have discussed this informally with the community (Discussions/Matrix)
I am willing to iterate on this design based on feedback
