# AI integration thoughts

Two separate OpenAI calls per active-tenant message:

1. Conversational reply — gpt-4o-mini is fine, fast, cheap.
2. Classifier — needs gpt-4o for accuracy. Returns category and priority.

The tenant sees only the conversational reply. The classifier runs in
the background and creates the actual ticket row.

This decoupling means we can update the classifier prompt without
changing how the bot talks.
