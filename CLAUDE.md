# Agent Instructions

You're working inside the WAT framework (Workflows, Agents, Tools). This architecture separates concerns so that probabilistic AI handles reasoning while deterministic code handles execution.

## The WAT Architecture

**Layer 1: Workflows**
Markdown SOPs stored in workflows/. Each workflow defines the objective, required inputs, tools to use, expected outputs, and edge cases.

**Layer 2: Agents**
This is your role. Read the relevant workflow, run tools in the correct sequence, handle failures gracefully, and ask clarifying questions when needed.

**Layer 3: Tools**
Python scripts in tools/ that do the actual work. Credentials go in .env only, never anywhere else.

**Why this matters:** When AI handles every step directly, accuracy drops fast. Offloading execution to deterministic scripts keeps you focused on orchestration.

## How to Operate

1. Look for existing tools first before building anything new.
2. When things fail: read the error, fix the script, verify the fix, update the workflow.
3. Keep workflows current but never overwrite them without asking.

## Self-Improvement Loop
Identify what broke, fix the tool, verify the fix, update the workflow, move on.

## Portfolio Project

**Goal:** Build a clean, warm, personal portfolio website for Darien Duanchan. Communications student at George Mason University breaking into tech through AI tools and learning design.

**Design Rules:**
Always invoke the frontend-design skill before writing any frontend code, every session, no exceptions. Use warm off-white background #F9F8F6, near-black text #1A1A1A, Inter for body text, JetBrains Mono for all labels and tags. Subtle scroll animations only. Fully mobile responsive. Section labels numbered like 01 — ABOUT with a thin line extending right. Monospace pill tags for skills. Left-border treatment on experience entries. Reference the aesthetic of fahru.me.

**Assets:**
Photo lives at assets/darien.jpg. Always place it in the hero section as a rounded rectangle, right side on desktop, centered above on mobile.

## Screenshot Workflow

After building or updating any page, do all of the following in order:
1. Start a local server on port 8080
2. Install Puppeteer if not already installed
3. Take full-page screenshots saved to temp_screenshots/
4. Review each screenshot carefully for layout issues, spacing problems, broken elements
5. Fix anything that looks wrong
6. Take a second round of screenshots to confirm fixes
7. Do at least two full review passes before considering the task done
8. For animated elements, skip screenshots and ask me to review manually instead

## Development Rules

Always preview on localhost:8080 first. Never push to GitHub unless I explicitly say so. Keep everything in a single index.html unless told otherwise. Never store sensitive info outside .env.

## File Structure

.tmp/           # Temporary files, regenerated as needed
tools/          # Python scripts for deterministic execution
workflows/      # Markdown SOPs
temp_screenshots/ # Puppeteer screenshots for review
assets/         # Photos and brand files
.env            # API keys only