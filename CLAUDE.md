# isagentready-skills

Agent skills for fixing AI agent readiness issues identified by [IsAgentReady.com](https://isagentready.com). Companion to the [isagentready-mcp](https://github.com/isagentready/isagentready-mcp) server for scanning websites directly from your agent.

## Repository Structure

```
.claude-plugin/
  marketplace.json          # Marketplace metadata (version must sync with plugin.json)
  plugin.json               # Plugin metadata (keywords, author, license)
security-trust/             # One skill per scan category (see the category map below)
  SKILL.md                  # Methodology version, checkpoint table, fix workflows
  references/
    checkpoints.md          # GENERATED: checkpoint data for this skill
    server-configs.md       # Hand-written guides and examples
    gotchas.md              # Common errors with correct and incorrect examples
scripts/
  sync-checkpoints.mjs      # Writes checkpoint tables and references/checkpoints.md; --check fails on drift
  sync-checkpoints.test.mjs # Tests for the sync script (node --test)
  checkpoints.snapshot.json # Catalog snapshot of GET /api/v2/checkpoints?include_retired=true
.github/workflows/
  validate.yml              # CI: JSON, frontmatter, line counts, paths, version sync, sync tests, drift check
  catalog-drift.yml         # Daily: fails when the skills no longer match the live catalog
```

For the current checkpoints of a skill, see its `references/checkpoints.md`. Do not write checkpoint counts in docs. Counts change with each methodology version.

## Checkpoint Catalog

The IsAgentReady checkpoint catalog is the source of truth. `scripts/sync-checkpoints.mjs` reads it from `https://isagentready.com/api/v2/checkpoints?include_retired=true` or from `--snapshot scripts/checkpoints.snapshot.json`.

- Run `node scripts/sync-checkpoints.mjs` after a methodology change. It writes the table between the `checkpoints:start` and `checkpoints:end` markers in each SKILL.md, and each `references/checkpoints.md`.
- Do not edit the generated table or `references/checkpoints.md` by hand.
- `node scripts/sync-checkpoints.mjs --check --snapshot scripts/checkpoints.snapshot.json` fails when a generated file is out of date, when a SKILL.md or a reference file lists a retired checkpoint, when a curl command in SKILL.md is not read-only, or when a SKILL.md misses an active checkpoint of its category.
- After a methodology change, refresh the snapshot from the live endpoint and run the sync.
- When a definition has no `verify.rescan` field, the script uses `isagentready verify <stable id> {domain} --rescan`.
- The generated `references/checkpoints.md` shows `why`, the references, the evidence source, the applicability and the scanner data (`aggregate`) when the catalog gives them.
- Category to skill: `discovery` = ai-content-discovery, `structured_data` = structured-data, `semantics` = content-semantics, `agent_protocols` = agent-protocols, `security` = security-trust. Training exposure checks (`te.*`) are informational. They have no row in the SKILL.md table. The checks in `INFORMATIONAL_WORKFLOWS` of the script have a fix workflow with an anchor in SKILL.md. Their data is in `ai-content-discovery/references/checkpoints.md`.
- The `Score` column comes from `score_role`: `core` is `yes`, `bonus` is `bonus`, `informational` is `no`.
- A checkpoint that started in methodology `2027-01` has no numeric legacy id. Its `legacy_id` is the stable id. The table shows `-`, and its heading has only the name.
- When the catalog replaces a checkpoint (`lifecycle.replaced_by`), keep its anchor next to the anchor of the new checkpoint, so old links work. `fix.skill.anchor` can name such an anchor, and `--check` fails when it is missing or in another place. When it names another checkpoint, the generated reference shows no fix steps, because that fix does not make this checkpoint pass. Do not mention the old id in the text.
- When `verify.rescan` names another checkpoint, the script uses the command from the stable id.
- Never copy points or weights into a skill. Link to `https://isagentready.com/api/v2/methodology/<version>/scoring`.

## Creating a New Skill

1. Create a directory with a kebab-case name
2. Add a `SKILL.md` with YAML frontmatter:
   - `name` (required): kebab-case skill name
   - `description` (required): Third-person, includes trigger phrases, 1-2 sentences
3. Add a `references/` directory for supplementary documentation
4. Update `.claude-plugin/plugin.json` if adding to the plugin

### SKILL.md Requirements

- Under 500 lines, because the whole file loads on each use. Put details in references.
- Include "When to Use" and "When NOT to Use" sections
- Include step-by-step fix workflows for each checkpoint
- Use progressive disclosure: SKILL.md links to reference files, references don't chain
- No hardcoded file paths
- Give a copy-paste-ready code example when the fix is a file or a header
- State the methodology version as ``Methodology version: `<version>` `` and link to `https://isagentready.com/en/methodology`
- Keep the generated checkpoint table between the markers
- Give each fix workflow an anchor equal to the stable id: `<a id="ia.<slug>"></a>`, then `### <legacy id> <name>` (only the name when there is no numeric legacy id)
- Each verify command is read-only: `curl` without POST, PUT, DELETE, `-d`, `--data`, `--json`, `-F` or `-T`
- Code examples are framework-agnostic, or they name the framework
- Reference URLs are valid and authoritative (MDN, W3C, Google Developers, OWASP)
- CI checks JSON, frontmatter, the 500-line limit, paths, version sync and catalog drift. Before a PR, run `node scripts/sync-checkpoints.mjs --check --snapshot scripts/checkpoints.snapshot.json` and `node --test scripts/sync-checkpoints.test.mjs`.

### Reference Files

- `checkpoints.md` per skill is generated. Do not edit it.
- Put long detail in reference files
- One `gotchas.md` per skill with common errors and correct and incorrect examples
- Each gotcha must show both WRONG and CORRECT approaches

### Naming Conventions

- Directories: kebab-case (`ai-content-discovery`)
- Skill names: kebab-case (`ai-content-discovery`)
- Reference files: kebab-case (`robots-txt-guide.md`)
