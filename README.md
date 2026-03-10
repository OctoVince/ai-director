# AI Director

An OpenClaw skill for turning stories into production-ready AI video plans.

## What it does

- Converts stories into structured storyboard outputs
- Generates Chinese prompt sets for text-to-image and image-to-video workflows
- Produces character design prompts for consistency across shots
- Produces scene design prompts for consistent environments and visual style
- Supports short drama, short-form video, and AI filmmaking workflows

## Main files

- `SKILL.md` — the actual OpenClaw skill definition
- `prompt.md` — supporting prompt material / source draft
- `_meta.json` — metadata file

## Typical use cases

- Turn a story or script into a shot list
- Lock character consistency before storyboard generation
- Lock scene consistency before storyboard generation
- Build reusable prompt engineering for AI video production

## Example input

- Story: 一个男人在雪地里遇到僵尸，把它们全部打死，最后累倒在地。
- Duration: 30秒
- Style: 海绵宝宝动画风
- Perspective: 第三人称

## Notes

This repository is GitHub-friendly.
If you want to package it as a minimal distributable skill later, we can trim non-essential files separately.
