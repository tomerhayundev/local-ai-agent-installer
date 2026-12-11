### לבעלים

- תשובה קצרה לשאלה של הסוכן על הוצאות ("את זו של 160") מגיעה לשינוי או למחיקה של ההוצאה.
- הסוכן כבר לא עונה שהוא לא יכול למחוק הוצאה כשעונים לו בקצרה.

### Technical

A topic may carry over (`carries_over: true`, `capabilities/tool_facts.Topic`): a message that names no topic, right
after a turn that topic was in (the owner's previous words named it, or that turn called one of its tools:
`routing.last_turn`, read from the history the router already gets), is offered that topic's tools too, those offered
only with words included. Only the expenses topic carries over, so its change, removal, close, open and move reach a
short answer to its own question; every other topic, and an agent without expenses, routes exactly as before. Another
agent's task in between, or one turn about something else, ends it. A new evaluation case (164) answers "the one of
160" to the removal's question on a book with two supermarket entries.

Windows and macOS: not tested yet.
