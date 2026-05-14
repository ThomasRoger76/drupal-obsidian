---
name: drupal-obsidian
description: Use when mapping a Drupal project architecture into an Obsidian vault, extracting config/sync YAML (node.type, field.storage, field.field, paragraphs, entity_view_display, views) into Markdown notes with wikilinks, writing Dataview queries to audit Drupal architecture, connecting Drupal entities to Twig templates and custom hooks via backlinks, or generating interactive knowledge graphs with graphify from the vault content in Drupal 8-11+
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
| Extraire tous les Content Types → notes Obsidian | Script Python | [extraction.md](extraction.md) |
| Extraire les Paragraphs → notes Obsidian | Script Python | [extraction.md](extraction.md) |
| Extraire les champs (storage + instances) | Script Python | [extraction.md](extraction.md) |
| Extraire les Views → notes Obsidian | Script Python | [extraction.md](extraction.md) |
| Organiser les dossiers du vault | Architecture vault | [vault-structure.md](vault-structure.md) |
| Template note pour un Content Type | Frontmatter + wikilinks | [note-templates.md](note-templates.md) |
| Template note pour un Paragraph | Frontmatter + wikilinks | [note-templates.md](note-templates.md) |
| Template note pour un champ réutilisable | Frontmatter + backlinks | [note-templates.md](note-templates.md) |
| Template note pour un template Twig | Frontmatter + mapping config | [note-templates.md](note-templates.md) |
| Lier entités ↔ champs ↔ templates ↔ hooks | Wikilinks bidirectionnels | [wikilinks-mapping.md](wikilinks-mapping.md) |
| Lister tous les Paragraphs sans template Twig | Dataview query | [dataview-queries.md](dataview-queries.md) |
| Identifier les champs critiques (utilisés partout) | Dataview + backlinks | [dataview-queries.md](dataview-queries.md) |
| Tableau Entity Reference → Taxonomies | Dataview query | [dataview-queries.md](dataview-queries.md) |
| Générer un knowledge graph interactif HTML | skill `graphify` | [graphify-integration.md](graphify-integration.md) |
| Visualiser le flux de données Config → Twig | Canvas Obsidian | [graphify-integration.md](graphify-integration.md) |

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
