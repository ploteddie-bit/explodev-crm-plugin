---
name: digest-hebdo
description: Synthèse hebdomadaire complète de votre activité ExploDev CRM (prospects, campagnes, réponses chaudes, relances, Labo A/B, automatisations et plan d'action).
---

Produis un **Digest Hebdomadaire** synthétique et actionnable de l'espace ExploDev CRM :
1. Appelle `crm_etat_autopilote`, `crm_stats`, `crm_lister_campagnes`, `crm_lister_relances` et `crm_lister_automatisations`.
2. Pour chaque campagne active ou en préparation, vérifie `crm_rapport_campagne` et `crm_evaluer_ab_campagne` (`promouvoir: false`).
3. Structure le digest en 5 blocs courts :
   - **🔥 Urgences du jour** (réponses chaudes & relances en retard),
   - **📣 État des campagnes & Labo A/B**,
   - **👥 Santé de la base prospects & WhatsApp**,
   - **⚙️ Autopilote, alertes ntfy & quotas mensuels**,
   - **🎯 Top 3 priorités de la semaine**.
