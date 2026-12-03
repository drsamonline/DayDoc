# DayDoc

<!-- visual:start -->
<p align="center">
  <img src="assets/readme/card.svg" alt="DayDoc — Decision-first office notes — it stores decisions and treats notes as the evidence for them." width="100%">
</p>
<!-- visual:end -->

**Decision-first office notes.** Every notes app stores notes. DayDoc stores
decisions — and treats notes as the evidence for them.

A note is one of four things:

| Kind | What it is |
| --- | --- |
| **Decision** | An atomic object: `DR-NNNN`, a lifecycle, a supersession chain. |
| **Evidence** | A note that supports, cites or contradicts a decision. |
| **Procedure** | An SOP that emerged from the same steps being written down repeatedly. |
| **Task** | Something derived from a decision or a meeting. |

That ontology is the product. Not the editor, not the sync, not an AI feature
bolted onto a text box.

## What DayDoc is not

- Not a file manager or sorter.
- Not a team wiki. It is a personal vault; sharing is git host access control.
- Not a notes app with AI added on. The ledger is the schema.
- Not a cloud service: no account, no server, no telemetry.

## Identity

Rust, Windows 10/11 and Linux x86_64 (no macOS). The vault is plain Markdown
plus YAML on disk. It works offline forever, and uninstalling DayDoc loses
nothing.

## Build and run

```bash
cargo build --release
cargo test
```

```bash
daydoc init ~/vault                 # three clicks, no wizard
daydoc capture "we decided to adopt Okta for SSO"   # -> decisions/DR-0001.md
daydoc capture --text "- [ ] send the invoice"      # text starting with a dash
cat note.md | daydoc capture -                       # or from stdin
daydoc decisions                    # the ledger, as cards
daydoc ask "what did we decide about okta"
```

## The decision ledger

Two ID spaces, deliberately separate:

- `id` — a ULID. Internal linking, stable across renames and moves.
- `decision_id` — `DR-NNNN`. The human reference **and** the supersession
  pointer.

Lifecycle: `proposed` → `accepted` → `superseded`, or `proposed` → `rejected`.

Supersession is explicit and **revertible**:

```bash
daydoc supersede DR-0003 "Use Entra ID for SSO" --decision "Entra is cheaper at our volume"
# DR-0003 -> status: superseded, superseded_by: DR-0004, superseded_at: today
daydoc revert DR-0004 --reason "wrong call, Okta stays"
# both accepted again, both links cleared, change audited
```

Reversing an accepted decision is always a **new** decision that supersedes it.
History is never edited.

## What Tier 0 does, with no model and no network

- **Capture with intent classification.** One box. Nine note types, a weighted
  cue table plus structural signals. Below 0.7 confidence the note lands in
  `inbox/` with a type badge instead of being misfiled.
- **Meeting → decision.** Paste a transcript; candidate decisions come back as
  one-line cards (`Adopt Okta for SSO — approve as DR-0012?`) with the owner
  pre-filled. Nothing is written until you approve.
- **SOP extraction.** Three or more notes sharing the same *ordered* sequence
  of steps propose a draft SOP. Ordered n-grams, not bag-of-words.
- **Stale detection, two independent signals.** Age by type (configurable) and
  contradiction (cites a superseded decision, a renamed project, a departed
  owner). Three ways out: re-verify, edit, archive.
- **Search that returns cards.** `ask` gives you the decision, its status, its
  owner, what it replaced, what it is cited by — not a paragraph to re-read.
- **Handover packet, wrap and weekly digest.** Markdown only.
- **Import with a dry-run preview.** Point it at an Obsidian, Logseq or plain
  folder: paths are preserved, missing ids are assigned, missing types are
  classified, nothing is overwritten.
- **Project auto-clustering.** Five or more notes in seven days sharing a client
  domain or a person propose a project folder. Accepting files the members.
- **Backups with retention.** A dated `.tar.gz` of the vault, last 7 daily,
  4 weekly, 6 monthly. Backups live in the state directory, not inside the
  vault they protect. `backup_encrypt = true` writes `.tar.gz.enc`
  (AES-256-GCM) and refuses to write anything at all without a key.
