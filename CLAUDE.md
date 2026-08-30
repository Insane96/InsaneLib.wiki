# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is the GitHub wiki for **InsaneLib**, a Minecraft mod library. The repository contains only Markdown documentation files — there is no source code, build system, or tests.

## Repository Structure

- `Home.md` — wiki landing page with navigation links
- `[version]-*.md` — version-specific documentation pages (e.g. `[1.21.1]-Json-Configs.md`, `[1.21.1]-Item-Components.md`, `[1.21.1]-Loot-Modifiers.md`, `[1.21.1]-Loot-Functions.md`)
- Each feature area gets its own page per version; do not combine multiple systems into a single page.

## Authoring Conventions

- Page filenames use the format `[MC-version]-Topic-Name.md` with hyphens replacing spaces.
- Internal wiki links use the GitHub wiki syntax: `[[display text|Page-Name]]`
- Tables use standard Markdown pipe syntax for documenting JSON fields: `|Key|Type|Info|`
- JSON examples are wrapped in fenced code blocks with the `json` language tag.
- Identifiers link to the Minecraft wiki: `[Identifier](https://minecraft.wiki/w/Identifier)`
- File paths in documentation use forward slashes and are relative to the Minecraft instance folder.

This documentation refers to `..\InsaneLib` project.

## Maintenance
Periodically check `..\InsaneLib\changelog.md` and the source under `..\InsaneLib\src\main\java` against these pages, and update whatever has drifted (new/removed tags, attributes, components, events, loot modifiers, etc.) — don't wait for the user to point out every gap.