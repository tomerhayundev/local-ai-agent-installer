### לבעלים

- שינוי פנימי, בלי שינוי בדף או בצ'אט: הקוד של כל יכולת נטען ממה שהמניפסט שלה מצהיר.
- התזכורות, המייל, המשימות המתוזמנות והטלפון עובדים כמו קודם.

### Technical

Expenses stage 0 (design `docs/superpowers/specs/2026-12-07-expenses-design.md`): a capability's code is loaded from its
manifest, so a new capability's tool family, part, loops, page part, AI jobs, safe checks and approval kinds with their
expiry add no name or import to generic code (its new modules still go in `NEW_MODULES` and `CLAIMED`, and a page row
of its own expiry still needs words). A manifest gains `family` (a Tools mixin `module:Class` whose classmethod
`schemas(persona)` gives its tools' schemas), `part` (`module:fn`, `fn(w)`, the part its tools use), `loops` (a task
name to a `module:function` hook, replacing the closed registry: `capabilities.LOOP_NAMES` and `main.CAPABILITY_LOOPS`
are gone, and the reminders, mail, tasks and phone loops moved into `reminders.py`, `mail_watch.py`, `scheduled.py` and
`phone_calls.py` as `loop(w)`), `page_part` (`module:fn`, `fn(w)`, drawn by the settings view `own`) and `ai_jobs` (ids
of `ai_jobs.JOBS`, shown while the capability is installed: `ai_jobs.shown(installed, declared=)`). A tool's
`safe_check` may be a hook `module:function` (fn(tools, args) -> bool) of its capability's code beside the named
`SAFE_CHECKS`, run by `_passes_safe_check` the same way (failing closed, never in a suggestion's turn). `approvals:`
takes a mapping `{kind: duration}` besides the list: `manifests.approval_ttls` reads the declared expiries below the
profile reader (`parse_duration`, `DURATION_RE` and `UNITS` moved there from `agent_profile.py`), whose `DEFAULT_TTL`
is now `BUILT_IN_TTL` and the declared kinds (the catalogue refuses a built-in or twice-declared one), and
`approvals.EXPIRY_KIND` maps a declared kind to itself, so it never falls to the shortest expiry; the install
confirmation states it as it does the others (the settings page's rows stay the built-in kinds'). Every hook's module
must be in the capability's `code:`; the checks are `capabilities/wired.py` `hook_problems`, `ref_problems` and
`family_problems` (a declared family may not define a name `Tools` or another family has, nor give schemas other than
its manifest's tools; a module that fails as it imports, or schemas that fail, refuse the capability by the error's
type), and `parts_of` and `page_parts_of` build the parts (a page part naming another capability is left out). A
capability whose declared part was not built is not ready (`wired.ready`): its tools are not available and `main.py`
starts no loop of it. `Tools.__new__` makes one cached subclass over the declared families (`declared_tools_class`),
and `Tools(parts=)` carries the parts. A family's `schemas(persona)` runs whenever `Tools` is built, even with its
capability off, so it must never fail; the class is cached by the families' refs, so a reloaded module keeps the old
one. The agent-process guards see manifest-loaded code: the lazy walk starts from every hook module too, and the
loaded-modules check also loads the catalogue. `NAMED` `("main.py", "phone")` and `("main.py", "reminders")` are gone
and `IMPORTS["main.py"]` is empty. Nothing the model or the owner sees changed: `scripts/tool_equivalence.py`
byte-equal, `scripts/compose_equivalence.py` byte-equal against main, the page snapshot `differing 0`. Tests:
`tests/test_declared_family.py` and a test capability under `tests/fixtures/declared/` added with no generic edit.

Windows and macOS: not tested yet.
