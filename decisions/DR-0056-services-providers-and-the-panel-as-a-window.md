# DR-0056 · 49GAION — Services and Providers; the panel as a window; the position at sign-in; the queue's guards

- **Date:** 2026-12-08
- **Decided by:** the governing seat (GOV) of 49GAION.
- **Source:**
  - A proposal from an `[ORG]AION` in build, generalised as a proposal from an `[ORG]AION` comes (`CONTRIBUTING.md`, item 7): what the pilot organisation's `[ORG]AION` learned between 4 and 8 December 2026 while it built its shared software, its panels and the runtime of its agents (source key `SRC-ORG-AION-IN-BUILD-2026-12-08`, `references/SOURCE-KEYS.md`). Its own texts stay in its own records; no name, value, tool or data of that organisation enters 49GAION.
  - The governing seat's words of 8 December 2026, 01:15 UTC (translated from Persian): "The 49GAION GitHub has three repositories that hold the whole philosophy. Take the achievements and the new things we have now reached in our AION, like these services, like this panel, all of them, and put them inside it, written there in its own language, and send them so that I merge them."
  - The record is prepared by the Top Management Group of the pilot `[ORG]AION`; the governing seat's merge is the decision.
- **Relation:** it adds to DR-0010 (the runtime contract, the Panel), DR-0026 (the Engine Room), DR-0029 (the Charter's shared services), DR-0048 (positions only) and DR-0053 (the event record, the Chief of Staff's grant). It supersedes nothing. No item of the Human Floor changes, and no listed type is added or removed.
- **Number:** this record takes the next free number at merge, after DR-0055.

## The proposal, generalised

Each point gives the current text, the proposed text, the reason and the evidence, and the parts and tests it affects.

1. **Services.**
   - *Current.* 49GAION names its units (the AIOC, the Pod, the Cell), its capabilities, and the Charter's three Pods of shared services (DR-0029); an external service, API or tool is not a Cell (Standard §4.4, item 7). It has no word for shared running software that many units use and that no AI fills.
   - *Proposed.* The Service, shared running software that does one function for more than one unit: code, not AI, and not a unit; one owning AIOC; no authority of its own; versioned, never grown; a contract, a fixed test, a stop and one row in a Services register (Standard §5.4, items 1 to 5; the complete definition, §16).
   - *Reason and evidence.* In build, the pilot needed shared running software for every unit at once: a runtime for its agents, a position service, a notifier, a key service, backups, a cost meter. With no kind for them, each was argued afresh as a unit, a tool or a system, and its owner, its test and its stop were left unclear. Its catalogue of 8 December 2026 names twenty-four, each with one owner: five built, six in build, six run by a stand-in, seven not started.
2. **A unit's own tools.**
   - *Current.* The blueprint template lists the tools an AIOC uses (template §8).
   - *Proposed.* Software one AIOC uses alone, off the path of the live operation, stays that AIOC's own tool; when a second unit needs it, it becomes a Service (Standard §5.4, item 6).
   - *Reason and evidence.* In build, a unit's simulators and its site builder were each first argued as a Service; they serve one unit, and are its tools.
3. **Providers.**
   - *Current.* The Engine Room is named as the hub for every AI engine and every paid external service (DR-0026); each connection to an outside system is a port (Standard §4.4, item 7).
   - *Proposed.* The Provider, an outside supplier used under a contract: never an actor of the system, never holding authority, never owning a Service; one owning AIOC with the contract and an exit plan; its risk reviewed before use; one row in a Providers register (Standard §5.4, item 7).
   - *Reason and evidence.* Dependence on suppliers is one of the gaps of AI that humans cover (the complete definition, §3). In build, the identity provider, the cloud, the code host and each engine vendor carried the whole operation, and none had an owner, an exit plan or a row of its own until the pilot named them.
4. **The runtime as a Service.**
   - *Current.* Every AIOC has its own runtime, woken from its queue, and one versioned runner performs the common duties of every AI Cell (Standard §5.1, items 6 and 8).
   - *Proposed.* The runner may be one Service for every AIOC, each AIOC's agents still woken from their own queue: an agent register, an instruction pinned by SHA-256 and never loaded when its hash differs, no credential of any outside system, notes open to the position, shadow first (Standard §5.4, item 8; the Operating Protocol, its section on Services at work).
   - *Reason and evidence.* The pilot runs one runtime for every unit's agents, in shadow; its release of 7 December 2026 passes 11 of its 22 acceptance tests on its main line, fails none, and reads the rest `NOT_RUN`.
