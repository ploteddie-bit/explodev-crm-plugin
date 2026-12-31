---
name: sante-prospects
description: Audit complet de la santé de votre base prospects ExploDev CRM (sans-email, SIREN manquants, doublons, relances en retard, couverture WhatsApp) avec plan de nettoyage.
---

Exécute un audit santé complet de la base prospects ExploDev CRM :
1. Appelle `crm_stats` (FR et ES) et `crm_lister_relances`.
2. Appelle `crm_chercher_prospects` (`limit: 100`) pour mesurer :
   - le nombre de fiches avec email, avec mobile WhatsApp (`06`/`07`), et sans aucun contact direct,
   - le nombre de fiches sans `siren` ou sans `effectif_estime`,
   - les doublons potentiels (même nom ou même email/téléphone).
3. Présente un tableau synthétique clair et propose les 2–3 actions 1-clic recommandées (`crm_extraire_emails_notes`, `crm_enrichir_contact_prospect`, `crm_enrichir_effectif_prospect`, `crm_fusionner_prospects`) sans modifier la base avant confirmation.
