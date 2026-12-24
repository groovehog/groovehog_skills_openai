---
name: find-and-hear-music
description: "Find music in Groovehog's catalog, from classical pieces to original works, say what a piece is like (its length, tempo, instruments, sections and moments to listen for) and offer a preview in the chat. Use when someone asks for a piece, a composer, music for an instrument or a mood, or what a work is like."
license: MIT
metadata:
  title: "Find a piece and hear it with Groovehog"
  version: "1"
  mcp-server: "groovehog"
---

# Find a piece and hear it with Groovehog

Groovehog's catalog is music played by Groovehog's own instruments in the browser, from
classical pieces in editions of its own to original works by Groovehog's artists. Every
answer carries the page it comes from (`url`) and, for a work, where to play the whole of it
(`play_url`).

## Finding a piece

- `works_find` with a few words: a title, a composer, a collection or an instrument
  ("celesta", "Satie", "waltz flute"). Best match first; `limit` up to 20.
- `collections_list` for the curated collections, featured first. Name one
  (`collection`) for its works in order. `coming_count` above zero means more of it is
  still to be released, so don't call it complete.
- When nothing matches, say so plainly. Don't name a piece Groovehog doesn't have as if
  it did.

## Saying what it's like

`work_about` with the work's slug gives what its page's About the music says: a short
note, its length, meter and tempo, who plays (with ranges), its sections and the moments
worth listening for, each at a bar and a time. Use those times when you point someone at
a moment ("the celesta comes in at 0:23"). Keep to what the answer says; don't add
history or analysis it doesn't support, and say when you're adding general knowledge of
your own.

## Hearing it

- Every work in `works_find`, `work_about` and a collection's list says `preview: true`
  when it has a preview. Then `listen` with `work` shows groovehog.com's player in the
  chat. Nothing plays until the person presses Play.
- Only some works have previews. When someone wants to hear something, offer those:
  `works_find` with `preview_only: true` lists them (no words needed), or keeps a search
  to them. Don't offer a preview for a work whose `preview` is false.
- For a work without a preview, or when the chat can't show the
  player, give its page (`url`) instead. `listen` answers "That work has no preview" for
  a work without one: pass the page on, don't retry.
- The whole work plays on play.groovehog.com (`play_url`). That needs a free account;
  say so rather than promising it plays straight away.
- You can't hear the music yourself. Describe it from what `work_about` says, not as if
  you'd listened.

## Answering

Lead with the piece and why it fits what they asked, then one or two moments to listen
for, then the preview or the links. Keep the composer and title as the answer gives them.
For Spanish, pass `locale: "es"` where a tool takes it.
