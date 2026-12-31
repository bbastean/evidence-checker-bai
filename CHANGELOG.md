# Changelog

## 1.3.1 (2026-12-31)

- The plugin no longer carries an image file. The listing icon is set in the Claude directory instead. The directory refused 1.3.0 because its icon file differed from the live version's.

## 1.3.0 (2026-12-30, not published in the directory)

- Reference files name other files with a folder (./research-request-guide.md), so the directory's check doesn't read them as web addresses.
- The GitHub repository is renamed evidence-checker-bai, to match the plugin's name (formerly BAI_Evidence_Check). GitHub redirects the old address.
- Added a privacy policy (./PRIVACY.md), linked from .claude-plugin/plugin.json and the README.
- New icon in the bastean.com style: a white open book and network with an amber check mark on a dark tile.
- The README links to the Claude directory listing and no longer carries setup commands. Setup steps now live in each GitHub release's notes, and each release has the skill zip attached.

## 1.2.0 (2026-11-16)

- Renamed from Bastean AI Evidence Check to Evidence Checker BAI (plugin `evidence-checker-bai`). Published in Anthropic's Claude directory on 18 November 2026.

## 1.1.0 (2026-11-13)

- Each full report comes as one file with two versions: a clean version, then an Evidence Check version where every fact, dissenting view and hypothesis carries its confidence label and score.

## 1.0.0 (2026-11-13)

- First public release: the topic-neutral edition of the Galileo Research Framework, with a Validation Report on its own page at the end of each report.
