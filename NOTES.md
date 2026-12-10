### לבעלים

- יכולת חדשה, כבויה כברירת מחדל: הוצאות הבית, רשימה משותפת לכל הבית שהסוכן רושם, בודק ומסכם.
- בדף של הסוכן מתחילים רשימה או מבקשים להצטרף לרשימה של בית אחר, וקובעים תקציבים ופריטים שנתיים.
- הוצאה פשוטה אחת ("סופר 20") נרשמת מיד; שינוי, הסרה, סגירת חודש ופתיחתו מחכים ל-✅.
- אפשר לחפש ברשומות גם במילים אחרות מאלה שנרשמו.
- בקשה של בעלים אחר להצטרף לרשימה מגיעה אליך בצ'אט ובדף הסוכנים, ושם עונים עליה.

### Technical

Expenses stages 3 and 4 (design `docs/superpowers/specs/2026-12-07-expenses-design.md`, parts 3, 3b and 4), released
together because stage 3 alone answers `no_book` to everything. Stage 3, the capability `expenses` (off by default;
`capabilities/expenses/`): the tool family `tools/expenses/` (a package of mixins: `record_expense`, `change_expense`,
`remove_expense`, `close_month`, `open_month`, `move_money`, `expense_report`, `search_expenses`; `said.py` reads what the
owner said, one way only), its part `expenses.py` with `household_client.py`, the words `words/expenses.py` (every number
an owner reads is written by code from the service's answer; every non-200 answer is one line of `REASONS`), and the
notices loop `expenses_notices.py` (others' changes to personal budgets offered through `ProactiveLedger.offer`; a
change tells each group once). Three approval kinds with their own expiry: `expenses_entry` (1h), `expenses_month`
(24h, close and open) and `expenses_move` (24h, so a move never voids an open close card). `record_expense` runs at
once only for a plain one-expense message (one budget, one number, none of `NOT_PLAIN_WORDS`, one such record a
turn); change, remove, close, open and move always wait for ✅ on a card that shows the old and new values. A tool's
read and write are bounded (`DRAFT_LIMIT`, `WRITE_LIMIT`) under its manifest timeout, so a failure after a write that
may have landed answers "unsure", never "try again"; a turn that read outside text always gets a card. The embed and
rerank jobs serve the search (`ai_jobs.py`; the service's text first, then the agent's own vectors and rerank, with a
cosine floor and a relative cut), `eval/` gains the expenses cases and the search harness (the search sum is right in
17 of 24 questions with both jobs, 14 with none). Stage 4, the page: a keeper route `GET /agents/{id}/services/{name}/listing`
(every item with a member, the caller's first; another group's item shows names only, never a group key or a book's
content; the owner group's open round and its asker; whether a new ask would be `too_soon`), a cool-down after a no or
a withdrawal (`SHARE_COOLDOWN`, the request's lifetime), one open round per owner group (a group-mate's ask for the
item is refused while one is open), a withdraw by any row of the round, and one way to tell: `Relations.answer` is
async and tells through `Switch.tell` (`tell_now` is removed), so the asker's chat hears how the round ended. The
join card is the `share` row of `agents_view`, drawn on the agents page and in the chat. The page part `pages/expenses/`
(`page_part:`, drawn by the view `own`): start the book on the current or the next month, ask to join a household
listed by its owners' names, withdraw, leave when the keeper says the agent can, budgets and yearly items added,
changed and retired by whoever may (a shared budget by any member, a personal one by its owner group, another group's
read-only); the agent never starts a book itself (`Household.book` finds one, never makes one), `start_book` refuses
`joining` and `group_in_book` (a group-mate's book is joined at once, never doubled). `words/chat.py` was split:
the chat's words about other agents and the keeper are `words/link.py`. The keeper's protocol is 9 (an agent with the
shared routes needs it). The household book's schema is `user_version` 2 (no book existed before this release, so
nothing is migrated). A boolean capability field now reads `off` and an empty value as false (the generic relaxation:
an older profile's `expenses: off` is off). `scripts/compose_equivalence.py` is byte-equal against 1.30.17, and
`scripts/tool_equivalence.py` differs only by the expenses tools where the capability is on.

Windows and macOS: not tested yet.