- **Restore.** `daydoc restore <file> --into <dir>`, decrypting when needed and
  refusing archive entries that would escape the target directory.
- **Keys.** `daydoc key set backup --generate` prints a key once and stores it in
  the OS keychain, falling back to a `0600` file in the state directory on a
  machine with no usable keychain; `key show` says which store holds it and
  `DAYDOC_BACKUP_KEY` overrides both. Values are never printed.
- **Identity guard.** Change a note's `id` and the file is a new note: the old
  id stays in the index and a warning lands in `_meta/warnings/`.
- **`--json` everywhere it helps.** `decisions`, `search`, `ask`, `stale`,
  `status`, `lint`, `meeting`, `import`, `sop`, `cluster`, `handover`, `wrap`,
  `digest`, `config show`, `capture`, `accept`, `reject`, `verify`, `reindex`,
  `check`, `link`, `calendar` and `export`'s sibling `stats`.
- **A watcher for external edits.** Edit the vault in VS Code or Obsidian and
  `daydoc watch` reindexes on a debounce and commits on a timer; our own
  bookkeeping and `.git` never re-trigger it.
- **An index that heals itself.** Metadata and a SQLite FTS5 table live outside
  the vault; on open, a disagreeing index is rebuilt. Search uses it when it can
  match and falls back to a fuzzy scan when a query is a typo.
- **Git sync, commit only.** Stages and commits the vault; pushing is your own
  credential helper's job, so DayDoc never holds a token. A merge conflict
  becomes a `.conflict.md` sidecar with both sides, never an automatic merge.
- **Export a period.** One self-contained HTML file — no scripts, no external
  requests, note bodies escaped and shown as text.
- **Config without an editor.** `daydoc config set stale.sop 30`.
- **Embeddings, optional.** `scripts/fetch-model.sh` downloads all-MiniLM-L6-v2
  (86 MB, ONNX) and its vocabulary into the state directory; `daydoc embed` then
  builds 384-dimension vectors through `rten`, mean-pooled and normalised. The
  output is checked against onnxruntime in `tests/minilm.rs`, down to the token
  ids. Without the model, DayDoc falls back to a feature-hash embedder and says
  so.
- **Auto-link suggestions, never automatic.** `daydoc link` proposes links from a
  shared person or project plus embedding similarity; accepting one writes the
  link and carries the entities across, and never edits the body. No embedding
  model is bundled yet, so the similarity is vocabulary, not meaning — the
  pipeline is behind one trait in `src/embed.rs`, and swapping in MiniLM changes
  that file only.
- **Lint, with one safe fix.** `lint --fix` assigns a ULID to notes that have
  none and nothing else; duplicate ids, unknown citations and orphaned
  attachments stay reported, because they are judgement calls.
- **Lint.** Missing and duplicate ids, unknown types, citations of decisions
  that do not exist, broken `links:`, missing and orphaned attachments.

An optional LLM (BYOK or a local server) adds chat over the ledger. It is off by
default, there is no download prompt, and no feature above needs it. When it is
on, three things hold:

- retrieval sends the top-k notes only, never the vault, capped at 8,000
  characters;
- `llm_send_content = false` refuses to send anything, whatever else is set;
- `daydoc chat --preview` prints the exact system prompt and note text that would
  leave the machine, and sends nothing.

The key comes from `daydoc key set llm` (or `DAYDOC_LLM_KEY`), never from the
config file and never logged. The OS keychain is the next store behind the same
trait; until then the key file is `0600` and the threat model is written down in
`src/secret.rs`.

## Guarantees

- **Writes are staged then committed.** Every write goes to a write-ahead log in
  the state directory, is fsync'd, then committed by rename. A crash replays on
  start; a corrupt log entry is moved aside and the vault is left untouched.
- **Nothing outside the vault is addressable.** Relative paths only: no `..`, no
  absolute paths, no symlink following on delete.
