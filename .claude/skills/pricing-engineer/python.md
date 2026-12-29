# Python architecture and code health

Start with a representative real input. Trace the public entry point, function that owns the decision, data being passed and observable output. Make a small table of current owner, proposed change, callers and proof. Keep the repository's actual module boundaries unless there is evidence for moving them.

- Parse at the boundary. Pass typed domain values to business logic. Use existing value objects and enums. Keep missing, invalid, conflicting and unknown states separate. Avoid coercing all of them into False or zero.
- Keep the decision function independent of network, storage and clock where possible. Keep policy settings separate from normalized evidence. Use one authoritative definition per rule. Choose functions for simple transformations and add interfaces where substitution is needed.
- Align annotations with the configured Python version. Use precise exceptions with context. Avoid untyped escape hatches, hidden global state, import-time I/O, blocking calls in async paths and broad suppression of errors.
- Check whether stored evidence remains valid after a parser or policy change. Verify provenance, compatibility, ordering and complete row coverage before reuse. Prevent mixing runs. Handle partial publication and stale optional outputs explicitly.
- For integration changes check validated settings, secret handling, failure visibility, timeouts and bounded retries. Plan migration, compatibility, recovery and rollback for state changes. Use isolated resources for validation.
- Compare old and new outputs on identical frozen inputs. Classify every difference as expected, unexplained or a regression. Include false matches and missed matches. Measure the affected path if performance is a concern.

## Example design probe

Compare "9149WB 9 Cu Ft Chrome" and "9149WB Chrome 9 Cu Ft" as two title forms under the same surrounding evidence. Trace how the model, measurement and series are extracted. Check whether the specification requires the same classification. Change one field at a time, introduce a conflicting capacity and test an unseen model. Do not hardcode the example or assign a tier without the approved contract.
