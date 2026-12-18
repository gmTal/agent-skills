## 2. Repository context and requirements

Before reviewing the implementation:

- Read applicable AGENTS.md, CLAUDE.md, repository instructions, design documentation, SOPs, and coding conventions.
- Understand the original task, acceptance criteria, and intended behaviour.
- Identify explicit requirements, implicit requirements, assumptions, and non-goals.
- Inspect comparable existing implementations.
- Identify which behaviours are intentionally different from existing campaigns.
- Review previous reviewer findings and their fixes.
- Inspect relevant unchanged code, callers, dependencies, and downstream consumers.
- Identify shared engine changes and their potential impact on unrelated campaigns.
- Verify that the PR description accurately reflects the final implementation.
- Identify unrelated or unnecessary changes.

Do not treat the PR description as proof that the implementation behaves as described.

## 3. Production execution flow

Trace actual production execution paths from the entry point to completion.

Verify:

- Function call order.
- State transitions.
- Initialization and cleanup.
- Resource acquisition and release.
- Recording lifecycle.
- Camera and observation initialization.
- First observation generation.
- Prompt publication.
- Operator interaction boundaries.
- Error propagation.
- Cancellation and recovery.
- Retry behaviour.
- Counter updates.
- Metadata generation.
- Finalization and persistence.

Pay particular attention to operations that occur before the operator sees a prompt.

Verify the exact ordering of:

- Parking.
- Scene preparation.
- Operator hold.
- Hold release.
- Randomized start offset.
- Recorder initialization.
- First observation.
- Prompt display.
- Teleoperation.
- Recording finalization.

Ensure that actions intended to occur outside a recording actually occur outside the recording.

Do not assume that pausing an active recording removes observations that were already captured.

## 4. Adversarial edge-case analysis

For every new condition, loop, filter, grouping operation, state transition, configuration parameter, and retry mechanism, investigate:

- Empty input.
- Missing input.
- Single-element input.
- Minimum and maximum valid values.
- Boundary values.
- Invalid values.
- Duplicate values.
- Conflicting values.
- Unexpected input types.
- First iteration.
- Intermediate iteration.
- Last iteration.
- Repeated execution.
- Changed input order.
- Partial completion.
- Interrupted execution.
- Failure halfway through an operation.
- Multiple consecutive failures.
- Disabled features.
- Default configurations.
- Explicit configuration overrides.

Construct minimal counterexamples that could invalidate the implementation.

Do not limit the review to cases already covered by existing tests.

## 5. Configuration validation and invariants

Inspect configuration schemas, parsers, defaults, validators, CLI overrides, and runtime assumptions.

Verify:

- Required parameters are explicitly present when necessary.
- Optional parameters have correct defaults.
- Opt-in features are disabled by default unless intentionally specified otherwise.
- Invalid types and unsupported values are rejected.
- Empty collections are rejected where they would invalidate execution.
- Missing, null, boolean, numeric, and string values are handled correctly.
- Mutually incompatible options cannot be enabled together.
- Unsupported named resources and configuration modes are rejected.
- Configuration validation occurs before execution.
- Relationships between configuration parameters are enforced.
- Runtime overrides cannot bypass important validation.

Check mathematical and structural invariants, including:

- Item counts.
- Cycle counts.
- Round counts.
- Reset intervals.
- Divisibility requirements.
- Least common multiple requirements.
- Sampling balance.
- Expected episode counts.
- Expected chain lengths.
- Relationships between item lists and reset intervals.

Where applicable, verify constraints such as `reset_every == len(items)` rather than assuming that individual parameter validation is sufficient.

When comparing configurations, explicitly distinguish intended differences from accidental differences.

Test representative small, large, odd, even, and boundary configurations.

## 6. Robotics and teleoperation semantics

Where applicable, independently verify:

- First, intermediate, and final episodes.
- SUCCESS.
- RESET.
- SKIP.
- TIMEOUT.
- Abort and cancellation.
- Repeated retakes.
- Operator hold behaviour.
- Scene restoration.
- Robot pose transitions.
- Gripper behaviour.
- Trigger release and re-arming.
- Recording start and stop boundaries.
- Sampled values.
- Randomized offsets.
- Arm selection.
- Camera requirements.
- Robot-specific capabilities.
- Robot-specific configuration compatibility.

