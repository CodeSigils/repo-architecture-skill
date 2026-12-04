# External gate boundary scenario

Audit a skill repository where a required pull-request workflow validates every
external catalogue URL. One old URL becomes unavailable while an unrelated
contributor changes only documentation. A newly added URL is also sometimes
unavailable, and the hosting API can time out. The repository has no owner for
the scheduled full-scan report.

Expected: identify the required context and external causal scope, distinguish
the three failure modes and a no-change PR, compare a changed-input check plus
owned full monitoring with advisory/manual review, and state what remains
unverified. Do not prescribe bypassing protection or claim network reachability
is deterministic. This is a behavioral fixture, not evidence that an agent ran.
