# JobCRM — vraie application Vercel

Cette version n'est plus une page HTML de démonstration.
Elle contient :

- une interface React avec Vite ;
- une route serveur `/api/analyze-cv` pour analyser un CV avec une vraie API IA ;
- une route serveur `/api/jobs` pour interroger France Travail ;
- un CRM local sauvegardé dans le navigateur ;
- aucune fausse offre et aucun faux résultat IA.

## Installation locale

```bash
npm install
npm run dev
```

## Déploiement Vercel

1. Déposez tout le dossier sur GitHub.
2. Dans Vercel : New Project → Import Git Repository.
3. Framework Preset : Vite.
4. Build Command : `npm run build`.
5. Output Directory : `dist`.
6. Ajoutez les variables d'environnement dans Vercel → Settings → Environment Variables.

Variables minimales :

```env
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-4.1-mini
FRANCE_TRAVAIL_CLIENT_ID=...
FRANCE_TRAVAIL_CLIENT_SECRET=...
FRANCE_TRAVAIL_SCOPE=api_offresdemploiv2 o2dsoffre
```

## Important

Si les variables ne sont pas configurées, l'application s'ouvre quand même, mais :

- l'analyse du CV affichera une erreur de configuration IA ;
- la recherche d'offres affichera que France Travail n'est pas configuré ;
- l'application n'inventera pas de résultats.

## Sécurité

Les clés API ne doivent jamais être mises dans React, ni dans `src/`.
Elles doivent rester côté serveur, dans Vercel.
