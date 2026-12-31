---
name: pilotage-automatisations
description: Piloter l'autopilote, les rapports quotidiens ntfy à 20h, les alertes mobiles sur réponse chaude et les quotas mensuels sur ExploDev CRM.
---

# Pilotage Autopilote, Alertes ntfy & Santé

Utilise ce skill pour **configurer l'autopilote**, programmer des alertes mobiles `ntfy`, vérifier les réponses entrantes ou auditer les quotas et l'état de l'espace.

## Workflows clés
1. **État global & santé** : `crm_etat_autopilote` et `crm_verifier_sante` (campagnes actives, réponses chaudes, quotas mensuels IA/Maps/Emails, études RAG actives).
2. **Automatisations sous-marines** :
   - Lister l'existant : `crm_lister_automatisations`.
   - Programmer un **compte rendu quotidien à 20h00 (Paris)** (incluant le bilan + promotions auto du Labo A/B) : `crm_programmer_automatisation` avec `kind: "ntfy_daily_report"`, `heure_paris: 20`, `minute_paris: 0`, `ntfy_topic`.
   - Programmer une **alerte instantanée sur réponse prospect** : `kind: "ntfy_reply_alert"`.
   - Supprimer une automatisation obsolète : `crm_supprimer_automatisation`.
3. **Changement de mode de campagne** :
   - `crm_piloter_autopilote` (`pause` | `test` bac à sable | `semi-auto` | `auto` | `terminee`),
   - `crm_reactiver_campagne` pour réarmer à S1 uniquement les contacts sans réponse (jamais les répondus/RDV/STOP),
   - `crm_executer_cycle_campagne` (`dry_run: true` recommandé avant toute exécution réelle).
4. **Suivi des retours entrants** : `crm_verifier_reponses_campagne` (réponses, rebonds, STOP relevés automatiquement en OAuth2 Gmail/Microsoft ou IMAP TLS 993).
