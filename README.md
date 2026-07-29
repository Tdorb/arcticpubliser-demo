<!--
ArcticPubliser Demo — README.md
Beskriver demo-repoet som publiseres til demo.arcticreply.no.
Plassering : /home/arcticreply/repos/demo/README.md
Dato       : 29.07.2026 19:08
Utviklet av: Tormod Kvisvik
Firma      : Kvisvik Nettutvikling · org.nr 981309820
Web        : https://kvisvik.no
E-post     : kundeservice@kvisvik.no
ArcticPubliser er et produkt av Kvisvik Nettutvikling.
Git-push-til-publisering for cPanel/VPS-hosting, med AI-sammendrag
av hver endring på vanlig norsk — uten eksterne CI/CD-tjenester.
https://demo.arcticreply.no
-->

# ArcticPubliser — demoside

Innholdet i dette repoet publiseres automatisk til
**https://demo.arcticreply.no** hver gang det pushes til `main`.

## Slik virker det

```
git push
   ↓
GitHub webhook → publiser.arcticreply.no/webhook.php?nettsted=demo
   ↓
ArcticPubliser henter koden og legger den ut
   ↓
Gemini skriver et sammendrag av endringen på vanlig norsk
   ↓
Vises på publiser.arcticreply.no
```

## Prøv selv

```bash
# Endre en setning i index.html
git add index.html
git commit -m "Ny tekst i ingressen"
git push
```

Oppdater https://demo.arcticreply.no etter noen sekunder — endringen er der.

## Merk

Dette repoet har ingen byggeprosess. Filene legges ut som de er.
Legges det til en `package.json`, kjører ArcticPubliser `npm ci`
og `npm run build`, og publiserer `dist/` i stedet.

---

*ArcticPubliser er et produkt av Kvisvik Nettutvikling · org.nr 981309820*
