# 🚂 Déploiement Hermes Agent sur Railway

Ce dossier est prêt à être déployé sur Railway pour servir d'API HTTP
OpenAI-compatible à WebConceptor + WebDirector.

## Architecture finale

```
Vercel (WebConceptor / WebDirector)
       │
       │  POST /v1/chat/completions  (Authorization: Bearer $HERMES_AGENT_TOKEN)
       ▼
Railway: Hermes Agent (ce repo)
       │
       │  utilise OPENROUTER_API_KEY en backend
       ▼
OpenRouter (Kimi K2 / Hermes 4 / autres modèles)
```

## Variables d'env à coller dans Railway

| Variable | Valeur | Obligatoire ? |
|---|---|---|
| `OPENROUTER_API_KEY` | Ta clé OpenRouter existante | ✅ Oui |
| `API_SERVER_KEY` | Token aléatoire 32+ chars (`openssl rand -hex 32`) | ✅ Oui |
| `API_SERVER_HOST` | `0.0.0.0` | ✅ Oui |
| `API_SERVER_PORT` | `${PORT}` (Railway injecte) | ✅ Oui |
| `HERMES_UID` | `10000` | Non |
| `HERMES_GID` | `10000` | Non |

## Connexion depuis WebConceptor (Vercel)

Une fois Hermes déployé, récupère son URL Railway (genre
`https://hermes-agent.up.railway.app`) et colle sur Vercel :

```
HERMES_AGENT_URL   = https://hermes-agent.up.railway.app
HERMES_AGENT_TOKEN = la même valeur que API_SERVER_KEY
```

Le `src/lib/director/hermes-bridge.ts` côté Vercel détecte automatiquement
la présence de `HERMES_AGENT_URL` et bascule du fallback Kimi K2 vers le
vrai Hermes.
