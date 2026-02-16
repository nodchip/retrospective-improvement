# Install retrospective-improvement for Codex

## Purpose
Install this skill into the local Codex skills directory automatically.

## Installer Instructions (for Codex)
Execute the following steps in order.

1. Validate source files exist.
2. Create destination directory `~/.codex/skills/retrospective-improvement`.
3. Copy `skills/retrospective-improvement/SKILL.md` to destination.
4. Verify destination file exists.
5. Report executed commands and results.

### PowerShell Commands
```powershell
$ErrorActionPreference = "Stop"

$repoRoot = (Get-Location).Path
$sourceSkill = Join-Path $repoRoot "skills/retrospective-improvement/SKILL.md"
$destDir = Join-Path $HOME ".codex/skills/retrospective-improvement"
$destSkill = Join-Path $destDir "SKILL.md"

if (-not (Test-Path $sourceSkill)) {
  throw "Source SKILL.md not found: $sourceSkill"
}

New-Item -ItemType Directory -Path $destDir -Force | Out-Null
Copy-Item -Path $sourceSkill -Destination $destSkill -Force

if (-not (Test-Path $destSkill)) {
  throw "Install failed. Destination SKILL.md not found: $destSkill"
}

Write-Output "Installed: $destSkill"
```
