---
name: drupal-obsidian
description: Use when mapping a Drupal 10/11 project architecture into an Obsidian vault for living documentation: extracting Content Types, Paragraphs, Fields, Views, Migrations, Workflows, and SDC Components from config/sync YAML into linked Markdown notes with Dataview queries for architecture audits, dependency graphs, and coverage reports. Includes Python extraction script, vault structure, wikilinks mapping, and graphify integration for interactive knowledge graphs.
---

# Drupal → Obsidian Architecture Mapping

## Overview

Ce skill transforme la configuration Drupal (`config/sync/*.yml`) en un **vault Obsidian vivant** : chaque Content Type, Paragraph, champ, template Twig et hook devient une note liée. Le résultat est une cartographie de l'architecture explorable en Graph View et requêtable avec Dataview — puis transformable en graphe interactif via le skill `graphify`.

## La Chaîne Complète

```
config/sync/*.yml
      ↓ (scripts/extraction.py ou drush)
Obsidian Vault (notes .md avec frontmatter + [[wikilinks]])
      ↓ (Graph View + Dataview)
Architecture vivante + Audit automatisé
      ↓ (skill graphify)
HTML Knowledge Graph interactif + Rapport d'audit
```

## Quick Decision Table

| Besoin | Outil | Référence |
|--------|-------|-----------|
| Extraire les Content Types en notes | Script Python → `type: content_type` | [extraction.md](extraction.md) |
| Extraire les Paragraphs en notes | Script Python → `type: paragraph` | [extraction.md](extraction.md) |
| Extraire les Fields (storage + instances) | Script Python → `type: field_storage/field_instance` | [extraction.md](extraction.md) |
| Extraire les Views en notes | Script Python → `type: view` | [extraction.md](extraction.md) |
| Extraire les Workflows (Content Moderation) | Script Python → `type: workflow` | [extraction.md](extraction.md) |
| Extraire les Migrations en notes | Script Python → `type: migration` | [extraction.md](extraction.md) |
| Extraire les SDC Components en notes | Script Python → `type: sdc_component` | [extraction.md](extraction.md) |
| Extraire les Drupal Recipes | Script Python → `type: recipe` | [extraction.md](extraction.md) |
| Organiser les dossiers du vault | Architecture vault | [vault-structure.md](vault-structure.md) |
| Template note Content Type | Frontmatter + champs + wikilinks | [note-templates.md](note-templates.md) |
| Template note Paragraph | Frontmatter + champs utilisés dans | [note-templates.md](note-templates.md) |
| Template note Migration | Frontmatter + source/destination | [note-templates.md](note-templates.md) |
| Template note Workflow | États, transitions, entités concernées | [note-templates.md](note-templates.md) |
| Template note SDC Component | Props, slots, content types | [note-templates.md](note-templates.md) |
| Template note pour un champ réutilisable | Frontmatter + backlinks | [note-templates.md](note-templates.md) |
| Template note pour un template Twig | Frontmatter + mapping config | [note-templates.md](note-templates.md) |
| Lier entités ↔ champs ↔ templates | Wikilinks bidirectionnels | [wikilinks-mapping.md](wikilinks-mapping.md) |
| Paragraphs sans template Twig | Dataview → `#paragraph` sans backlink template | [dataview-queries.md](dataview-queries.md) |
| Champs critiques (utilisés partout) | Dataview → backlinks count | [dataview-queries.md](dataview-queries.md) |
| Migrations non documentées | Dataview → `#migration` sans description | [dataview-queries.md](dataview-queries.md) |
| Coverage de tests par module | Dataview → modules sans `#test` lié | [dataview-queries.md](dataview-queries.md) |
| Templates orphelins (plus de Content Type) | Dataview → `#twig_template` sans outlink | [dataview-queries.md](dataview-queries.md) |
| Dashboard santé du vault | Dataview → comptages par type | [dataview-queries.md](dataview-queries.md) |
| Tableau Entity Reference → Taxonomies | Dataview query | [dataview-queries.md](dataview-queries.md) |
| Générer un knowledge graph interactif | skill `graphify` | [graphify-integration.md](graphify-integration.md) |
| Visualiser le flux de données Config → Twig | Canvas Obsidian | [graphify-integration.md](graphify-integration.md) |
| CI/CD — mise à jour automatique du vault | Script Python + .gitlab-ci.yml | [extraction.md](extraction.md) |
| Vault Git — workflow équipe | .gitignore, merge conflicts | [vault-structure.md](vault-structure.md) |

## Typage des Notes — Frontmatter Standard

Chaque note du vault utilise `type:` en frontmatter pour que Dataview puisse filtrer :

```
type: content_type   → Content Types (node.type.*)
type: paragraph      → Paragraphs (paragraphs.paragraphs_type.*)
type: taxonomy       → Vocabulaires (taxonomy.vocabulary.*)
type: media          → Types Media
type: field_storage  → Stockages de champs (field.storage.*)
type: field_instance → Instances de champs (field.field.*)
type: view_display   → Modes d'affichage (core.entity_view_display.*)
type: twig_template  → Templates .html.twig
type: view           → Views (views.view.*)
type: hook           → Hooks PHP
type: service        → Services Drupal
type: workflow       → Workflows éditoriaux
```

## Anti-Patterns

| ❌ À ne pas faire | ✅ Bonne pratique | Raison |
|------------------|------------------|--------|
| Tout extraire en une note géante | Une note par entité | Backlinks et Graph View inutilisables |
| Wikilinks vers des notes inexistantes | Créer la note cible ou utiliser un tag | Graph View affiche des orphelins trompeurs |
| Frontmatter incohérent entre notes | Utiliser les templates de note-templates.md | Dataview queries échouent silencieusement |
| Régénérer le vault manuellement | Script d'extraction automatisé | Désynchronisation avec la config réelle |
| Graphify sur l'ensemble du vault sans filtre | Pré-filtrer par dossier/tag | Graphe illisible avec 200+ nœuds |

## Auto-Amélioration

- **[lessons.md](lessons.md)** — Problèmes rencontrés lors du mapping
- **[CHANGELOG.md](CHANGELOG.md)** — Historique des versions (v1.0 courante)

## See Also

- `drupal-config` — Config Management System (source des YAML)
- `drupal-core` — Entity API, Config Entities (ce qu'on mappe)
- `drupal-theming` — Templates Twig (destination du mapping)
- `graphify` — Knowledge graph interactif (visualisation finale)
- `obsidian-markdown` — Syntax Obsidian, wikilinks, callouts
