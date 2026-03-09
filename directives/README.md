# Directives Directory

This directory contains **Layer 1** of the 3-layer architecture: **SOPs (Standard Operating Procedures)** written in Markdown.

## Purpose

Directives define:
- **Goals**: What needs to be accomplished
- **Inputs**: What data/parameters are required
- **Tools**: Which execution scripts to use
- **Process**: Step-by-step instructions
- **Outputs**: What gets created and where
- **Edge Cases**: How to handle errors and special situations

Think of directives as instructions you'd give to a mid-level employee—clear, detailed, and comprehensive.

## Structure

Each directive should follow the template in [`_TEMPLATE.md`](_TEMPLATE.md).

## How They're Used

1. User provides a high-level goal
2. AI (orchestration layer) reads relevant directive(s)
3. AI calls execution scripts in the right order
4. AI handles errors and edge cases per the directive
5. AI updates the directive with learnings (self-annealing)

## Naming Convention

Use descriptive, snake_case names:
- ✅ `scrape_website.md`
- ✅ `generate_property_dossier.md`
- ✅ `export_to_google_sheets.md`
- ❌ `task1.md`
- ❌ `Process.md`

## Living Documents

Directives are **living documents**:
- Update them when you discover API constraints
- Add edge cases as they're encountered
- Document timing expectations
- Improve clarity based on execution experience

This makes the system stronger over time through self-annealing.