- **Broken frontmatter never destroys a file.** The file is left as it is,
  copied to `_meta/broken/`, and reported.
- **The index is disposable.** Counters and caches live outside the vault; the
  vault is the source of truth.

## Commands

```
init        create a vault
capture     classify and store one capture
meeting     extract decision candidates from a transcript
decisions   list the ledger as cards
show        one decision with its chain
accept      accept a proposed decision
reject      reject a proposed decision
supersede   record a decision that replaces an older one
revert      undo a supersession
search      fuzzy search with filters
ask         time-anchored answer as a card
stale       every stale or contradicting note
verify      re-verify a note
archive     move a note to _archive/YYYY/
ui          open the desktop window
chat        ask the optional llm (off by default, --preview shows the payload)
stats       vault counts, entities and dates
export      write a period as one self-contained html file
config      show or change daydoc.toml
sync        commit the vault to git (never pushes)
lint        report vault problems: ids, links, citations, assets
embed       build note vectors with whichever embedder is installed
link        suggest links between notes, and accept one
calendar    suggest project tags from an .ics calendar (read-only)
mobile      serve the capture-only phone page on the local network
reindex     rebuild the search index from the vault
watch       reindex on external edits, commit on a timer
backup      write a dated .tar.gz (optionally encrypted) and apply retention
restore     unpack a backup into a folder
key         store, show or clear a key (values never printed)
check       identity check plus trash purge
import      import an existing Markdown folder (dry-run preview)
cluster     propose project folders from notes that cluster
attach      store a file content-addressed under assets/
purge       delete trash past the retention window
handover    compile a handover packet (--json for the facts)
wrap        end-of-day wrap
digest      weekly digest
sop         propose or accept an SOP
replay      replay staged writes after a crash
status      vault counts and open threads
```

## Licence and legal

MIT — see `LICENSE`. Bundled fonts and their terms are in `NOTICE`; how DayDoc
handles your data is in `PRIVACY.md`; what it does and does not protect is in
`SECURITY.md`.

These are drafts written to be checkable against the code, not legal advice. If
you fork this for commercial use, have your own counsel review the privacy and
security statements before you ship.

## Capture from a phone

`daydoc mobile` serves one page on your network: a token field, a box, a save
button. It is capture-only — reading the vault from a phone needs a second token
and is not implemented, so `/notes` and `/search` answer 403 with the reason. The
page queues captures in `localStorage` and flushes them when the connection
returns, so a lift or a basement does not lose a note.

```bash
daydoc config set mobile_enabled true
daydoc key set mobile --generate     # prints the token once
daydoc mobile --addr 0.0.0.0:7373
```

The token is compared in constant time and never logged. There is no TLS: run it
on a network you trust, or behind a tunnel.

Reading from the phone needs two separate things, deliberately:

```bash
daydoc config set mobile_capture_only false
daydoc key set mobile-read --generate
```

The capture token cannot read, and the read token cannot capture.

## Calendar, read-only

`daydoc calendar meeting.ics` reads an iCalendar file and shows which notes were
written on an event's day and share a meaningful word with its title — "Atlas
migration review" matching the three notes from that day. Accepting a suggestion
writes the event title into those notes' `projects`; the calendar itself is never
written to and nothing is tagged without a click.

## The window

`daydoc ui` opens the shell: capture with a live classification preview,
the ledger as cards, search, stale notes with a re-verify button, and vault
statistics. It is a view over the same library as the CLI, so nothing exists in
the window that is not in the vault.

