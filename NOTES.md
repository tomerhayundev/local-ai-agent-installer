### לבעלים

- שינוי פנימי, בלי שינוי בדף או בצ'אט: נוסף למחשב ספר החשבונות של משק הבית, ואף יכולת עוד לא משתמשת בו.
- הטלפון, התזכורות והמייל עובדים כמו קודם.

### Technical

Expenses stage 2 (design `docs/superpowers/specs/2026-12-07-expenses-design.md`, part 2): the household service's
built-in ledger, in `app/household/`. A book is one file, `books/<book>.db` (budgets, yearly items, months, entries and
their postings, history, request ids, vectors, the text index), in integer agorot (`typeof` checks on every money
column). Modules: `base.py` (`Who`, `Refused` as a reason code and a status, the limits, `split`), `store.py` (the store
interface: money moves only as postings; `STORES`), `builtin.py`, `schema.py`, `books.py` (the one write path: a lock per
book, `BEGIN IMMEDIATE`, the request id checked first, answer kept in the same transaction), `settings.py` (start,
budgets, yearly items), `entries.py` (refunds, installments, yearly plans, edit, remove), `months.py` (close with carry,
offset or wipe, open in order, the pool, `seen` on a card), `filters.py`, `reads.py` (summary, query, events, history,
the invariant), `search.py` (FTS5 trigram text, vectors by model name), `members.py` (the members file is the authority),
`bodies.py`, `routes.py` and `backups.py`. Routes: `/books/{book}` (start, summary), `budgets`, `yearly`, `entries`,
`close`, `open`, `moves`, `query`, `search`, `events`, `history`, `vectors`. Every write carries an `Idempotency-Key`,
which is its agent's own (the same id from another agent is refused, `request_reused`). Bodies are capped (64 KiB,
vectors 16 MiB); an unknown path is `no_such_route`, a wrong method `bad_method`. Each book is copied every night
(`backups.py` with the new `sqlite_copy.py`, which `backup.py` now uses too): one copy per UTC day in
`<DATA_DIR>/backups`, 14 kept; a day's copy that is not whole (a hard kill mid-copy) is made again at the next look.
`keeper/api.py` reads the bearer through `key_book.bearer`. Nothing an owner sees changed, since no capability declares
the service yet: `scripts/compose_equivalence.py` and `scripts/tool_equivalence.py` byte-equal against 1.30.16.

Windows and macOS: not tested yet.
