# openspec-beads-implement

Skill to integrate OpenSpec and Beads during change implementation.

## What It Does

This skill allows working with both systems simultaneously:

- **Beads**: Implementation progress tracking
- **OpenSpec**: Keeps tasks updated automatically

## Requirements

- OpenSpec CLI installed
- Beads initialized in the project (`bd init`)
- Skill `openspec-to-beads` (to create beads from specs)

## Usage

### 1. Prerequisites: Create beads from specs

First, ensure you have beads created from OpenSpec:

```bash
# Run the openspec-to-beads skill
```

This creates issues in Beads with labels `spec:<change-name>`.

### 2. Start implementation

```bash
openspec apply <change-name>
```

The skill will detect that beads exist and offer to use them for tracking.

### 3. During implementation

The skill automatically:

1. Searches beads with label `spec:<change>`
2. Updates issue to `in_progress`
3. Implements the change
4. Closes the issue in Beads
5. Marks the task as completed in OpenSpec

### 4. When finished

```bash
bd sync  # Sync beads with git
```

## Complete Workflow

```
┌─────────────────────┐
│  1. openspec-to-beads  │  (create beads from specs)
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  2. openspec-apply  │  (start implementation)
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  3. Beads + OpenSpec │  (simultaneous work)
│     synchronized    │
└──────────┬──────────┘
           ▼
┌─────────────────────┐
│  4. openspec-archive │  (archive change)
└─────────────────────┘
```

## Installation

Copy this skill to your skills directory:

```bash
# In your opencode project
cp -r /path/to/openspec-beads-implement .agents/skills/
```

Or clone directly into `.agents/skills/`:

```bash
git clone git@github.com:ricbermo/openspec-beads-implement.git .agents/skills/openspec-beads-implement
```

## Linking

Beads are linked with OpenSpec via:

- **Label**: `spec:<change-name>`
- **Title prefix**: `[<change-name>]`

Example:

```bash
bd create "[add-auth] Implement login API" --labels "spec:add-auth"
```

## Common Errors

### "No beads found"

```bash
⚠️  No beads found with label spec:<change>
Run first: Skill openspec-to-beads
```

### "Beads not initialized"

```bash
⚠️  Beads is not initialized
Run: bd init --prefix <project>
```

## See Also

- [openspec-to-beads](https://github.com/ricbermo/openspec-to-beads) - Create beads from specs
- [openspec-apply-change](https://github.com/ricbermo/openspec-apply-change) - Implementation without beads
