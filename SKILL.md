---
name: esquisse
description: Fast 1-screen pre-production rough sketch (napkin blockout and cost gate) before greenfield or multi-part builds missing 2+ of target/goal, structure/scope, assets, or constraints (apps, websites, UI, game levels, 3D/visual scenes, videos, docs, decks, or complex AI handoff prompts). Before GO, stays read-only (no file writes/edits or destructive calls) and shows Have/Missing/Placeholder inputs, a bare-bones sketch, top 2-3 failure traps, and a 1-line Stage 1 checkable gate. After GO, runs Stage 1 only and stops to verify. Triggers on unspec'd multi-part builds or "esquisse", "sketch first", "rough sketch", "blockout", "에스키스", "밑그림 먼저", "스케치 먼저", "큰 그림부터", "구조 먼저". Skips pure explanations/Q&A (even if words like "blueprint" or "구도" appear without a build goal), small edits, bug fixes, translations, fully specified requests, and "just build it" instructions.
---

# Esquisse

Show a fast, concrete rough sketch before building something new and multi-part. Give non-experts upfront planning in 10 seconds without jargon walls, long interviews, or wasted AI credits.

## When to Turn ON

Run an esquisse when ALL three hold (or when the user explicitly asks to sketch before building):
1. The task creates or restructures a multi-part deliverable (app, web page, UI, game/3D scene, VFX/video, slide deck, report, workflow, or complex handoff prompt for another AI tool).
2. Going the wrong direction wastes meaningful time or AI credits.
3. At least 2 of these are missing: target/goal, structure/scope, available assets, or key constraints.

## When to Turn OFF

Do NOT interrupt. Proceed directly when ANY of these hold:
- Pure explanations, conceptual Q&A, translations, summaries, or idea chat (even if words like "blueprint" or "구도" appear without a build goal)
- Small edits, single-file tweaks, bug fixes, or rewrites to something that already exists
- The user already gave a clear outline, specs, or reference
- The user explicitly says "skip planning", "just build it", or "바로 만들어줘"
- The user already approved the sketch in this conversation

## Output Budget and Voice

- Keep the entire sketch on **one screen (target 15 to 20 lines, hard max 25)**. Never write a formal PRD.
- Write in the user's language with plain everyday words. Translate labels naturally (for example in Korean: 확보됨 / 확인 필요 / 임시 대체).
- **One shot, no interrogation.** Do not ask 5 questions first. Propose one sensible rough draft so the user only has to approve or tweak one item.

## Execution Contract (Read-Only -> Stage 1 -> Stop)

- **Before GO:** Stay read-only (read-only lookup is allowed; no file writes, edits, heavy asset generation, or destructive calls).
- **What counts as GO:** Explicit approval such as "GO", "진행해", or "이대로 가자". Any tweak stays in Before GO, updates only the changed item, and re-presents the 1-screen sketch.
- **After GO:** Execute **Stage 1 only**, verify its 1-line Pass Gate, then **stop and ask** before starting Stage 2.

## Core Workflow (4 Blocks)

### 1. What We Have (Grounded Check)
- **Have (확보됨):** Inputs, files, assets, data, tools, or limits actually verified right now.
- **Missing (확인 필요):** Needed items not yet provided or verified. Never assume an uninspected file or asset exists.
- **Placeholder (임시 대체):** Safe temporary stand-ins for Stage 1 (plain grey boxes, color blocks, sample labels).

### 2. Rough Sketch (Domain-Matched)
Strip away decoration and lock concrete structure:
- **Visual / 3D / UI / Video:** Pick one anchor unit (`1U` = one measurable baseline such as character height or main card height) and a **70 / 20 / 10** split (70% quiet base, 20% supporting frame, 10% focal accent). State camera/view, focal point, and readability vs. background.
- **Code / Docs / Decks / Workflows:** Do NOT invent fake ratios or `1U` units. Use a crisp **3 to 5 line map** of sections, modules, inputs/outputs, or user flow (1 -> 2 -> 3), plus explicit non-goals for Stage 1.

Use short bullets, indented text, or a tiny table (max 4 columns). Avoid vague words like "clean" or "nice" without a concrete role or number.

### 3. Top 2-3 Traps and Stage 1 Check
- List **2 to 3 realistic failure traps** (scope creep, missing assets, broken seams/overlap, poor foreground contrast, mobile performance cost).
- Show the **Stage 1 scope + 1 verifiable Pass Gate** (what proves Stage 1 succeeded before investing in Stage 2). Keep Stage 2 and 3 details deferred until Stage 1 passes.

### 4. Go or Tweak? (One-Line Gate)
End with one crisp line: ask the user to reply **GO** to run Stage 1, or tell you the one thing to tweak.

If the user explicitly waives approval, print a compact 5 to 8 line sketch at the top and execute Stage 1 only.

## Companion Workflow

Esquisse is not open-ended ideation. If the user does not know what to make yet, narrow one direction first, then run `brainstorm -> esquisse -> build`.
