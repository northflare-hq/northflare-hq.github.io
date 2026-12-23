# Charte Graphique — Northflare

> Identité visuelle minimaliste, géométrique et moderne à fort contraste, conçue pour des interfaces sombres et des déclinaisons monochromes claires. Les visuels reposent sur des tracés vectoriels nets, une typographie sans-serif géométrique espacée et des accents lumineux subtils sur un fond bleu nuit profond.

---

## 1. Architecture de marque

**Northflare** est la maison mère qui fédère et héberge un écosystème d'applications logicielles indépendantes :

| Entité | Rôle | Signature chromatique | Motif associé |
| :--- | :--- | :--- | :--- |
| **Northflare** | Entreprise & plateforme mère | `#0F172A` · `#FFFFFF` · Dégradé `#FF9A3C` → `#3DDC97` | Monogramme **N-Étincelle** |
| **>AIx Studio** | Atelier IA & ingénierie de précision | `#3D86F0` · `#2CC8C8` · `#3DDC97` | Chevron terminal `>` + Montserrat / Mono |
| **LoreKeeper** | Gestion de savoir, univers & narration | `#8E5AE8` · `#A33EE6` · `#FF9A3C` | Prisme narratif + Montserrat |

### Co-branding (*by Northflare*)
Chaque application conserve sa propre identité fonctionnelle tout en partageant le socle **Northflare** (`#0F172A`, **Montserrat**, grilles nettes) et en affichant la mention discrète `by NORTHFLARE` accompagnée du monogramme **N-Étincelle** dans les écrans d'accueil, pieds de page et fenêtres *À propos*.

---

## 2. Le Monogramme « N-Étincelle » & Déclinaisons

### Anatomie du symbole
Le monogramme **N-Étincelle** (`viewBox="0 0 512 512"`) associe :
1. **Deux ailes géométriques symétriques** en angles francs à 45°, formant la structure du **N** avec un canal négatif net au centre.
2. **L'Étincelle diagonale**, un rayon effilé qui jaillit depuis le sommet inférieur gauche et traverse le cœur du monogramme jusqu'à une pointe acérée au-dessus de l'aile droite.
3. **Le dégradé signature de l'Étincelle** : il part de la pointe extérieure en **Ambre Solaire (`#FF9A3C`)**, traverse les nuances chaudes et prismatiques (**Corail `#FF5E62`**, **Magenta `#FF2D95`**, **Violet `#8E5AE8`**), passe par **Cyan (`#2CC8C8`)** et **Émeraude Menthe (`#3DDC97`)** puis se fond de façon opaque sur la couleur normale du **N** (`#FFFFFF` sur fond sombre, `#0F172A` sur fond clair).

### Fichiers disponibles (`assets/logos/`)

| Fichier | Usage recommandé | Fond |
| :--- | :--- | :--- |
| `northflare-symbol.svg` | Symbole principal avec étincelle dégradée | Sombre (`#0F172A`) |
| `northflare-symbol-light.svg` | Symbole avec ailes `#0F172A` et étincelle dégradée | Clair (`#FFFFFF`) |
| `northflare-symbol-mono-white.svg` | Version monochrome pure (impression / filigrane) | Sombre |
| `northflare-symbol-mono-dark.svg` | Version monochrome pure (documents clairs / gravure) | Clair |
| `northflare-icon.svg` | Icône d'application (`512×512`, coins arrondis `rx=112`) | Autonome |
| `favicon.svg` | Favicon navigateur (`64×64`) | Autonome |
| `northflare-lockup-horizontal.svg` | En-tête web, barre de navigation, signature email (sombre) | Sombre (`#0F172A`) |
| `northflare-lockup-horizontal-light.svg` | Documents, présentations et en-têtes clairs | Clair (`#FFFFFF`) |
| `northflare-lockup-stacked.svg` | Écrans de chargement, couvertures, affiches | Sombre (`#0F172A`) |

### Zone de protection & tailles minimales
- **Zone d'exclusion (`clearspace`)** : réserver tout autour du monogramme une marge minimale égale à la largeur d'une tige verticale du **N** (soit environ `10%` de la largeur totale du symbole).
- **Taille minimale** :
  - Symbole seul : `24 px` en numérique (`16 px` uniquement via `favicon.svg`).
  - Lockup horizontal : `140 px` de large minimum pour préserver la lisibilité de `NORTHFLARE`.

