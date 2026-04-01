# Retiro Terra Nova World 2 — Calendari

Pàgina estàtica amb l’horari del retiro (`retiro_tnw2_final.html`), favicon i dades auxiliars a `Sources/` (p. ex. `acciones-retiro-2.json`).

## Desplegament a Vercel

### Opció A: CLI

```bash
cd 06-Retiro_2_TNW
npx vercel login
npx vercel          # preview
npx vercel --prod   # producció
```

La configuració és a `vercel.json`: la ruta `/` mostra `retiro_tnw2_final.html`.

### Opció B: Git + dashboard

1. Puja aquesta carpeta (o el repositori) a GitHub/GitLab.
2. A [vercel.com](https://vercel.com) → **Add New** → **Project** → importa el repositori.
3. Sense build personalitzat; Vercel serveix els fitxers estàtics del directori arrel del projecte.

La carpeta `.vercel` (generada per la CLI) està ignorada per git; no cal versionar-la.
