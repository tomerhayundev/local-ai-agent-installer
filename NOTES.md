### לבעלים

- כמה הוצאות שמחכות ל-✅ יחד: אפשר לאשר כל אחת מהן, לא רק את האחרונה.
- הוצאה שנכתבת במילה נוספת של תקציב ("שופרסל 120") נרשמת מיד, כמו בשם שלו.
- אחרי שאלה על היתרות, הוצאה פשוטה עדיין נרשמת מיד.
- בהעברת כסף רואים גם מה יהיה אחריה, כולל פנוי שיורד מתחת לאפס.

### Technical

Fixes from the live test of the expenses capability on a house agent (1.30.18). An expense card (`expenses_entry`) no
longer voids the others (`Draft.replaces` False); the very same write drafted again voids its older card. A plain
message that names a budget by one of its extra words records at once. The read tools `expense_report` and
`search_expenses` are no longer `outside` by their facts: their code marks the turn and the history only when what
they showed is another agent's words (`tools.shown_outside`, a turn's mark the history keeps; the household summary
and entry listings name every agent that ever changed a budget, yearly item or entry: `changers`). A removal says
what the service removed (its answer carries the entry's words, amount and what stays in closed months). The move
card shows the balance and the pool after the move.

Windows and macOS: not tested yet.
