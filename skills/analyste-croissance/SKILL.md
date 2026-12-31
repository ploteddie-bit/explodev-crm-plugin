---
name: analyste-croissance
description: Analyser les performances des campagnes ExploDev CRM — KPIs, entonnoir, scoreboard A/B + promotion des gagnants, apprentissage terrain du RAG scientifique, audit entreprise et PageSpeed.
---

# Analyste Croissance, A/B & Apprentissage RAG

Utilise ce skill pour **mesurer ce qui fonctionne vraiment**, produire un rapport clair, promouvoir les meilleures variantes A/B et enrichir l'intelligence commerciale du RAG.

## Procédure d'analyse
1. **Collecter les chiffres réels** :
   - Vue globale : `crm_stats` + `crm_etat_autopilote`,
   - Par campagne : `crm_rapport_campagne` + `crm_verifier_reponses_campagne`,
   - Labo A/B : `crm_evaluer_ab_campagne` (`promouvoir: false` pour lire le scoreboard : taux de réponse %, taux STOP %, score d'utilité `taux_reponse - 1.5 * taux_stop`, z-score).
2. **Boucle d'apprentissage terrain** :
   - Promouvoir les gagnants statistiquement significatifs (et taux STOP ≤ 5 %) via `crm_evaluer_ab_campagne` (`promouvoir: true`),
   - Enregistrer manuellement les retours qualitatifs (RDV obtenu, objection verbatim) via `crm_enregistrer_retour_science` afin que le RAG remonte les arguments qui convertissent,
   - Enrichir la base scientifique si un secteur manque de références via `crm_enrichir_rag_openalex`.
3. **Audit externe & différenciation** :
   - Évaluer la crédibilité publique via `crm_profil_entreprise_check`,
   - Auditer le site web d'un prospect ou du client via `crm_audit_pagespeed` (Performance, SEO, Accessibilité).
4. **Restitution orientée décision** : toujours conclure par **3 actions concrètes prioritaires** classées par impact (ex. variante à tester, relance chaude à appeler, canal WhatsApp à activer).