---

## 3. Palette de couleurs officielle

### Couleurs principales & accents (10 nuances)

| Couleur | Hex | Token CSS | Rôle |
| :--- | :--- | :--- | :--- |
| **Deep Midnight Navy** | `#0F172A` | `--nf-midnight-navy` | Fond sombre principal, texte sur fond clair |
| **Pure White** | `#FFFFFF` | `--nf-pure-white` | Texte & tracés à fort contraste, fond clair |
| **Mint Emerald** | `#3DDC97` | `--nf-mint-emerald` | Base intérieure du dégradé de l'Étincelle |
| **Glacier Cyan** | `#2CC8C8` | `--nf-glacier-cyan` | Accent lumineux froid, états actifs, `>AIx Studio` |
| **Electric Blue** | `#3D86F0` | `--nf-electric-blue` | Accent principal `>AIx Studio`, liens et focus |
| **Nebula Violet** | `#8E5AE8` | `--nf-nebula-violet` | Accent principal `LoreKeeper` |
| **Prismatic Purple** | `#A33EE6` | `--nf-prismatic-purple` | Accent secondaire `LoreKeeper` |
| **Plasma Magenta** | `#FF2D95` | `--nf-plasma-magenta` | Accent d'emphase ponctuel |
| **Solar Coral** | `#FF5E62` | `--nf-solar-coral` | États d'alerte, accent chaud ponctuel |
| **Solar Amber** | `#FF9A3C` | `--nf-solar-amber` | Pointe extérieure du dégradé de l'Étincelle |

### Dégradé signature de l'Étincelle
```css
background: linear-gradient(225deg, #FF9A3C 0%, #FF5E62 18%, #FF2D95 34%, #8E5AE8 50%, #2CC8C8 64%, #3DDC97 76%, #FFFFFF 94%, #FFFFFF 100%);
```
Utilisé avec parcimonie sur la pointe de l'Étincelle, les filets d'accentuation ou les indicateurs de marque — jamais en aplat de fond sur de grandes surfaces.

---

## 4. Typographie

- **Police principale** : **Montserrat** (sans-serif géométrique).
- **Police technique (optionnelle)** : **JetBrains Mono** (uniquement pour les préfixes de commande ou extraits techniques, comme le chevron `>` de `>AIx Studio`).

| Niveau | Graisse | Casse | Interlettrage (`letter-spacing`) | Usage |
| :--- | :--- | :--- | :--- | :--- |
| **Wordmark** | Bold `700` | Majuscules | `0.18em` | `NORTHFLARE` |
| **Titres Display** | ExtraBold `800` / Bold `700` | Mixte ou Majuscules | `-0.02em` | Titres de pages, sections clés |
| **Surtitres / Badges** | SemiBold `600` | Majuscules | `0.16em` | Catégories, labels `BY NORTHFLARE` |
| **Corps & UI** | Medium `500` / Regular `400` | Mixte | `0em` | Textes courants, boutons, formulaires |

---

## 5. Règles d'utilisation (À faire / À éviter)

### À faire
- Utiliser des formes géométriques franches, symétriques et épurées avec des angles nets.
- Privilégier un fond sombre bleu nuit profond (`#0F172A`) pour faire ressortir les éléments blancs (`#FFFFFF`) à fort contraste.
- Appliquer les accents lumineux avec parcimonie (dégradés subtils sur un trait ou une pointe lumineuse).
- Maintenir des grilles d'alignement propres, des marges généreuses et une typographie sans-serif géométrique en capitales espacées.
- Garantir la lisibilité des icônes et monogrammes aussi bien en version monochrome noir/blanc qu'en version accentuée.

### À éviter
- Ne pas copier littéralement la mise en page d'une planche de présentation ni ses textes de référence dans les produits finaux.
- Éviter les effets 3D réalistes, les textures chargées, les ombres portées épaisses ou les illustrations complexes.
- Ne pas saturer la composition avec des couleurs criardes hors de la palette définie.
- Ne jamais déformer, incliner, arrondir artificiellement les pointes ou recolorer l'Étincelle hors de la palette officielle.
