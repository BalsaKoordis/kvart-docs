# AI integration thoughts

Two separate OpenAI calls per active-tenant message:

1. Conversational reply — gpt-4o-mini is fine, fast, cheap.
2. Classifier — needs gpt-4o for accuracy. Returns category and priority.

The tenant sees only the conversational reply. The classifier runs in
the background and creates the actual ticket row.

This decoupling means we can update the classifier prompt without
changing how the bot talks.

## Classifier output shape

```json
{
  "category": "electrical|plumbing|heating|general|other",
  "priority": "p1_hitno|p2_visoko|p3_srednje|p4_redovno",
  "out_of_scope": false
}
```

`out_of_scope` covers private apartment issues (managers don't fix those).

## Twilio P1 escalation

For P1 incidents we should ALSO trigger a phone call to the building
manager — Telegram is not reliable enough for emergencies (manager
may have notifications muted).

Twilio voice TwiML: <Response><Say>...</Say></Response>

## Language detection

Tenants in CG mostly speak Montenegrin/Serbian, but realistically we'll
see Albanian, Turkish (older residents from diaspora), and English
(foreign owners). The classifier prompt should be language-agnostic;
the conversational model should reply in the tenant's language.

## Apr 8 — clarification loop

Classifier was getting stuck asking the same question twice. Fixed by:
- caching previously-asked clarifications in conversation context
- forcing a decision after 2 consecutive questions
- detecting 'ne znam' / 'I don't know' patterns and treating them as classifier_decide
