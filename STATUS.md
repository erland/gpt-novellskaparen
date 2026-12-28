# Status – Novellskaparen

## Migrering till GPT Byggaren v1.7.1

Källbas main f68404f30307c0947c739b3fd3bd4987e9409c55. Föreslagen projektversion 1.3.0. Fyra Skills och deras kärna oförändrade; Claude Plugin tillagd som sjätte distributionsmål. Ingen projektspecifik Engine behövs. Äldre migrationsdokumentation bevaras som historik.

Lokal slutverifiering passerad: originalmotorns selftest, kanonisk lint (0 fel/0 varningar), exakt assembly, 33 regressionstester, leveransvalidering, sju ZIP-filer, SHA-256, reproducerbarhet och projekthygien. Alla 57 ursprungliga källfiler finns kvar; core, assembly och alla fyra Skill-källor är byte-identiska med main. GitHub CI, värd- och modelltester samt faktisk release återstår.
