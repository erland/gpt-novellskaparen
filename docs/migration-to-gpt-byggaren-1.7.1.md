# Migration till GPT Byggaren 1.7.1

- Inventering: 57 Git-spårade filer på main f68404f. Ingen domänspecifik exekveringskod; Python-filer är bygg-/test-/hygienverktyg.
- Projektmodell: befintliga fyra modulära Skills med exakt assemblerad referens bevaras; canonical pekar på core. Revisionens specialbeteende valideras i regressionstester. Explicit tomma resurslistor eftersom inga externa skillresurser behövs. Skill-schemat från Builder 1.7.1 utökas med resource_policy för att matcha leveransvalidatorns krav.
- Motor: originalmotorn 1.7.1 passerade integritet och selftest; originalinstalleraren kördes på separat kopia. Ingen projektspecifik Engine.
- Distributioner: Chat, Plugin, Claude Project, Claude Skills, Claude Plugin, OpenCode, plus projektpaket. Host-lämplighet strukturellt bedömd, ej funktionellt testad.
- Hygien: inga ursprungliga källfiler borttagna; äldre byggare, distributionsvalidator och lint ersatta med originalversioner; assembly och projektspecifika tester bevarade. CI/release tagg uppdaterad till v1.7.1.
- Slutverifiering: lokala resultat dokumenteras i STATUS.md; GitHub CI, värdtester och release återstår.

Version 1.3.0 föreslås efter senaste Git-tagg v1.2.2. Release-taggen styr artefakternas slutversion.
