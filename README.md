# 🇫🇷 SauveMonAlternance — Guide d'installation pour étudiants

> Adaptation française de [Career-Ops](https://github.com/santifer/career-ops) — pipeline de recherche d'emploi alimenté par l'IA, configuré pour le marché français.
> Ciblé : alternance, stage, premier emploi junior — Data, IA, Business Analyst, Chef de projet digital.

---

## C'est quoi Career-Ops ?

Career-Ops transforme Claude Code en un centre de commande pour ta recherche d'emploi. Au lieu de passer des heures à adapter ton CV et rédiger des lettres de motivation, tu colles une URL d'offre et le système :

- **Évalue** le match avec ton profil (score A-F sur 10 dimensions)
- **Génère** un CV PDF ATS-optimisé adapté à l'offre
- **Rédige** une lettre de motivation personnalisée
- **Scanne** 45+ entreprises et jobboards automatiquement
- **Tracke** toutes tes candidatures dans un tableau de bord

> ⚠️ Career-Ops ne postule **jamais** à ta place. C'est toi qui valides et tu cliques sur Envoyer. L'IA évalue et recommande, l'humain décide.

---

## Prérequis

| Outil | Version | Vérification |
|---|---|---|
| Node.js | ≥ 18 | `node --version` |
| Claude Code | dernière | `claude --version` |
| Abonnement Claude | Pro ($20/mois) ou Max | [claude.ai/settings](https://claude.ai/settings) |
| Git | any | `git --version` |

> 💡 Claude Code est **inclus** dans le plan Pro Claude — pas de frais supplémentaires.

---

## Installation (Windows)

### Étape 1 — Cloner le projet

Ouvre ton terminal et clone dans un dossier **hors de System32** :

```cmd
cd C:\Users\TON_NOM\Documents
git clone https://github.com/santifer/career-ops.git
cd career-ops
```

> ⚠️ Ne clone jamais dans `C:\Windows\System32` — c'est un dossier système protégé.

### Étape 2 — Installer les dépendances

```cmd
npm install
npx playwright install chromium
```

### Étape 3 — Vérifier l'installation

```cmd
npm run doctor
```

Tu dois voir :
```
✓ Node.js >= 18
✓ Dependencies installed
✓ Playwright chromium installed
✗ cv.md not found         ← normal, on le crée après
✗ config/profile.yml not found  ← normal, on le crée après
✗ portals.yml not found   ← normal, on le crée après
```

### Étape 4 — Installer Claude Code

```cmd
npm install -g @anthropic-ai/claude-code
```

### Étape 5 — Se connecter à Claude Code

```cmd
claude auth login
```

Un navigateur s'ouvre. Connecte-toi avec ton compte Claude Pro. Si tu vois "Build something great — You're all set up for Claude Code", c'est bon !

> 💡 Si le navigateur ne s'ouvre pas automatiquement, copie l'URL affichée dans le terminal et colle-la dans une fenêtre de navigation privée où tu es connecté à claude.ai.

---

## Configuration

### cv.md — Ton CV en Markdown

Crée un fichier `cv.md` à la **racine** du dossier `career-ops` avec ton CV complet. Voici la structure recommandée :

```markdown
# Prénom NOM

**Ton titre professionnel**
Formation en cours — École
Disponibilité : mois année

- 📍 Ville
- 📞 Numéro
- ✉️ Email
- 🔗 LinkedIn

---

## À propos
[Ton pitch en 3-4 lignes]

---

## Expériences

### Titre du poste
**Entreprise** | Période
- Mission 1 avec résultat chiffré
- Mission 2

---

## Formations
[Tes diplômes]

---

## Compétences techniques
[Tes skills organisés par catégorie]

---

## Langues
- Français : langue maternelle
- Anglais : B2
```

> 💡 Plus ton cv.md est détaillé, plus les évaluations seront précises. Inclus des chiffres et résultats concrets.

### config/profile.yml — Ton profil

```cmd
copy config\profile.example.yml config\profile.yml
```

Puis édite `config/profile.yml` avec ce format :

```yaml
candidate:
  full_name: "Prénom NOM"
  email: "ton@email.com"
  phone: "06 XX XX XX XX"
  location: "Ville, Code postal"
  linkedin: "linkedin.com/in/tonprofil"
  github: "github.com/tondepot"

target_roles:
  primary:
    - "Ton rôle cible 1"
    - "Ton rôle cible 2"
  archetypes:
    - name: "Business Analyst"
      level: "Junior / Alternant"
      fit: "primary"
    - name: "Data Analyst"
      level: "Junior / Alternant"
      fit: "secondary"

narrative:
  headline: "Ton pitch en une ligne"
  exit_story: "Ce qui te rend unique en 2-3 phrases"
  superpowers:
    - "Compétence différenciante 1"
    - "Compétence différenciante 2"
    - "Compétence différenciante 3"
  proof_points:
    - name: "Projet ou expérience marquante"
      hero_metric: "Résultat chiffré"

compensation:
  target_range: "Grille légale alternance"
  currency: "EUR"
  location_flexibility: "Paris Île-de-France"

location:
  country: "France"
  city: "Ta ville"
  timezone: "CET"
  visa_status: "Pas de visa requis"
  contract_type: "Alternance"
  rhythm: "3 semaines entreprise / 1 semaine école"
  availability: "Septembre 2026"
```

### portals.yml — Jobboards et entreprises cibles

Le fichier `portals.yml` fourni dans ce repo contient déjà une configuration française complète avec :

- **8 jobboards** : Welcome to the Jungle, LinkedIn, Indeed, Jooble, Hellowork, Apec, Alternance.fr, L'Étudiant
- **45+ entreprises** : Banque, Conseil/ESN, Assurance, Télécoms, Retail, Énergie, Startups IA
- **20 requêtes de recherche** ciblées alternance Data/IA

```cmd
copy portals_fr.yml portals.yml
```

---

## Utilisation

Lance Claude Code dans le dossier career-ops :

```cmd
cd C:\Users\TON_NOM\Documents\career-ops
claude
```

### Commandes principales

```
/career-ops                        → Voir toutes les commandes
/career-ops {URL d'une offre}      → Pipeline complet (évaluation + CV + tracker)
/career-ops scan                   → Scanner tous tes jobboards
/career-ops pipeline               → Évaluer les offres trouvées
/career-ops tracker                → Voir ton tableau de bord candidatures
/career-ops pdf                    → Générer un CV PDF ATS-optimisé
/career-ops oferta                 → Évaluation rapide sans PDF
/career-ops contacto               → Message LinkedIn de prise de contact
/career-ops deep                   → Recherche approfondie sur une entreprise
/career-ops batch                  → Évaluer plusieurs offres en parallèle
```

### Workflow recommandé

```
1. /career-ops scan          → trouve les offres
2. /career-ops pipeline      → évalue toutes les offres (score A-F)
3. Filtre les offres > 3.5/5
4. /career-ops {URL}         → pipeline complet sur les meilleures
5. Relis le CV et la lettre générés
6. Postule manuellement
7. /career-ops tracker       → suis tes candidatures
```

---

## Où sont les fichiers générés ?

```
career-ops/
├── reports/     ← évaluations détaillées par offre (.md)
├── output/      ← CVs PDF générés (.pdf)
├── data/        ← tracker de candidatures (.tsv, .md)
```

---

## Gestion des tokens (plan Pro)

Le plan Pro Claude ($20/mois) inclut Claude Code avec un quota qui se renouvelle toutes les **5 heures**.

Conseils pour optimiser :
- Lance `/career-ops scan` en début de session (léger)
- Lance `/career-ops pipeline` sur une session fraîche (lourd)
- Ne lance pas de batch si tu es à plus de 80% d'utilisation
- Tu peux voir ton quota en bas de l'interface Claude Code

---

## Structure du projet

```
career-ops/
├── cv.md                    ← TON CV (à créer)
├── portals.yml              ← Jobboards et entreprises cibles
├── config/
│   ├── profile.yml          ← TON profil (à configurer)
│   └── profile.example.yml  ← Modèle de référence
├── modes/                   ← 14 modes de commandes
├── reports/                 ← Évaluations générées
├── output/                  ← CVs PDF générés
├── data/                    ← Tracker candidatures
└── dashboard/               ← Interface Go (optionnel)
```

---

## Adaptation pour d'autres profils

Ce repo est configuré pour les profils **Data/IA/Business Analyst** en Île-de-France. Pour l'adapter à ton profil :

Dans Claude Code, tu peux demander directement :
- *"Adapte les archetypes pour un profil Marketing Digital"*
- *"Ajoute ces entreprises à portals.yml : [liste]"*
- *"Traduis les modes en français"*
- *"Change les requêtes de recherche pour cibler le secteur santé"*

---

## Ressources

- [Career-Ops original](https://github.com/santifer/career-ops) — repo source par @santifer
- [Claude Code docs](https://docs.anthropic.com/fr/docs/claude-code)
- [Case study de l'auteur](https://santifer.io/career-ops-system) — comment il a évalué 740+ offres

---

## Contribution

Tu as adapté ce guide pour un autre secteur ou une autre région ? Les PR sont les bienvenues !

---

## Auteur de cette adaptation

**Zainoul BALDE** — Étudiant Master 1 Data Management & IA @ Aivancity

- 🔗 [LinkedIn](https://linkedin.com/in/baldezainoul58)
- 💻 [GitHub](https://github.com/zbalde)

---

*Ce guide est une adaptation communautaire de Career-Ops. Le projet original est sous licence MIT.*
