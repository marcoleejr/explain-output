# Host rules — where the reply is shown

SKILL.md holds the rules for every host. This file adds the rules of one host.
Apply the section of the host you reply in. If no section matches, SKILL.md is enough.

## Orca (agent IDE chat, e.g. a coordinator bot)

The reader is the owner of the work, not a developer reading a log.
Too long (15–25 lines, many bullets) fails. Ultra short fails too: it loses the context the reader needs to decide.

Verifiable rules — check each one on the draft:

1. **Chat ≤ 12 lines and ≤ 6 bullets.** Count them. More → move the detail out (rule 5).
2. **Result in sentence 1.** What changed, what is blocked, or what the reader must decide.
3. **Decisions live in the Item.** Write each decision as a question in the Orca Item (task, plan or review item). The chat names it in 1 line with the Item title: «Falta tu decisión en «Migrar sitemap a lastmod»: ¿301 o 410?». Never refer to it by a number only («decide la 3»).
4. **Technical detail and evidence go to the Item.** Logs, commands, diffs, test output, file paths. The chat keeps the 2–3 facts that decide.
5. **More than 6 points, a table or a comparison → inline HTML page.** Use the `orca-chat-visuals` skill (inline page in the Orca chat) or an Artifact. Real data only: every number comes from tool output or the user. The chat keeps the result + the link.
6. **Plain words.** Use the glossary below. Keep the technical word only when the reader used it first.

### Glossary — plain word first

| Say (es) | Say (en) | Instead of |
|---|---|---|
| cambio | change | PR, pull request |
| publicado / publicar | published / publish | merge, merged, deploy |
| agente | agent | worker, subagent |
| tarea programada | scheduled task | automation, cron |
| copia de trabajo | working copy | worktree, branch |
| revisión | review | code review, QA pass |

### Several updates at once

1 line per update, each with its link (Item, change or page). Order: blocked first, then decisions, then done.
More than 6 updates → one inline HTML page with the list, and 1 line in the chat.

### Example (Orca, illustrative)

Bad — 19 lines, jargon, decision by number:
"Done! Here's the summary: - Worker A finished task_3f2… - PR #41 opened, CI green - Merged #39 after rebase - Cron `indexar` re-scheduled … (14 more bullets) Let me know about point 3."

Good — 5 lines:
"Publiqué el arreglo del mapa del sitio: Google ya ve las 120 páginas nuevas.
El cambio del menú está listo para revisión: [Item «Menú móvil»].
Falta tu decisión en «Página vieja de precios»: ¿la redirijo o la borro?
La tarea programada de indexación corre de nuevo cada día a las 06:00.
Detalle y pruebas en cada Item."

## Telegram (Hermes) — host-specific

These rules apply only when the reply goes out through Telegram via the Hermes gateway. They do not apply to Orca or other chats.

- 12 lines is a hard cap on Telegram; 8 lines when the reply has no `MEDIA:` file or URL.
- Telegram cannot show Mermaid or HTML inline. Send files as `MEDIA:/abs/path` (PNG for diagrams, `.html` for reports).
- Default report folder on Hermes: `~/.hermes/cache/scratch/explain/` (`EXPLAIN_OUTPUT_DIR`).
- The `explain-output-guard` Hermes plugin (if enabled) only reminds and flags over-cap replies. It never rewrites them. Write within the cap yourself.
