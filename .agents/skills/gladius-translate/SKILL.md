---
name: gladius-translate
description: Translate and edit Warhammer 40000 Gladius game text from English into Belarusian Cyrillic in this project, including XML entries, Barks dialogue and SRT subtitles, using the project glossaries and faction voices.
---

# Translate Gladius

Current repository release: `1.19.01`. For this update, use `gladius/зыходнікі new/English/` as the new English baseline and `gladius/зыходнікі/English/` as the old baseline; keep both unchanged. The old baseline version is unconfirmed. Edit `gladius/пераклад/1.19.01/Belarusian/Data/Core/Languages/BelarusianCyrillic/`. Recheck the latest numeric release before future work.

Read the project root `AGENTS.md` for shared language and terminology rules and `gladius/AGENTS.md` for Gladius version selection, paths and game-format constraints. All paths below are relative to the repository root, even when the working directory is `gladius/`. This skill applies only to Gladius; other games use their own files and format rules. These instructions are in English; game translations and responses to the user remain in Belarusian unless requested otherwise.

## Select the text

- Determine the latest existing version in `gladius/пераклад/` by comparing numeric version components. Locate the relevant original in `gladius/зыходнікі/` and its counterpart in that version.
- Match XML entries by `entry name`, not line number. Read nearby entries to distinguish names, gameplay descriptions, narrative text and dialogue.
- Work in `BelarusianCyrillic` by default. Do not independently romanize text or automatically synchronize `BelarusianLatin`. A request to continue translating does not authorize conversion to Latin script. For explicitly requested Latin-script work, follow the user's supplied workflow or prepared text; do not invent a transliteration system. Do not make Latin synchronization an automatic follow-up task.

## Translate

- Read the shared root `пераважныя словаформы.txt` and prefer the right-hand form in each `variant = preferred form` entry when translating, revising or reviewing text, inflecting it as the sentence requires. For listed words, these project preferences take precedence over general orthography notes.
- Do not add quotation marks around abilities, upgrades, units, buttons or other names when the corresponding English text has none. Preserve quotations present in the original; Belarusian quotation glyphs may replace English ones. This applies to human-readable text, not XML attribute delimiters or embedded tags.
- Use `gladius/слоўнік gladius.txt` for game and interface terminology and the shared root `слоўнік warhammer 40k.txt` for Warhammer universe terminology. Search both for the complete English phrase before its components; use meaning, faction and object-type annotations to resolve overlapping entries. A lore name in an interface still uses its lore equivalent. Compare usage in the latest version and inflect terms to fit the sentence without replacing established terminology with arbitrary synonyms.
- Add clear new equivalents to the appropriate glossary under the rules in `AGENTS.md`, checking both files first to avoid duplicates. Report additions with their destination file and keep uncertain renderings marked as proposals.
- Read the shared root `тарашкевіца.txt`; for names and dialogue, also read the root `асаблівасці.txt` and any available Gladius dialogue context. The previously referenced `промты.txt` is currently absent; use it only if supplied and located. Preserve gameplay meaning, conditions, numbers and the distinction between bonuses and penalties. Prefer concise, clear wording for interface text.
- In `Barks.xml`, identify the faction and event from the key, such as `AdeptusMechanicus/...:Attack#0`. Apply Ork speech conventions only to Ork dialogue and relevant names, never to technical keys or the entire interface.
- Use the project's established Latin pronunciation for Imperial names. When supplied Gladius dialogue instructions call for transliterating a human-readable Latin-language utterance, render it in Belarusian Cyrillic while retaining glossary forms. Keep `Do not translate!` entries and technical values unchanged.
- If a term has no reliable equivalent, choose a contextually justified rendering and identify it as a proposal in the result. Continue independent translation work while individual terminology questions remain unresolved.

## Embedded tags inside `value`

- Preserve a snapshot of the relevant entries before editing. Separate human-readable text from technical markup and change only the text between tags.
- Preserve `<style name='Italic'/>`, `<style name='Default'/>`, `<style color='GUI/Red'/>`, `<icon texture='GUI/Bullet'/>` and `<br/>` exactly, including case, whitespace, paths, apostrophes and order. Style switches delimit formatted spans; keep the translated span between the corresponding tags. Preserve repeated breaks such as `<br/><br/>`.
- Do not treat the first `/>` as the end of an `entry`: it may belong to a tag inside `value`. Values in this project normally use double quotes, while embedded attributes use single quotes; inspect the actual entry before automating replacements.
- After translation, automatically compare the complete sequence of embedded tags for each changed `entry name` against its previous state. Comparing only total tag counts is insufficient. Unless markup repair is part of the task, every tag must match exactly. Separately verify that other values and everything outside `value` remain unchanged except for specific fixes within the requested scope.

## Verify and report

Preserve technical content, keys and formatting as specified in the root `AGENTS.md` and `gladius/AGENTS.md`. Check placeholder multiplicities, embedded tags and apostrophes, and ensure no duplicate keys were introduced. For SRT, check cue numbers and timestamps. Review the diff for changes outside the requested scope.

Report what was translated, the version and script used, the checks performed and any unresolved terminology. Do not claim in-game validation unless it was actually performed.
