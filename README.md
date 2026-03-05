# Nano Banana 2 — YouTube Thumbnail Prompts

Le systeme exact que j'utilise pour creer toutes les miniatures de ma chaine avec Nano Banana 2 (Gemini).

## Contenu du repo

| Fichier | Description |
|---------|-------------|
| `prompt-skeleton.md` | Le squelette de prompt a copier-coller dans Gemini. Remplace 3 variables et genere. |
| `youtube-thumbnail-factory.json` | Le workflow n8n complet qui automatise la generation de 10 variantes de miniatures en serie. |

## Utilisation rapide

### Option 1 : Prompt manuel (Gemini)

1. Ouvre [Gemini](https://gemini.google.com)
2. Uploade ta photo de reference
3. Copie le prompt depuis `prompt-skeleton.md`
4. Remplace les sections entre `[CROCHETS]`
5. Genere — relance pour des variantes

### Option 2 : Workflow n8n (automatise)

1. Importe `youtube-thumbnail-factory.json` dans ton instance n8n
2. Configure tes credentials :
   - **OpenRouter** — pour le LLM qui genere les 10 prompts
   - **Airtable** — pour stocker les prompts et resultats
   - **Supabase** — pour stocker les images generees
   - **HTTP Auth** — pour les appels API Gemini
3. Lance le workflow avec tes keywords + photo de reference

## Les 3 variables qui changent tout

Tu peux garder 90% du prompt identique et juste modifier :

- **TASK** — ton concept visuel (le sujet de ta miniature)
- **HERO ELEMENT** — l'element central qui capte l'attention
- **POSE** — l'expression et la posture du personnage

Le reste (lighting, background, composition) reste stable = ta charte visuelle.

## Palette de couleurs

| Couleur | Hex | Utilisation |
|---------|-----|-------------|
| Navy | `#011638` | Background |
| Violet | `#9D4F9E` | Rim light gauche, glow, accents |
| Blanc | `#EEF0F2` | Texte, highlights |
| Cyan | — | Rim light droite |

## Credits

Systeme cree par [L'Atelier de l'Automatisation](https://www.youtube.com/@FrancoisALA)

Tu veux automatiser la generation de miniatures en serie ? [Prends rendez-vous](https://calendly.com/latelierautomatisation/15min)