5. **The panel as a window.**
   - *Current.* The Panel is the unit's interface, written in code; the stop door, signature prompts and the accountability path are served at the gateway, and the Panel only links to them (Standard §5.1, item 2; §6.1, item 6).
   - *Proposed.* The panel writes no register; it calls no model and keeps no copy of a Chief of Staff's instruction, memory or history (one Chief of Staff, many windows); units that work on the same product may share one panel, each in a workspace of its own; a member enters only by position, from the one sign-in; every figure shows its source and the time it was read (Standard §5.1, item 10; the complete definition, §17, item 5).
   - *Reason and evidence.* On 5 December 2026 the pilot replaced its earlier rule that every unit builds its own panel: the work of seven units on its product now sits in one shared panel, each unit in its own workspace, and a missing screen goes as a request to that panel's owner. Its Chiefs of Staff are reached from several panels, and it keeps their instruction, memory and history once, in the runtime, so that no window holds a copy of its own.
6. **The position at sign-in.**
   - *Current.* The tool gateway verifies, at sign-in and at signing, the credential the organisation's mechanism issued for the position (Standard §1.1, item 9); a new credential is an event (§4.4, item 21).
   - *Proposed.* The organisation's mechanism may be run as a Service on the human half of the Top Management Group, outside every AI and outside the records of the system, which turns each assignment and revocation into an append-only event of its own record and puts in force or withdraws the position's credential at once, closing open sessions (Standard §5.4, item 9).
   - *Reason and evidence.* The pilot's position service, first released on 7 December 2026, gives and takes back positions this way; its applications read only the position from the signed sign-in and stay shut without one.
7. **The queue's guards and one priority order.**
   - *Current.* A Work Item carries its bounce count, chain depth and waiting times (Protocol §4); the routing table maps kinds of work to units (Protocol §6).
   - *Proposed.* Optional guards on a Work Item (a time to live, a cap on sub-items, a budget and an idempotency key); an item that matches no route waits as a decision of `[ORG]HOAC-TM`; one priority order between units, applied by code from an item's kind and structured flags, never from its text (Protocol §4.1 and §6, and its section on Services at work; `spec/schemas/work-item.schema.json`).
   - *Reason and evidence.* The pilot's rules of the road (4 December 2026) carry these guards on every hand-off, and its fixed priority between units decides which unit's work goes first when two compete.
8. **A catalogue of Services.**
   - *Proposed.* A method catalogue of the Library: the Services an `[ORG]AION` commonly needs, by role, with the owner each usually has and which of them are the core's (Protocol, `library/services-catalogue/README.md`).
   - *Reason and evidence.* The pilot's list of twenty-four, generalised by role; no tool and no value of the pilot is in it.

**Not taken, and why.** The pilot's three supervision modes are three levels of the delegation ladder and of the Chief of Staff's grant already in force (Standard §5.2; DR-0010, DR-0053). Its exchange is the shared queue (Protocol §4; §23, item 5). Its codes for Services are its own: in 49GAION nothing else gets a code (Naming Standard R4), and a Service takes a plain name. Its priority classes, its units and its Providers are its own.

**Parts and tests affected.** The complete definition §16 and §17; the Standard §5.1, item 10, §5.4 and the glossary; the Operating Protocol §4.1 and §6 and a new section on Services at work, the Work Item schema and the Library register's method catalogues (`49g-holding/49GAION-protocol`); the AIOC definition (a new section on what an AIOC works with), the standard capability Panel and the blueprint template §8 (`49g-holding/49GAION-aioc`). The cold read of the complete definition has not been run on this text and reads `NOT_RUN`; TEST-CHARTER v1 has no case yet for the Services register.

## Decision

1. **Services.** 49GAION recognises the Service: shared running software that does one function for more than one unit; code, not AI; not a unit; one owning AIOC; no authority of its own; every act it carries recorded under the part that called it; versioned, never grown; a plain name and no code; a contract, a fixed test, a stop, staging and production apart, and one row in the Services register (Standard §5.4, items 1 to 5).
2. **A unit's own tools** stay that unit's, and become a Service when a second unit needs them (Standard §5.4, item 6).
3. **Providers.** An outside supplier used under a contract is a Provider: never an actor, never holding authority, never owning a Service; held by one owning AIOC with an exit plan, reviewed for risk before use, and kept in a Providers register (Standard §5.4, item 7).
4. **The runtime** may be one Service for every AIOC, under the rules of Standard §5.4, item 8, and the Operating Protocol's section on Services at work.
5. **The panel is a window** (Standard §5.1, item 10).
6. **The position service** may run the organisation's own mechanism for its human side, outside every AI and outside the records of the system (Standard §5.4, item 9).
7. **The queue's guards and one priority order** are written into the Operating Protocol (§4.1 and §6, and its section on Services at work).
8. **The catalogue of Services** enters the Library as a method catalogue, `draft`.
9. **Not yet in a release.** These changes are on `main` and in force, unreleased since `v2.2.1`; the next release brings the master definition (`49GAION.md`) and The 49GAION Guide into line and runs the cold read again.

Powered by 49GAION
