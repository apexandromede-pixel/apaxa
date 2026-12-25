<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules

- Game rules (timer, scoring, ranks, question picking) live as pure functions in `src/lib/trivia/rules.ts` with tests in `src/test/trivia-rules.test.ts`; why: UI stays thin and rules stay testable.
- All persistence is browser localStorage via `src/lib/trivia/storage.ts`, read only in effects/handlers; why: no backend and SSR must not touch browser globals.
- Every question and UI string must exist in all supported languages (`questions.ts`, `i18n.ts`); why: the language selector switches everything live.
- Sound effects are synthesized with the Web Audio API in `src/lib/trivia/audio.ts` (no audio files); why: zero assets and instant mute.
- Third-party integrations live in `src/lib/trivia/tracking.ts` (GTM dataLayer events + consent bootstrap injected from `__root.tsx` head) and `src/lib/trivia/yandex.ts` (Yandex Games SDK, every call a no-op outside Yandex); why: one place per vendor and the game runs normally without either.
- `src/routes/sdk[.]js.ts` serves an empty script at `/sdk.js` outside Yandex Games; why: the head loads `/sdk.js` unconditionally and a 404 HTML page would throw in the browser.
- Online leaderboard lives in Lovable Cloud table `public.players`, written only through the `submit_match` SQL function (per-match limits) via `src/lib/trivia/leaderboard.ts`; why: no-login flow means no per-user RLS, so direct writes stay closed.
- Sharing a challenge lives in `src/lib/trivia/share.ts` (localized text builder + native share sheet with clipboard fallback); why: the copied text and the shared link stay one source of truth and testable outside the UI.
