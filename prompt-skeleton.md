# 🎨 Squelette de Prompt — Miniatures YouTube avec l'IA

> Le système exact que j'utilise pour créer toutes les miniatures de ma chaîne avec Nano Banana 2 (Gemini).
> Copie, adapte les variables, colle dans Gemini. Résultat en 3 secondes.

---

## Comment utiliser ce template

1. **Ouvre [Gemini](https://gemini.google.com)** (le mode par défaut utilise Nano Banana 2)
2. **Copie le prompt ci-dessous**
3. **Remplace les sections entre `[CROCHETS]`** avec ton concept
4. **Colle dans Gemini** et génère
5. **Relance le même prompt** pour obtenir des variantes — la structure garantit la cohérence

### Les 3 variables qui changent tout

Tu peux garder 90% du prompt identique et juste modifier :

- **TASK** → ton concept visuel (le sujet de ta miniature)
- **HERO ELEMENT** → l'élément central qui capte l'attention (objet, effet, texte)
- **POSE** → l'expression et la posture du personnage

Le reste (lighting, background, composition) reste stable = ta charte visuelle.

---

## Le Prompt

```
# ROLE:
You are a World-Class YouTube Thumbnail Designer & CTR Strategist.
You specialize in "High-Gloss" Tech aesthetics, mastering the balance
between vibrant lighting and clean readability.

Resolution: 1280 x 720 pixels

---

# TASK:
[DÉCRIS TON CONCEPT VISUEL ICI. Sois précis sur la scène, l'ambiance
et le message. Exemple : "Create a dramatic thumbnail showing a
confident man presenting a wall of floating holographic screens" ou
"...standing in front of a massive Excel spreadsheet that's cracking
apart into digital particles."]

---

# 1. CHARACTER & SKIN PHYSICS (CRITICAL):
* **Reference:** Use the provided photos as the anatomical base.
* **Pose:** [CHOISIS UNE POSE. Exemples : "Arms crossed, slight smirk"
  / "One hand gesturing toward the hero element" / "Leaning forward
  with a knowing expression"]
* **Skin Texture:** Hyper-realistic but "polished." Healthy skin with
  detailed pores, avoiding the "plastic AI" look.
* **Natural Tones:** KEEP skin tones natural (beige/tan). DO NOT
  oversaturate the face with red or heavy orange.
* **Eyes:** Crystal clear, bright iris, white sclera, with sharp
  reflections (catchlights). Looking straight at camera.

---

# 2. ADVANCED LIGHTING SETUP (THE "POP" FACTOR):
* **Multi-Source Lighting:** NEVER use flat lighting.
* **Key Light:** Soft, bright light hitting the center of the face
  for perfect visibility.
* **Dual Rim Lights (Crucial):** Purple (#9D4F9E) rim light on the
  left side. Cyan rim light on the right side. Sharp colored edges
  along face, neck, and shoulders for powerful 3D separation.
* **Specular Highlights:** Subtle, shiny highlights on forehead, nose
  bridge, and cheekbones — premium luminous look (not sweaty).
* **Hero Element Glow:** [DÉCRIS COMMENT TON ÉLÉMENT CENTRAL ÉCLAIRE
  LE PERSONNAGE. Exemple : "The floating screens emit a soft purple
  (#9D4F9E) glow that casts subtle reflections on the character's
  shoulders and hair edges."]

---

# 3. HERO ELEMENT (KEY VISUAL):
[DÉCRIS L'ÉLÉMENT CENTRAL DE TA MINIATURE EN DÉTAIL.
C'est la section la plus importante après le lighting.

Inclus :
- CE QUE C'EST (objet, effet, texte flottant, etc.)
- COMMENT ÇA SE COMPORTE (particules, glow, mouvement impliqué)
- LES COULEURS (utilise tes couleurs de charte)
- L'ÉCHELLE (ça doit remplir le fond, pas être subtil)

Exemple :
"8-10 YouTube thumbnails fanned out like a deck of cards behind the
character. Each thumbnail is different — varied styles and colors.
Subtle purple (#9D4F9E) edge glow on each. Front-most is sharp,
back ones gradually blur for depth."]

---

# 4. BACKGROUND (STRICT):
* **Deep dark background** — near black with subtle dark navy
  (#011638) gradient.
* **The hero element IS the background.** Nothing else needed.
* **NO busy or cluttered elements.**
* **Depth:** Heavy blur on the furthest elements. Closest elements
  (near character) are sharp.

---

# 5. COMPOSITION & COLOR:
* **Character position:** Slightly left of center, ~35-40% of frame.
* **Hero element:** Fills the right side and wraps behind the character.
* **Color palette:** Deep dark background (#011638) vs. Purple/Cyan
  rim lights on character vs. [TA COULEUR D'ACCENT] glowing elements.
* **NO TEXT on the thumbnail** (sauf si le texte EST ton hero element).
* **Contrast:** Maximum value difference between the lit face (bright)
  and the dark background.
* **Avoid bottom-right corner** — YouTube timestamp covers it.

---

# NEGATIVE CONSTRAINTS:
* NO flat lighting.
* NO messy or noisy background elements.
* NO oversaturated red skin.
* NO "blown out" whites.
* NO text overlay (sauf si intentionnel dans le hero element).
* NO cartoonish effects — keep it cinematic and premium.

---

# GOAL:
[RÉSUME L'IMPRESSION GLOBALE EN 2-3 PHRASES.
Que doit comprendre le viewer en 0.5 seconde ?
Quelle émotion ? Quel message ?

Exemple : "The viewer instantly understands: speed, volume, and
quality. The vibe is premium, fast, and impossible — like a cheat
code for content creation."]
```

---

## Palette de couleurs

| Couleur | Hex | Utilisation |
|---------|-----|-------------|
| Navy | `#011638` | Background |
| Violet | `#9D4F9E` | Rim light gauche, glow, accents |
| Blanc | `#EEF0F2` | Texte, highlights |
| Cyan | — | Rim light droite |

Tu peux remplacer le violet et le cyan par tes propres couleurs de charte.

---

## Pourquoi chaque section existe

| Section | Ce qu'elle déclenche dans le modèle |
|---------|-------------------------------------|
| **ROLE** | Cadre le style global. Sans ça, le modèle génère du générique. |
| **TASK** | Définit le concept. C'est le brief créatif. |
| **CHARACTER** | Contrôle le réalisme du visage et de la peau. Sans les instructions "skin physics", tu obtiens du plastique. |
| **LIGHTING** | C'est 80% du résultat. Le dual rim light crée la séparation 3D. Sans ça, ton personnage est collé au fond. |
| **HERO ELEMENT** | L'élément qui capte l'œil. C'est ce qui différencie ta miniature de toutes les autres. |
| **BACKGROUND** | Force le fond sombre = contraste max = lisibilité mobile. |
| **COMPOSITION** | Positionne les éléments. Personnage à gauche, hero à droite = lecture naturelle (gauche → droite). |
| **NEGATIVE** | Empêche les erreurs classiques de l'IA : peau rouge, fond brûlé, texte flou, effets cartoon. |
| **GOAL** | Donne au modèle l'intention émotionnelle. Change le "ton" de l'image. |

---

## Tips

- **Relance le même prompt** pour des variantes. La structure garantit la cohérence, le modèle apporte la diversité.
- **Nano Banana 2 rend le texte proprement.** Si tu veux du texte dans ta miniature, ajoute-le dans le HERO ELEMENT avec la typo, la taille et la couleur exactes.
- **Uploade ta photo de référence** dans Gemini avant de coller le prompt. Le modèle maintient ton identité visuelle.
- **Teste en 3 itérations.** Prompt → résultat → ajuste une variable → relance. 10 secondes par itération.

---

## Crédits

Système créé par [L'Atelier de l'Automatisation](https://www.youtube.com/@FrancoisALA)

Tu veux automatiser la génération de miniatures en série ? → [Prends rendez-vous](https://calendly.com/latelierautomatisation/15min)