---
name: sourcer-prospects
description: Workflow guidé de prospection multi-secteurs Data.gouv (avec effectifs INSEE) + enrichissement 4 sources vérifiées (ADEME RGE, Agence Bio, Maps, Site web) + inscription campagne.
---

Pilote une session complète de sourcing et d'enrichissement :
1. Si le secteur, la zone (département/ville) ou la taille d'entreprise (effectif salarié) ne sont pas précisés, pose 3 questions courtes en une seule fois.
2. Lance la recherche officielle multi-secteurs / multi-NAF via `crm_rechercher_entreprises_datagouv` (ou `crm_rechercher_mairies_datagouv` / `crm_rechercher_marches_publics_datagouv` pour le secteur public).
3. Après validation rapide de la liste, importe/inscris les prospects (`crm_sourcer_et_inscrire_campagne` ou `crm_creer_prospect`), puis lance l'enrichissement croisé 4 sources (`crm_enrichir_contact_prospect`) et affiche le bilan : emails vérifiés, mobiles WhatsApp 1-clic et sources trouvées.
