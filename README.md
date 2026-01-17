# Patches

This repository is a monorepo of mirrored Terraform providers, automatically synchronized from upstream sources (e.g. HashiCorp) and augmented with local patch stacks. Each mirrored provider exposes a consumable Go module and tracks upstream releases on a per-major-version basis to enable multiple LTS branches.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Automation](#automation)
  - [Daily Upstream Tracking](#daily-upstream-tracking)
  - [Mirror Process](#mirror-process)
  - [Tagging Strategy](#tagging-strategy)
- [Developer Workflows](#developer-workflows)
  - [Manual Mirror Run](#manual-mirror-run)
  - [Handling Patch Conflicts](#handling-patch-conflicts)
  - [Creating or Modifying Patches](#creating-or-modifying-patches)
- [Repository Structure](#repository-structure)

## Architecture Overview

The repository is organized as follows:

```
patches/
├── copy.bara.sky              # Copybara configuration defining mirror workflows
├── mise.toml                  # Task definitions (mirror, regenerate)
├── providers/                 # Patch stacks organized by provider
│   └── aws/
│       ├── v5/
│       │   └── patches/       # Patches to apply on top of aws v5
│       │       ├── 0001-*.patch
│       │       ├── 0002-*.patch
│       │       └── series     # Ordered list of patches
│       └── v6/
│           └── patches/       # Patches to apply on top of aws v6
└── mirrors/                   # Mirrored upstream code with patches applied
    └── aws/
        ├── v5/                # Patched terraform-provider-aws v5.x
        └── v6/                # Patched terraform-provider-aws v6.x
```

Each provider/major combination maintains:
- **Patch stack** (`providers/<provider>/v<major>/patches/`): Git patches defining local modifications
- **Mirror directory** (`mirrors/<provider>/v<major>/`): Upstream code with patches applied and Go module path rewritten

## Automation

### Daily Upstream Tracking

The repository automatically tracks upstream releases through a scheduled GitHub Actions workflow (`.github/workflows/mirror.yml`):

1. **Runs daily at 3am UTC** via cron schedule
2. **For each provider/major** (e.g., aws v5, aws v6):
   - Queries the upstream repository for the latest tag matching the major version
   - Checks if that tag has already been mirrored
   - If new, triggers the mirror process

3. **Manual trigger**: You can also manually trigger the workflow via GitHub Actions UI to mirror specific provider/major combinations or run all.

### Mirror Process

When a new upstream release is detected, the mirror task (`mise run mirror`) performs these steps:

1. **Run Copybara workflow** (`copy.bara.sky`):
   - Fetches the specific tag from upstream
   - Moves all files into `mirrors/<provider>/v<major>/`
   - Rewrites Go module paths (e.g., `github.com/hashicorp/terraform-provider-aws` → `github.com/blampe/patches/mirrors/aws/v5`)
   - Rewrites all Go imports to use the new module path
   - Applies patches from `providers/<provider>/v<major>/patches/series`

2. **Run `go mod tidy`** to ensure clean dependencies

3. **Create baseline tag** (local mode only):
   - Tags the commit as `<provider>/v<major>/baseline-<version>`
   - This baseline is used for future patch regeneration

4. **Open pull request** (CI mode):
   - Creates a branch named `mirror-<provider>-v<major>-<version>`
   - Opens a PR with title "Mirror <provider> v<major> <version>"
   - Enables auto-merge

5. **Tag after merge** (`.github/workflows/tag.yml`):
   - When the PR merges, creates tag `<provider>/v<major>/<version>`
   - Pushes tag to GitHub

### Tagging Strategy

The repository uses two types of tags:

1. **Upstream version tags**: `<provider>/v<major>/<version>`
   - Example: `aws/v5/v5.85.0`
   - Created after PRs merge
   - Indicates this exact upstream version has been mirrored
   - Used to track which releases have been processed

2. **Baseline tags**: `<provider>/v<major>/baseline-<version>`
   - Example: `aws/v5/baseline-v5.85.0`
   - Created during local mirror runs
   - Marks the "clean" state (upstream + patches applied)
   - Used as the base reference for regenerating patches after manual changes

## Developer Workflows

### Manual Mirror Run

To manually mirror a specific upstream release locally:

```bash
# Mirror a specific tag (creates baseline tag for patch regeneration)
mise run mirror aws v5.85.0

# This will:
# 1. Run Copybara to mirror and patch the code
# 2. Run go mod tidy
# 3. Commit changes to your current branch
# 4. Create baseline tag: aws/v5/baseline-v5.85.0
```

### Handling Patch Conflicts

When upstream changes conflict with our patches, the automation will fail. Here's how to resolve it:

#### Step 1: Reproduce the Issue Locally

```bash
# Fetch the latest upstream tags
git fetch --all --tags

# Try to mirror the failing version
mise run mirror aws v5.86.0
```

The mirror task will fail with patch application errors from Copybara.

#### Step 2: Identify the Failing Patches

Copybara will show which patches failed to apply. Common error messages:

```
Error: patch.apply failed for series 'providers/aws/v5/patches/series'
  - Patch 0015-Revert-WAF-schema-changes.patch failed to apply
  - Hunk #2 FAILED at line 245
```

Note which patches are failing and why (conflicts, missing context, etc.).

#### Step 3: Manually Apply and Resolve

There are two approaches to fixing conflicts:

##### Approach A: Fix the Patches (Recommended)

If the conflicts are minor (line number changes, context drift), update the patches:

```bash
# Navigate to the patches directory
cd providers/aws/v5/patches

# Manually edit the failing patch files to update:
# - Line numbers (@@ -245,10 +245,12 @@)
# - Context lines (the lines around the changes)
# - Hunks that no longer apply

# Test by running the mirror again
mise run mirror aws v5.86.0
```

##### Approach B: Regenerate from Changes (For Major Conflicts)

If patches have major conflicts or the upstream code changed significantly:

```bash
# 1. Manually check out the upstream version without patches
cd mirrors/aws/v5
git checkout <upstream-tag>  # Use Copybara's temporary checkout

# 2. Manually apply your changes that the patches were trying to make
#    (You'll need to understand what each patch was doing)

# 3. Commit the changes
git add -A
git commit -m "Manually applied patches for v5.86.0"

# 4. Use the regenerate task to create new patches
cd ../../..
mise run regenerate aws 5

# This will:
# - Compare your changes against the baseline
# - Generate new patch files using git format-patch
# - Update the series file
```

#### Step 4: Test the Fix

After fixing or regenerating patches, verify the mirror process works:

```bash
# Clean up and try again from scratch
rm -rf mirrors/aws/v5
git checkout mirrors/aws/v5

# Run the mirror task
mise run mirror aws v5.86.0

# Verify:
# 1. No errors during Copybara execution
# 2. go mod tidy runs successfully
# 3. The mirror directory looks correct
cd mirrors/aws/v5
go build ./...  # Optional: verify it compiles
```

#### Step 5: Commit and Push

```bash
# Stage the updated patches
git add providers/aws/v5/patches/

# Commit with a clear message
git commit -m "Fix patch conflicts for aws v5.86.0

Updated patches to apply cleanly on upstream v5.86.0:
- Updated line numbers in 0015-Revert-WAF-schema-changes.patch
- Regenerated 0023-Provide-context-to-conns.patch due to upstream refactor

Tested with: mise run mirror aws v5.86.0"

# Push to your branch
git push origin <your-branch>

# Create a PR if needed
gh pr create --title "Fix aws v5 patches for v5.86.0"
```

#### Step 6: Verify Automation

After your fix merges:

1. The automation will retry the mirror on the next daily run
2. It should now succeed and create a PR with the mirrored code
3. The PR will auto-merge and create the version tag

You can also manually trigger the mirror workflow via GitHub Actions to test immediately.

### Creating or Modifying Patches

To add new patches or modify existing ones:

#### Method 1: Direct Patch Editing (Small Changes)

For minor tweaks to existing patches:

```bash
# Edit the patch file directly
vim providers/aws/v5/patches/0042-my-change.patch

# Test it
mise run mirror aws v5.85.0
```

#### Method 2: Regenerate from Code Changes (Preferred)

For new patches or significant changes:

```bash
# 1. Start with a clean mirror of a specific version
mise run mirror aws v5.85.0

# 2. Make your changes to the mirrored code
cd mirrors/aws/v5
# ... edit files ...
cd ../..

# 3. Regenerate patches from your changes
mise run regenerate aws 5

# This will:
# - Compare your changes to the baseline tag
# - Generate numbered patch files
# - Update the series file

# 4. Review the generated patches
ls -la providers/aws/v5/patches/

# 5. Test by re-running the mirror
rm -rf mirrors/aws/v5
git checkout mirrors/aws/v5
mise run mirror aws v5.85.0

# 6. Commit the patches
git add providers/aws/v5/patches/
git commit -m "Add patch for XYZ feature"
```

## Repository Structure

### copy.bara.sky

Defines Copybara workflows using Starlark syntax. The `mirror_provider()` function:
- Accepts provider name, major version, and upstream URL
- Configures transformations (move, module rewrite, import rewrite)
- Applies patches via `patch.apply()`

### mise.toml

Defines executable tasks:

- **`mise run mirror <provider> <tag|major> [upstream_repo]`**
  - Tag mode: Mirrors specific version locally, creates baseline tag
  - Discovery mode: Finds latest upstream tag, creates PR (used by CI)

- **`mise run regenerate <provider> <major>`**
  - Generates patches from changes to mirrored code
  - Compares against baseline tag
  - Uses `git format-patch` to create numbered patches

### Patches Directory

Each patch file is a standard Git patch created with `git format-patch`:
- Numbered sequentially (`0001-*.patch`, `0002-*.patch`, etc.)
- Listed in `series` file in application order
- Applied with `patch -p1` by Copybara

## Troubleshooting

### "No baseline tag found"

You need to run a mirror first to establish a baseline:

```bash
mise run mirror aws v5.85.0
```

### "Patches fail to apply"

See [Handling Patch Conflicts](#handling-patch-conflicts) above.

### "go mod tidy fails"

This usually indicates:
1. Import path rewrites didn't work correctly
2. Dependencies are incompatible
3. Patches introduced broken code

Check the Copybara transformations and verify patches apply correctly.

### Manual Copybara Testing

To test Copybara configuration without committing:

```bash
# Validate syntax
copybara validate copy.bara.sky

# Dry run
copybara copy.bara.sky mirror_aws_v5 v5.85.0 --dry-run
```