The window bundles Latin (egui's default) plus ten Lohit scripts — Devanagari,
Gujarati, Bengali, Assamese, Gurmukhi, Odia, Tamil, Telugu, Kannada and
Malayalam (SIL OFL 1.1, `assets/fonts/`, 1.2 MB), so notes written in those
scripts render rather than showing boxes.

The plan view is the morning half of the loop: one box, one line per thing, saved
into `## Plan` of today's note. The wrap is the evening half.

After 17:00 local, the capture view offers the end-of-day wrap — one button,
written into today's daily note, and not offered again once written.

Global shortcuts: `Ctrl+Shift+Space` jumps to capture, `Ctrl+Shift+K` to search,
`Ctrl+Shift+M` to the morning plan — "what are you working on today?" — which
writes into today's daily note.
They are registered when the platform allows it; a machine with no hotkey service
runs without them, and the window says so in its status line. There is no tray
icon yet.

## Speed

The spec asks for a cold start under 300 ms and under 60 MB idle; neither is
measured here, because this environment has no display and no reliable way to
weigh a process. What is measured is the part that degrades with the vault:
`tests/perf.rs` indexes and searches 500 notes against a budget, and fails if an
order-of-magnitude regression creeps in. On a GitHub runner that is a couple of
seconds for the whole test.

## Packaging

`v*` tags build Linux and Windows archives plus a `.deb`. See
`docs/PACKAGING.md` for what ships and what does not yet.

## Status

Tier 0 core is implemented and tested: vault, ledger, supersession and revert,
classification, meeting extraction, SOP proposals, staleness, search, handover,
wrap, digest, CLI. Not yet built: the egui desktop shell, tray, bundled
embeddings (MiniLM / bert-tiny-NER via `rten`), auto-linking, project
auto-clustering, attachments, git sync, mobile PWA, encrypted backup, packaging
and self-update. See `docs/ROADMAP.md`.

## Where to read next

| Question | File |
| --- | --- |
| What can I do with it, task by task | `docs/USAGE.md` |
| What a decision, an SOP and a task are | `docs/ONTOLOGY.md` |
| How the write path and the modules work | `docs/ARCHITECTURE.md` |
| What is missing, in order | `docs/ROADMAP.md` |
| What is known to be wrong | `docs/AUDIT.md` |
| Why a choice was made | `docs/DECISIONS.md` |
| Packaging and releases | `docs/PACKAGING.md` |
| What changed | `CHANGELOG.md` |
| How to work in this repository | `AGENTS.md` |

## Layout

```
src/
  llm.rs          optional BYOK chat: retrieval, preview, provider requests
  secret.rs       key storage: environment, 0600 file, keychain-ready trait
  crypto.rs       AES-256-GCM for encrypted backups
  watch.rs        filesystem watcher, debounce, reindex and timed commit
  embed.rs        embedding pipeline: MiniLM through rten, or a feature hash
  tokenizer.rs    BERT WordPiece, checked against the reference token ids
  link.rs         auto-link suggestions and accept
  index.rs        SQLite metadata + FTS5 index, note identity guard
  lint.rs         vault health checks
  stats.rs        vault counts and entities
  export.rs       one-file HTML export
  migrate.rs      import an existing Markdown folder
  cluster.rs      project auto-clustering (Tier 0)
  attach.rs       content-addressed attachments
  vault.rs        write-ahead log, atomic commit, path safety, trash, audit
  frontmatter.rs  YAML read/write, unknown keys preserved
  note.rs         note model, section helpers
  ledger.rs       decision ledger: allocate, create, supersede, revert
  classify.rs     intent classifier (Tier 0)
  meeting.rs      transcript -> decision candidates
  sop.rs          ordered n-gram procedure matching
  stale.rs        age + contradiction signals
  search.rs       fuzzy search, decision cards, time-anchored answers
  summarize.rs    TextRank extractive summary
  handover.rs     handover packet
  capture.rs      capture routing
  daily.rs        daily note, wrap, digest
  main.rs         CLI
```

---

## Support

**Sponsor:** [GitHub Sponsors](https://github.com/sponsors/drsamonline) · [Ko-fi](https://ko-fi.com/matneo) · [PayPal](https://paypal.me/drsohilmomin?locale.x=en_GB&country.x=IN) · [books](https://www.amazon.com/stores/author/B08ZT331LY/allbooks) · UPI `drsohilboi@ybl` — free, offline, no account

Nothing is gated behind it: no accounts, no tracking.