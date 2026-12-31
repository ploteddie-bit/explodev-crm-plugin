---
name: bilan-campagne
description: Rapport complet d'une campagne ExploDev CRM (KPIs, réponses chaudes, scoreboard A/B, file WhatsApp 1-clic et recommandations d'optimisation).
---

Génère le bilan de performance d'une campagne ExploDev CRM :
1. Identifie la campagne cible (`crm_lister_campagnes` si besoin).
2. Appelle en parallèle :
   - `crm_rapport_campagne`,
   - `crm_verifier_reponses_campagne`,
   - `crm_evaluer_ab_campagne` (`promouvoir: false`),
   - `crm_generer_file_whatsapp_campagne`.
3. Restitue un bilan clair : inscrits, envoyés, taux de réponse %, rebonds, STOP %, classement des variantes A/B (et si un gagnant est prêt à être promu), nombre de prospects joignables sur WhatsApp 1-clic, et 3 actions concrètes à mener maintenant.
