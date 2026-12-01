# Instructions for Claude

## Glossary

Whenever you add a new page or section to the book, or rewrite a large part of one, check whether it needs new glossary entries. Follow the steps in the "Glossary" section of [Preface/developers.md](Preface/developers.md):

1. Find the field-specific terms in the new text that are missing from `Glossary.md`, and add them in alphabetical order.
2. Link the first use of each glossary term on the page with the MyST `{term}` role.
3. Build the book and check that there are no "Cross reference target was not found: term-…" warnings.

Tell the user which terms you added, so that they can review them.
