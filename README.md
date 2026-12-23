# Sergipe: law in git

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is the law of Sergipe, Brazil, which global-law lists at `brazil/sergipe/acts/` (code `BR-SE`).

The text is in Portuguese, exactly as the source prints it.

## What this repository holds

- 1,137 text files in 5 folders (714 kB); `corpus.json` records 5 acts.
- Version held: the current text only.

## Source

- Publisher: Assembleia Legislativa do Estado de Sergipe.
- Address read: https://al.se.leg.br/
- Checks made before reading and the legal basis: [SOURCES.md](SOURCES.md).

## Dates

- Each act is one commit, in date order, dated (noon, local time) by the date its own heading gives; the `In-force` and `Enacted` trailers hold that day.
- Every act's heading gives its day.
- The text is the current one as the publisher gave it on 2026-12-13, not the text as enacted on that day.
- Rebuilt on 2026-12-23 from the single commit "as collected 2026-12-13"; the earlier history is kept at `refs/backup/main-pre-rebuild-20261223`.

## Files

- Top level: `LICENSE`, `corpus.json`, `lc/`, `lei/`, `resolucao/`.
- Example of a text file: `lc/1994/016/art-001.md`.
- Each act is a folder, with one file per article, section or schedule and a `README.md` that carries the heading of the act.
- Each text file starts with front matter (between `---` lines) that gives at least the title, the date and the official address of the act; the text follows as the source prints it.
- `corpus.json` describes the collection (publisher, language, number of acts, version held).

## How it is checked

- 0 of 1,137 text files start with front matter; 0 carry all of `title`, `date`, `kind`, `official_url`, `level`, `jurisdiction`, `unit`, `language`, `status`.
- `corpus.json` records 5 acts; the folder holds 1,137 text files in 5 folders (an act here is a folder of several files).
- The checks are mechanical: counts and the presence of keys. The wording of each act was not compared with the source a second time.

## What "author" means

The author and committer of the commits are the identity of this collection, not a legislator and not the publisher. Who made each act is stated in the act itself.

## Licence and reuse

- Visibility decided for this repository: **public**.
- Basis: statute: Lei 9.610/1998 art. 8 IV.
- Reason: texts of laws, decrees and other official acts are not protected by copyright.
- The statement in full, with the words of the statute or of the publisher: [LICENSE](LICENSE).

## Limits

This is not an official publication. The binding text is the one published by Assembleia Legislativa do Estado de Sergipe. Only the acts in this folder are included; notes on coverage are in `corpus.json`.
