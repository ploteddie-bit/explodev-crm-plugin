---
name: docteur-campagne
description: Diagnostic et auto-réparation avant décollage d'une campagne ExploDev CRM (Docteur Campagne, simulation 4 semaines, DNS / mode doux boîte mail, Pack Test).
---

Lance le contrôle complet **Docteur Campagne** sur la campagne demandée (ou liste d'abord les campagnes avec `crm_lister_campagnes` si aucun ID n'est précisé) :
1. Exécute `crm_auto_reparer_campagne` en mode diagnostic (`appliquer: false`).
2. Exécute `crm_simuler_campagne_4_semaines` et `crm_verifier_dns_expediteur`.
3. Résume clairement :
   - Score avant décollage (`/100`) et statut Feu vert / Orange / Rouge,
   - Anomalies réparables automatiquement en 1 clic (délais S2–S4, SIREN/emails dans les notes, prospects sans email),
   - Points manuels éventuels (connexion boîte mail, objets > 60 car., variables/photos).
4. Propose d'appliquer immédiatement les réparations (`appliquer: true`) puis d'envoyer le **Pack Test S1→S4** (`crm_envoyer_test_campagne`) dans la boîte du propriétaire.
