# Agent Skills Validation Checklist

Comprehensive validation rules for SKILL.md output. Loaded on-demand when the
Skill Distiller enters Phase 5 (Validate).

---

## YAML Front Matter Validation

### name field
- [ ] Must be 1–64 characters
- [ ] Must match regex: `^[a-z0-9]+(-[a-z0-9]+)*$`
- [ ] Must not start or end with a hyphen (`-`)
- [ ] Must not contain consecutive hyphens (`--`)
- [ ] Must not contain uppercase letters
- [ ] Must not contain underscores, spaces, or special characters
- [ ] Must match the parent directory name

### description field
- [ ] Must be 1–1024 characters
- [ ] Must not be empty
- [ ] Must describe both WHAT the skill does
- [ ] Must describe WHEN to use the skill
- [ ] Should include relevant keywords for agent discovery

### triggers field
- [ ] Must have 5–10 entries
- [ ] Must include both Chinese and English keywords
- [ ] No duplicate entries (case-insensitive check)
- [ ] No single-character triggers
- [ ] No overly generic triggers (e.g., "help", "code", "fix", "run")
- [ ] Preference for domain-specific jargon over common words
- [ ] Granularity gradient: 2–3 broad + 3–5 specific

### YAML Syntax
- [ ] Uses spaces for indentation (NEVER tabs)
- [ ] Strings containing `:` are wrapped in quotes
- [ ] Strings containing `#` are wrapped in quotes
- [ ] Strings containing `{` or `}` are wrapped in quotes
- [ ] Multi-line strings use `>` (folded) or `|` (literal) block scalars
- [ ] No trailing whitespace
- [ ] Consistent indentation (2 spaces or 4 spaces throughout)

---

## Body Content Validation

### Purpose Section
- [ ] 2–4 sentences
- [ ] Explains what the skill helps the AI accomplish
- [ ] Written from the AI's perspective ("Teach me how to...", "This skill enables...")

### When to Use Section
- [ ] At least 2 specific scenarios
- [ ] At least 1 file pattern or project context cue
- [ ] Each scenario is concrete and distinguishable

### Workflow Section
- [ ] Has ≥ 3 steps
- [ ] Each step is ATOMIC:
  - [ ] One clear action per step
  - [ ] No step combines multiple independent actions
  - [ ] An AI can execute the step without asking follow-up questions
- [ ] Decision nodes use `if/then/else` format
- [ ] Every step ends with a **Verify** clause
- [ ] Workflow forms a closed loop:
  - [ ] Clear start point
  - [ ] Sequential/parallel execution
  - [ ] Final verification step
  - [ ] Clear end state
- [ ] Code blocks are properly fenced with language identifiers

### Commands & Code Examples
- [ ] All commands are copy-paste runnable
- [ ] Placeholders use `<UPPERCASE_SNAKE_CASE>` format
- [ ] No hardcoded credentials or secrets
- [ ] Environment-specific notes are clearly marked

### Pitfalls & Warnings
- [ ] ≥ 1 entry
- [ ] Each entry uses `❌ ... → ✅ ...` format
- [ ] Common mistakes are paired with correct approaches
- [ ] Environment-specific gotchas are included when applicable

### References
- [ ] Section exists (even if marked "N/A")
- [ ] All URLs are valid and accessible
- [ ] Link text is descriptive (not "click here")

---

## Global Checks

- [ ] The entire SKILL.md is self-contained (no external deps for core understanding)
- [ ] File is UTF-8 encoded
- [ ] No emojis except in Pitfalls (❌/✅) or as explicitly requested
- [ ] No comments or annotations meant for the human reader (AI must interpret it)
- [ ] Tone is instructional and precise, not conversational
