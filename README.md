# Agent IA pour générer un projet dbt + LookML

![dbt](https://img.shields.io/badge/dbt-Core-FF694B?logo=dbt&logoColor=white)
![Looker](https://img.shields.io/badge/Looker-LookML-4285F4?logo=looker&logoColor=white)
![Claude Code](https://img.shields.io/badge/Agent-Claude_Code-D97757)

Expérimentation : peut-on confier à un agent IA la première version d'un projet BI, de l'expression de besoin au modèle sémantique ?

## Principe

Deux skills d'agent (Claude Code) s'enchaînent :

| Skill | Entrée | Sortie |
|---|---|---|
| [`skills/dbt-gen`](skills/dbt-gen/SKILL.md) | Exigences métier (page Notion ou texte libre) | Projet dbt complet : sources, staging, intermediate, marts, `schema.yml`, tests |
| [`skills/bi-gen`](skills/bi-gen/SKILL.md) | Le projet dbt généré | Vues et explores LookML alignés sur les marts, puis push sur GitHub |

Les skills imposent les conventions d'une équipe Analytics Engineering : nommage `stg_` / `int_` / `fct_` / `dim_` / `mart_`, clés de substitution, couches `01_core`, `02_enriched`, `03_consumption`, tests `dbt_utils` et `dbt_expectations`, interdiction d'inventer une exigence non validée.

## Contenu

```
skills/                 # instructions des deux agents
dbt_project/            # sortie brute de l'agent sur un cas e-commerce (ShopMetrics)
looker_project/         # vues et explores LookML générés
```

## Ce que l'expérience montre

- L'agent produit en quelques minutes une structure en couches crédible, avec documentation et tests.
- La sortie brute garde des incohérences à relire : deux versions du modèle `int_orders_enriched` coexistent et certains marts ne pointent pas sur les mêmes colonnes. Elles sont laissées volontairement pour montrer la limite.
- Conclusion : l'agent accélère l'amorçage, mais la revue humaine (`dbt build`, tests, lecture du lineage) reste indispensable avant toute mise en production.

---
Virgile Gasnier · Analytics Engineer · [Portfolio](https://slyzze.github.io)
