# Novellskaparen

Kreativ skrivpartner för originella svenska noveller, idéutveckling, fortsättning och revision.

## Kanonisk källa och fyra Skills

Gemensamt beteende finns i `canonical/core.md` och fyra specialiseringar i `skills/<id>/source/instructions.md`: idéutveckling och planering, novellskrivande, fortsättning och revision. `canonical/instructions.md` är en genererad kompatibilitetsreferens med exakt section assembly. Kontrollera med `python scripts/compile_canonical_skills.py --check`.

## Distributioner – GPT Byggaren v1.7.1

Sex aktiva runtimeformat: Chat, Plugin, Claude Project, Claude Skills, Claude Plugin och OpenCode, plus komplett projekt-ZIP (sju arkiv). Custom GPT är historiskt och inaktivt. Ingen projektspecifik Engine krävs; byggskript och tester är inte runtimeverktyg.

## Byggning och verifiering

CI och release använder originalmotorn från `erland/gpt-byggaren` tagg `v1.7.1`. Assembly, kanonisk lint, regressionstester, arkivvalidering, SHA-256 och reproducerbarhetskontroll ingår. Release aktiveras av GitHub Release och versionsnumret härleds från taggen.

Se `PROJECT.md`, `STATUS.md`, `project-status.yaml` och `docs/migration-to-gpt-byggaren-1.7.1.md`. Värdtester och verklig release är separata från lokala strukturella kontroller.
