# Contributor guidance

For observable behavior changes, use the advisory [capability specification](docs/capability-specification.md):
propose the spec delta and positive/negative examples before changing behavior, then verify the
change and synchronize affected docs and runbooks in the same PR. Record affected owners and
contract versions, checks, and known gaps. If a change is internal-only, explain why it has no
observable effect and record relevant checks. These prompts do not add CI gates or replace existing
repository checks.
