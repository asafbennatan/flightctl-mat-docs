---
status: proposed
---

# Manual Enrollment Request rejection with explicit administrator override

Rejection applies only to pending Enrollment Requests and affects neither their
enrollment certificate nor other requests or enrolled devices. It is distinct
from enrollment-certificate revocation (ADR 0004) and from device eviction.

Manual decisions carry the authenticated actor and server time. Approval uses
the service-generated “Manually approved” reason. Rejection accepts an optional
caller-supplied reason, recorded in `status.rejection.reason`, and defaults to
“Manually rejected” when it is omitted or blank; revocation denial retains its
separate service-generated reason. Callers cannot forge the actor or time.

A manually rejected request can later be explicitly approved by an
administrator, subject to credential validity and revocation checks. Agent
updates, policy changes, and automatic approval cannot clear rejection. A
terminal rejection was rejected because an administrator needs to correct a
mistake; automatic reopening was rejected because it would override the human
decision.

Denial caused by enrollment-credential revocation is different from manual
rejection: it is final for the affected request. The revocation consequence
worker sets the `Denied` condition, and a later approval returns a conflict.
Recovery requires deleting the Enrollment Request and enrolling again with a
credential that has not been revoked. The explicit-approval override applies
only to manual rejection.

For concurrent approval and rejection, the first committed decision wins and
the competitor receives a conflict. A committed rejection prevents stale
automatic approval, while a committed approval makes rejection invalid because
the request is no longer pending. Explicit later manual override is a new
decision, not successful completion of a stale competing operation.

Rejection survives agent restarts, repeated submissions, and updates to the
existing request. Deletion of a rejected request is allowed when no Device
exists; it is refused while an enrolled Device still exists. Recovery can
instead use explicit administrator approval of the existing rejected request.

A device in the field must discover later administrator approval and complete
enrollment without an operator restarting it. It continues periodic status
checks within the enrollment flow using the existing configurable backoff
settings plus jitter, rather than exiting and resubmitting on rejection.
Polling or process restarts never clear the rejection. Detecting explicit
administrator approval resumes enrollment automatically.

Manual rejection and explicit approval of a rejected request use the existing
enrollment-approval permission. No separate rejection or override permission
is introduced. Repeating the same decision returns the existing result without
changing its original actor or timestamp; concurrent opposite decisions still
follow the first-committed-decision rule.

Explicit approval changes the current outcome without erasing the earlier
manual rejection. Users can inspect the original rejection reason, actor, and
time alongside the later approval and its own attribution. Retrying a decision
does not rewrite this history.