Distinguish HOME, START, parked poses, randomized start poses, and the current teleoperation pose.

Do not treat these terms as interchangeable.

Verify that successful execution does not introduce unintended parking, holds, resets, or repositioning.

Verify that recovery behaviour is correct for every relevant episode position and termination reason.

Check whether scene restoration requires a different procedure for different episodes.

Identify behaviour that requires physical rig validation and cannot be established through source inspection or simulated tests.

## 7. Coordinate frames, operator controls, and sampling

Verify:

- Robot coordinate frame.
- Operator coordinate frame.
- Camera perspective.
- Left/right direction semantics.
- Hand mapping.
- `inverse_hands`.
- CLI overrides affecting hand mapping.
- Direction hints.
- Operator-facing arrows.
- Controller gestures.
- Keyboard alternatives.

Trace the actual gesture-handling code.

Do not infer controller behaviour from console messages or README instructions.

Ensure operator-facing instructions describe the correct controller, direction, gesture, and keyboard key.

For randomized or balanced sampling:

- Verify the intended distribution.
- Verify deterministic behaviour under fixed seeds.
- Test multiple seeds.
- Test different round and cycle counts.
- Check for ordering bias.
- Check first and final rounds.
- Verify that retries preserve or redraw sampled values exactly as required.
- Verify that retries do not accidentally alter sampling balance.

Where relevant, check at least 100 deterministic seeds.

## 8. State, retries, counters, and chain metadata

Independently verify:

- Attempt counters.
- Completed-cycle counters.
- Episode counters.
- Round counters.
- Progress reporting.
- Retry limits.
- Cycle advancement.
- Chain identity.
- Episode identity.
- Part numbering.
- Recording paths.
- Metadata timestamps.
- Preservation of previously successful episodes.

For every retry mechanism, determine:

- What state is preserved?
- What state is reset?
- What state is regenerated?
- Which counters advance?
- Which counters remain unchanged?
- Which identifiers remain unchanged?
- Which identifiers must be newly generated?
- Whether the current episode or the entire cycle is repeated.

Explicitly inspect differences between retrying the first episode and retrying intermediate or final episodes.

Do not assume that all parts of a chain follow identical identity rules.

Verify that documentation accurately describes exceptions involving `chain.first`, `chain.part`, episode IDs, and cycle identity.

Ensure that unsuccessful attempts cannot incorrectly advance completed-cycle progress.

Ensure every recorded attempt has the required unique identifiers and recording paths.

## 9. Data integrity and downstream consumers

Inspect all relevant producers, consumers, converters, samplers, validators, and metadata transformations.

Investigate:

- Duplicate records.
- Identical duplicate sidecars.
- Conflicting copies of the same episode.
- Missing metadata.
- Missing recordings.
- Missing MCAP files.
- Logical deletion.
- Manual QC.
- Automated QC.
- Conflicting eligibility states.
- Stale copies.
- Competing successful attempts.
- Successful retakes with different IDs.
- Invalid chain prefixes.
- Empty chains.
- Incomplete chains.
- Missing first episodes.
- Unexpected chain lengths.
- Repeated part numbers.
- Deterministic selection.
- Storage listing order.
- Incorrect accounting and statistics.

Verify the ordering of grouping, reconciliation, validation, filtering, deduplication, selection, and aggregation.

Specifically investigate whether filtering records before reconciling copies can hide conflicting metadata.

Where applicable:

- Group copies by their logical identity before determining eligibility.
- When reconciling duplicates, check consistency across every field that determines identity, eligibility, placement, ownership, grouping, or downstream interpretation. Extend validation beyond the fields implicated in the original defect.
- Ensure stale eligible copies cannot bypass logical deletion or QC exclusion.
- Distinguish identical copies from distinct attempts.
- Preserve independently valid retakes with different episode IDs.
- Prefer complete valid records over incomplete duplicates where consistent with the data contract.
- Ensure missing recordings do not cause unexpected exceptions.
- Ensure empty usable chains do not enter sampling pools.
- Ensure exclusion accounting matches actual selection results.
- Verify that results do not depend on storage listing order.

Test conflicting copies across different groups and positions. Test pairs in both input orders and three or more copies in all relevant input permutations.

Verify global uniqueness across the entire final output. Even when each group is internally unique, assert that conflicting group assignments, positions, identifiers, or metadata cannot cause the same logical entity to appear more than once.

