# Privacy and security

Accessibility permits Caddie to inspect visible UI content and act in other
apps. Enable it on a controlled device, keep intervention controls available,
and begin with reversible tasks.

## Data leaving the phone

Normal-mode model requests include the task and accumulated conversation,
including tool results and UI observations. Password-field text and content
descriptions identified by Android are redacted, but other visible content can
reach the configured model endpoint. Invoked remote MCP tools receive their
arguments; returned results can enter subsequent model requests.

Use trusted endpoints and network protection, and assess their logging and
retention policies. Self-hosting does not by itself establish general privacy.
Release builds forbid cleartext model connections; debug builds allow local
HTTP development. Do not paste bearer tokens or personal screen content into
public reports.

## Local persistence and memory

Runtime and study records are stored in app-private databases. Backup and device
transfer are disabled for these records. Selected sensitive envelopes and saved
gateway credentials use Keystore-backed encryption.

Personal memory is a bounded encrypted reference corpus, distinct from run
history. It can be edited and cleared by its owner. Automatic proposals pass
deterministic admission rules; pending proposals are excluded from retrieval.
Retrieved active notes can still be sent to the model as reference context.
Memory never authorizes an action or bypasses confirmation.

## Study portal

The native deployment has no moderator PIN and relies on restricted network
access. Limit the phone's portal port 8787 to the study phone and investigator
through Tailscale ACLs. A reachable peer can otherwise gain investigator access.
Research, consent, and course-bonus exports are separate; retain that separation
when storing or transferring them.

Confirmation policy uses tool and UI evidence but cannot infer every consequence
from a label. Automated tests establish specific boundaries, not that arbitrary
model output is safe.

See [Privacy and security](https://github.com/cruv3/caddie/blob/main/docs/privacy-security.md)
and [Personal memory](https://github.com/cruv3/caddie/blob/main/docs/personal-memory.md).
