# PokéBrawl

**Pokémon Battle Royale** — jeu de combat tour-par-tour pour 2 à 5 joueurs locaux (même machine).  
Stack : HTML/CSS/JS vanilla, zéro dépendance, un seul fichier `index.html` (~4 600 lignes).

---

## Lancer le jeu

Ouvrir `index.html` dans un navigateur moderne. Aucune installation, aucun serveur.

---

## Fonctionnalités

### Configuration de partie
- **2 à 5 joueurs** — humains ou IA (toggle par joueur)
- Chaque joueur nomme son équipe et choisit **6 Pokémon** (+ 1 slot fusion)
- Saisie par nom français ou anglais avec suggestions auto-complète (fuzzy search + Levenshtein)
- **Team presets** — sauvegarde des 3 dernières parties + presets nommés (localStorage)
- Génération complète : **Gen 1–9** via PokeAPI (GraphQL arrière-plan, limite 809 par défaut)

### Équipe & draft
- **Pokémon buildé automatiquement** : stats Lv 100, IVs aléatoires, nature optimale, capacité préférée, talent utile, item aléatoire
- **Starter désignable** (slot de départ au combat)
- **Slot 7 = réserve fusion** — Pokémon non-combattant, utilisé uniquement pour la fusion
- **Shinies** — 35 % de chance, +10 % stats
- **5 items** : Restes, Bandeau Choix, Lunettes Choix, Orbe Vie, Ceinture Force
- Reroll individuel de Pokémon ou d'item par slot
- Réorganisation des slots (◀▶) et affichage des IVs

### Phase de review
- Aperçu de toutes les équipes côte à côte avant le combat
- **Draft de pouvoirs spéciaux** — chaque joueur choisit 1 pouvoir parmi plusieurs :
  - Frappe en premier ce tour
  - Immunité aux dégâts ce tour
  - Vol d'un item adverse
  - Heal 25 % PV
  - Boost Speed ×1.5
  - et autres

### Combat
- **Tour-par-tour** — ordre déterminé par la vitesse (Speed), critiques inclus
- **Tableau des types complet** (Gen VI+, 18 types)
- **STAB**, efficacité, immunités de talent appliqués
- **Méga-évolutions** — déclenchées en cours de combat si éligible
- **Fusion de Pokémon** — fusionne le starter avec le Pokémon en réserve (slot 7) ; sprite via Pokémon Infinite Fusion API
- **Statuts** : Brûlure, Poison, Paralysie, Gel, Sommeil
- **Météo** (rotation automatique) : Soleil, Pluie, Grêle, Tempête de sable
- Buff cumulatif si Pokémon allié éliminé (death buff)
- Animations : attaque, esquive, KO (3D flip + shockwave), critique, entrée splash, fusion cinématique

### UI combat
- Layouts positionnés selon le nombre de joueurs (1v1 face-à-face, triangle 3J, carré 4J, pentagone 5J)
- Barre PV colorée (vert → orange → rouge)
- File de tour visible
- Panneau équipes (tous les joueurs)
- Journal de combat (log coloré par événement)
- Tour indicator animé + marqueur flottant sur le Pokémon actif
- Bouton roue des types (chart modal)

---

## Architecture

```
index.html          ← tout le projet (~4 600 lignes)
├── <style>         ← CSS variables + design system (dark navy + or/rouge)
├── HTML screens    ← #setup-screen, #draft-screen, #review-screen, #battle-screen
└── <script>
    ├── Type chart (Gen VI+ 18 types)
    ├── Game state
    ├── PokeAPI layer (fetch + queue)
    ├── Stat calc (Lv 100, IVs, natures, EV)
    ├── Natures, Abilities, Items
    ├── Mega evolutions
    ├── Team presets (localStorage)
    ├── Setup render + team builder
    ├── Draft phase
    ├── Review phase
    ├── Battle engine (turn order, moves, weather, status, fusion, mega)
    ├── Animations helpers
    └── Result screen
```

---

## Design system

| Variable | Valeur |
|---|---|
| `--bg` | `#1a1a2e` |
| `--bg-2` | `#16213e` |
| `--bg-3` | `#0f1626` |
| `--accent` | `#e94560` (rouge Pokéball) |
| `--accent-2` | `#f5a623` (or) |
| `--txt` | `#f1f1f1` |
| `--muted` | `#9aa3b2` |
| `--ok` | `#2ecc71` |
| `--bad` | `#e74c3c` |
| `--border` | `#2a2f4a` |
| Fonts | Orbitron (titres) · Press Start 2P (pixel) · system-ui (corps) |

---

## Sources de données

| Source | Usage |
|---|---|
| `https://pokeapi.co/api/v2/` | Stats, moves, abilities, sprites |
| `https://raw.githubusercontent.com/fanzeyi/pokemon.json/master/pokedex.json` | Index noms français ↔ anglais |
| `https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/{id}.png` | Sprites |
| `https://raw.githubusercontent.com/Aegide/custom-fusion-sprites/main/CustomBattlers/{head}_{body}.png` | Sprites fusion |

---

## Limites connues

- Local uniquement — pas de réseau, pas de multijoueur en ligne
- IA binaire : humain ou bot, pas de niveaux de difficulté
- Pas de sauvegarde de partie en cours
- Génération limitée à 809 Pokémon par défaut (modifiable via `POKEDEX_LIMIT`)
- Dépendance PokeAPI (nécessite internet au lancement pour charger les équipes)

---

## Historique des commits notables

| Commit | Feature |
|---|---|
| `d35167c` | Team presets — sauvegarde auto + presets nommés |
| `4330d80` | Écran de review intermédiaire (team-review avant combat) |
| `619d6c0` | Remplacement des emojis par icônes SVG inline |
| `4c8e88c` | Merge : card-flip, all-gen, météo |
| `7b122f1` | audit.md — état des lieux PokéTFT + PokeBrawl |
