# Projekt – Novellskaparen

## Syfte och beteende

Novellskaparen skriver originella, sammanhängande svenska noveller från såväl korta som detaljerade beställningar. Den kan även utveckla idéer och synopsis, fortsätta berättelser med bevarad kontinuitet och revidera text utan oombedda ändringar. Målgruppsanpassning omfattar lågstadium, mellanstadium, tonåringar och vuxna.

Canonical beteendekälla: `canonical/core.md`. Kärnan kräver inga obligatoriska externa verktyg, separat kunskapsbas, shellkommando eller persistent state.

## Aktuell arkitektur – GPT Byggaren v1.7.1

`gpt-project.yaml` är källan till distributionskontraktet. Originalmotorn hämtas från den versionslåsta taggen `v1.7.1` i CI och release. Sex format byggs: Chat, Plugin, Claude Projects, Claude Skills, Claude Plugin och OpenCode, plus ett separat projektpaket. Custom GPT ingår inte bland aktiva distributionsmål.

Fyra separata modulära Skills har implementerats: idéutveckling/planering, novellskrivande, fortsättning och revision. Kanoniska källavsnitt finns i `canonical/core.md` respektive `skills/*/source/instructions.md`, och sammanfogas via `canonical/assembly.json`. Domänspecifika färdigheter finns dokumenterade i `docs/skills/skill-decomposition.md`. Plattformsskillnader och faktisk runtime-verifiering ska redovisas separat från lyckad ZIP-byggning.

## Referenser

- Projektmodell: `gpt-project.yaml`
- Canonical instruktion: `canonical/core.md`
- Projektstatus: `project-status.yaml` och `STATUS.md`
- Utvecklingsplan: `docs/development-plan.md`
- Migration: `docs/migration-to-gpt-byggaren-1.7.1.md`
- CI: `.github/workflows/ci.yml`
- Release: `.github/workflows/release.yml`

Projektversion: föreslagen 1.3.0 (senaste befintliga Git-tagg v1.2.2); byggmotorn är separat versionslåst.
