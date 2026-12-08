---
name: publish-doc
description: Publish a local markdown doc (a solution design, plan, PRD, spec, runbook, notes), or chosen sections of it, as a Claude artifact page with its mermaid diagrams drawn, and republish it to the same artifact later so its link and sharing stay. Use when the user asks to publish, share, put online, turn into a page or artifact, or "send a link to" a markdown doc or part of one, for example "publish the design", "publish the data model and rollout sections of the notes design", "update the published plan". Not for writing a new page from scratch.
argument-hint: "<doc.md or doc name> [section …]"
---

# Publish a markdown doc

The page is made by the `markfold-export` command, not written by hand, so every publish of a doc looks the same and costs no tokens for markup. You read the doc, choose the sections, run the command, check the page and publish it with the artifacts server's `publish_files` tool.

## 1. Find the doc and the sections

1. **Doc:** a path from the user, or a doc they name ("the notes design"). Look for it in the working folder's docs or plans folders by its name and kind (`name.kind.md`). If more than one fits, ask which.
2. **Read the whole doc.** You publish only what you have read.
3. **Check it before it leaves the disk.** Stop and ask before publishing when the doc holds any of these, and say where: names, emails, phone numbers or other details of real people who are not the doc's authors (customers, children, staff of a client); rows or values copied from a production database; secrets, tokens, keys or internal hostnames with credentials. Suggest anonymising the doc, or publishing only sections without them. Counts, timings and query plans are fine.
4. **Sections:** when the user names parts of the doc, run `markfold-export <doc> --headings` and match their words to headings. Pass each as `-s "<heading text>"`; a heading brings everything under it. A heading whose text the doc repeats is listed with its `#anchor` in brackets: pass that, `#` included, instead of the text. A whole numbered section is one `-s`. When their words could mean more than one heading, ask. With no sections named, publish the whole doc.

## 2. Make the page

```bash
markfold-export <doc> [-s "<heading>" …] -o <scratch folder>/<doc name>[-<short section words>]/index.html
```

Write it into a new, empty folder in the session's scratch or temporary folder, never next to the doc. The command copies the doc's local images into `images/` beside the page. It reports on stderr which headings it kept and their anchors, the diagrams, each image it copied (its served path and the file it came from), and which links became plain text or images were left out. A wrong section name fails with the doc's headings listed: pick again from them.

When `markfold-export` is not found, tell the user it comes from the Markfold repo (`npm install` and `npm link` in its checkout, Node 24 or newer) and stop.

Then read the whole HTML file, and look at every copied image. The publish tool requires both, and they are the check that the page holds what the user asked for. Apply step 1.3 to the images too: a screenshot of an admin screen or a query result can show real people's data. If one does, stop and ask whether to leave it out (publish the sections without it, or remove it from the doc first).

## 3. Publish it

Before the first publish of the session, call the artifacts server's `guide` with topic `pages`.

Republishing keeps the link and whatever sharing the user set, so a doc goes to the same artifact every time. The map of docs to artifacts is `~/.local/state/publish-doc/artifacts.json`:

```json
{
  "/abs/path/notes.design.md": { "slug": "…", "title": "…", "url": "…" },
  "/abs/path/notes.design.md#41-data-model|7-rollout": { "slug": "…", "title": "…", "url": "…" }
}
```

The key is the doc's absolute path. When only sections are published, add `#` and the command's `anchors:` line as it printed it.

The files to publish are the page, `{ "as": "index.html", "path": "<html file>" }`, and one `{ "as": "images/<name>", "path": "<copied image>" }` for each image the command reported.

- **Entry found:** `get_artifact` with its slug. Then `publish_files` with `slug`, `base_version` from it, `shared_live` set to its read value unless that is `owner`, `mode: "replace"` so images the doc no longer has go, and the files. Leave out title and icon. If the artifact is gone or deleted, drop the entry and publish a new one.
- **No entry:** `publish_files` with the files, `title` set to the doc's title (the command reports it; add " (excerpt)" when only sections are published) and `icon` `document`. Then add the entry, creating the file and its folder if needed.
- **The user asks for a new artifact** for a doc that has one: publish without a slug and replace the entry.

## 4. Tell the user

One sentence on what was published, or what changed on a republish, then the link. Name the local links that became plain text and any images left out, if there were any. When the artifact is new, say it is private to them and that they share it, with their organization or chosen people, from its page on claude.ai: no tool can change who sees it.
