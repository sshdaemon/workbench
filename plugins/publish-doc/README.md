# publish-doc

Publishes a markdown doc, or some of its sections, as a Claude artifact page, with its mermaid diagrams drawn and its code coloured.

Ask in any session, for example "publish the notes design" or "publish the data model and rollout sections of the notes design". The `publish-doc` skill finds the doc, turns it into an HTML page with `markfold-export`, checks the page and its images for personal data and secrets before they leave the disk, and publishes them.

## Same doc, same artifact

The first publish of a doc creates a private artifact. Later publishes of the same doc, or of the same sections of it, update that artifact, so its link stays the same and so does whatever sharing you set on it. The skill keeps the map of docs to artifacts in `~/.local/state/publish-doc/artifacts.json`. Ask for a new artifact to start over.

Sharing is done on the artifact's page on claude.ai. No tool can change who sees an artifact.

## What the page holds

`markfold-export` decides that, and [its README](https://github.com/sshdaemon/markfold#export-to-html) says how.

## Needs

- [Markfold](https://github.com/sshdaemon/markfold) checked out, with `npm install` and `npm link` run in it, so `markfold-export` is on the path. Node 24 or newer.
- The Claude artifacts connector in the session.
