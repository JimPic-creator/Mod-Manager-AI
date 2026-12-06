# Mod Manager AI — Mod Master

**Throw your mods in. Press Play. Play.**

Mod Master is an AI-assisted mod manager for **Skyrim VR** built on one founding rule: *anyone who knows the alphabet and can count to ten must be able to do what only elites could do.* Load orders, missing masters, DLL conflicts, broken plugins — that's the manager's job, not the entry price.

## Why it exists

Mod managers traditionally hand you a list and a pile of error messages. Mod Master takes the opposite stance: **repair before removal**. When something is broken, the manager fixes it, proves the fix, and logs what it did. Disabling a mod is never a "fix".

## Highlights

- **Synthetic pre-flight run** — before the game ever starts, the manager simulates the virtual file tree, verifies masters, load order and DLL compatibility, applies the verified sort, then launches.
- **Automatic dependency repair** — deep scans find what DLLs and plugins actually need (Address Library, framework plugins, runtime-matched DLLs) and repair in place, with every action logged.
- **Missing-master recovery** — if the game would quit on a missing master, the manager re-downloads or recovers the missing pieces, verifies them, and reinstalls in place before ever considering disabling anything.
- **Backstage rewiring** — mods are placed by type and neighbour relationships learned from real modlists, not by absolute line numbers. Installs land where they belong without manual sorting.
- **Built-in VR-to-flat** — play Skyrim VR on a flat screen with keyboard and mouse, synthesized by the manager itself.
- **Root Builder** — root-level files (SKSE loader and friends) are identified by content and placed automatically.
- **One-click ziplogs** — one click zips every log and piece of evidence into a single file you can hand to any AI or human for diagnosis. The verdict comes first; the evidence rides along.
- **Local AI co-pilot** — an embedded local agent that can sort, repair, explain and build its own tools inside the manager's toolbox. Local models only; your PC, your rules.
- **Scales** — signature-cached scanning keeps pre-launch checks fast as the modlist grows toward thousands of mods.

## Status

Actively developed. Current public build: **1144**. In field testing with 1,200-mod lists.

## Building from source

See `README-SOURCE.md` in this repository for exact build commands. The source builds the complete manager; no prebuilt binaries are required.

## License

GPL-3.0 — free forever. Use it, improve it, share it; modified versions stay open under the same license.

## Credits

Created by Jim. Built with a council of AI builders, judged by one rule: it works on a real PC, in a real headset, or it doesn't ship.
