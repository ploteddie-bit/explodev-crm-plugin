---
name: automatisations-comportementales
description: Créer, simuler et piloter les automatisations comportementales basées sur les événements de contact (ouvertures, clics, rebonds, réponses, absence de réponse) sur ExploDev CRM.
---

# Automatisations comportementales & Bus d'événements

Utilise ce skill pour **concevoir, simuler puis activer** des règles comportementales sur ExploDev CRM, ou pour **consulter l'historique d'événements** d'un contact.

## Règles de sécurité & Verrou Humain
- **Mode `simulation` obligatoire par défaut** : toute nouvelle règle (issue d'une des 23 recettes `RECETTES_B2B` ou personnalisée) démarre en `simulation`.
- **Simulation obligatoire avant activation** : toujours lancer `crm_simuler_automatisation` (fenêtre 14 j par défaut, max 90 j, lecture seule, zéro e-mail exposé dans les exemples) avant de proposer une activation.
- **Scopes OAuth / MCP** :
  - `crm:prepare` : autorise la création d'une règle en mode `simulation`, la simulation (`crm_simuler_automatisation`) et la lecture des événements (`crm_lister_evenements_contact`). **Refuse** `activer: true`.
  - `crm:write` : requis pour activer (`activer: true`) une règle, avec traçabilité (`active_par_user_id`, `active_at`).
- **Aucun envoi direct depuis le moteur** : l'action `AvancerEtapeSuivante` rend uniquement l'étape suivante éligible dans le pipeline existant (statut de la campagne `pause`/`test`/`auto`, quotas, warm-up, fenêtres horaires et verrou humain restent souverains).
- **Garde-fous prioritaires** :
  - **STOP / opt-out / `global_do_not_contact` / liste Robinson** toujours prioritaires (seuls le retrait de campagne ou la mise en pause sont autorisés).
  - Plafond anti-boucle : `max_actions_par_contact_jour` (3 par défaut).
  - Idempotence : contrainte `UNIQUE (regle_id, contact_event_id)` sur `regles_executions`.
  - Rétention RGPD : purge automatique des `contact_events` après **13 mois**.

## Nouveaux déclencheurs, actions & KPI latence (Lot 89 bis)
- **Déclencheur `SignalEntreprise`** : réagit aux signaux BODACC (`company_signal_bodacc`) sur les prospects partageant le même SIREN (`trouver_prospects_par_siren`), avec déduplication sur 30 jours.
- **Actions ajoutées** :
  - `ChangerCampagne` : transfère le prospect vers une campagne cible du même tenant via `inscrire_prospects_campagne` (liste Robinson, opt-out et doublons prioritaires, `est_action_envoi == true`).
  - `RechercherAutreEmail` : génère uniquement des propositions soumises à **revue humaine** (aucune écriture directe sur la fiche prospect).
- **Événement personnalisé (`custom_event`)** : `crm_enregistrer_evenement_contact` enregistre un événement métier côté contact (scope `crm:prepare`, validation regex du nom, payload ≤ 2 Ko, rate limit).
- **KPI Latence (`stats_latence_regles`)** : affiche uniquement la latence réelle mesurée entre événement et exécution ; ne jamais afficher ou inventer de valeur estimée.

## Workflows clés
1. **Explorer ou enregistrer les événements d'un contact** : `crm_lister_evenements_contact` (chronologie des `contact_events` et exécutions de règles liées, limite 50) et `crm_enregistrer_evenement_contact` (événement personnalisé `custom_event`).
2. **Créer une règle depuis une recette ou sur-mesure** : `crm_creer_automatisation_comportementale` (avec `recette_code` parmi les 23 recettes B2B ou couple `declencheur` / `conditions` / `delai_minutes` / `actions`).
3. **Simuler avant d'activer** : `crm_simuler_automatisation` pour mesurer l'impact réel sur les événements passés sans aucune écriture.
4. **Piloter via l'interface** : page `/automatisations` (galerie des 23 recettes, constructeur vertical Déclencheur → Conditions → Délai → Actions, KPI latence réelle, activation confirmée, pause/suppression) et onglet A/B des campagnes (promotion automatique du gagnant A/B `ab_auto_promotion`).