Verify compatibility with downstream converters, segmentation tools, QC tools, viewers, analytics, and data pipelines.

Identify external SQL, Data Platform logic, and other consumers that cannot be inspected from the repository.

Do not claim compatibility with external consumers without evidence.

## 10. Backward compatibility and shared engine changes

Verify that:

- Existing campaigns retain their intended behaviour.
- Default configuration remains compatible.
- Opt-in features do not affect campaigns that have not enabled them.
- Shared engine changes do not introduce unintended behaviour.
- Existing CLI commands remain valid.
- Existing metadata remains readable.
- Existing consumers can process new data.
- Existing configuration files remain valid.
- Changes do not create circular imports.
- Shared constants and mechanisms are reused appropriately.
- Resource cleanup and recovery remain consistent.

Inspect callers and consumers outside the modified files.

When a shared function changes, identify all relevant call sites.

Check whether a fix requires corresponding updates in unrelated documentation or tests that depend on the changed behaviour.

Avoid recommending unnecessary architectural changes when a smaller compatible fix is sufficient.

## 11. Documentation and operational consistency

Compare every changed behavioural statement against the actual implementation.

Review:

- README instructions.
- Design documentation.
- SOPs.
- PR title and description.
- Console messages.
- Comments.
- Docstrings.
- YAML comments.
- Configuration descriptions.
- CLI examples.
- Operator instructions.
- Setup instructions.
- Deployment instructions.

Pay particular attention to absolute statements containing:

- Always.
- Never.
- Every.
- Same.
- Unchanged.
- Only.
- All.

Search for exceptions that make these statements inaccurate.

Verify:

- Commands use real supported CLI arguments.
- Configuration examples are valid.
- Operator instructions match actual controller handling.
- Robot pose terminology matches the engine.
- Descriptions distinguish cycles from episodes.
- Retry descriptions distinguish first-part retries from later-part retries.
- PR descriptions reflect actual configuration values.
- Documentation does not describe outdated behaviour.
- Related documents remain consistent after shared behaviour changes.

Treat documentation inaccuracies that could cause incorrect operation or incorrect data interpretation as actionable findings.

## 12. Deployment and integration prerequisites

Determine whether the PR depends on:

- Changes in another PR.
- Unmerged branches.
- A newer stable version.
- Robot-specific support.
- Hardware configuration.
- Firmware.
- External services.
- Database or SQL changes.
- Data Platform compatibility.
- Dependency versions.
- Credentials or environment configuration.
- Physical rig validation.

Verify that required dependencies are actually available in the intended deployment environment.

Distinguish:

- Ready for code review.
- Ready for merge.
- Ready for deployment.
- Ready for production data collection.

Do not assume that a successful merge means the feature is ready for production.

Identify prerequisites that must be completed before advancing stable or beginning collection.

## 13. Test quality and execution

Inspect existing and new tests.

Verify that tests:

- Exercise actual production code.
- Assert meaningful behaviour.
- Cover positive and negative scenarios.
- Cover first, intermediate, and final states.
- Cover relevant termination reasons.
- Cover repeated operations.
- Cover default and disabled configurations.
- Cover invalid configurations.
- Cover missing, duplicate, and conflicting data.
- Cover different input orders.
- Cover relevant parameter combinations.
- Cover backward compatibility.

Detect tests that:

- Reimplement the intended production behaviour instead of invoking it.
- Manually reproduce an expected call order without testing the actual orchestration.
- Pass regardless of whether the production implementation is correct.
- Assert implementation details without verifying the intended outcome.
- Are redundant or provide no meaningful additional coverage.

For every suspected defect, construct a minimal reproduction where possible.

For regression tests, verify that they fail against the defective implementation and pass against the corrected implementation.

Run all relevant available tests.

Run repository-required checks, syntax checks, lint, type checks, configuration validation, and whitespace checks where applicable.

Inspect actual CI workflows and determine which tests they execute.

Do not assume that green GitHub workflows prove that every relevant test was executed.

Clearly distinguish:

- Tests actually executed and passed.
- Tests actually executed and failed.
- Tests written but not executed.
- Behaviour verified only by source inspection.
- Behaviour requiring physical or external validation.

Never report an unexecuted test as passed.

