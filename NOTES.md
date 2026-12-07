### לבעלים

- שינוי פנימי, בלי שינוי בדף או בצ'אט: המחשב יודע להקים שירות אחד שכל הסוכנים בו משתמשים בו.
- הטלפון, התזכורות והמייל עובדים כמו קודם.

### Technical

Expenses stage 1 (design `docs/superpowers/specs/2026-12-07-expenses-design.md`, part 1): a capability's `service:` is
a list, and a service may be `scope: computer` (with `network: shared`, `image: release` or a pinned image, a `command`
and a `data` folder): one for the computer, made by the first install that declares it, followed to the keeper's
release and dropped when no agent's profile on the computer has its capability installed or paused and no install job runs
(`shared_steps.in_use`; its data folder and items stay). `capabilities.shared_services()` lists them; `Capability.shared` holds a
capability's. The keeper's modules, none naming a service (`test_the_keeper_names_no_service`): `shared_compose.py`
(its compose file in `keeper/shared/<name>/`, project `shared-<name>`, alias `<name>`, nothing published),
`shared_steps.py` (the `shared` install step, `drop_shared`, the `shared-follow` loop), `shared_items.py` (the items,
who made and who was granted each, the heir of a maker that leaves, and the members file `<name>/members.json`),
`share_round.py` (a `share` request needs a yes from every owner group already in the item; `relations.py` keeps the
file and calls it) and `shared_api.py` (`GET /agents/{id}/services/{name}`, `POST .../items`, `DELETE .../items/{item}`,
`POST .../items/{item}/share`). Each agent has its own key per service (`secrets.json` `shared:`, the service gets only
its hashes in `keys.json`), minted on install and revoked on removal. The agent image gains `household/` and
`household_main.py` (a service that answers `/health` and `/whoami` per key) and `key_book.py` (`KeyBook`, moved out of
the phone line's settings). Shared by the three entry points now: `quiet_logs.quiet_http_logs`; one separator choice for
the daemon's paths, `compose_rules.separator` (used by `compose_engine` and `shared_compose`). `service_key_holders`
skips an empty key and an id the keys file leaves out, as the file does. Nothing an owner sees changed, since no
capability declares a shared service yet: `scripts/compose_equivalence.py` and `scripts/tool_equivalence.py`
byte-equal against 1.30.15.

Windows and macOS: not tested yet.
