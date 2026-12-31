---
name: prospection-locale
description: Sourcer et enrichir des entreprises françaises/européennes sur ExploDev CRM — Data.gouv SIRENE multi-secteurs & effectifs INSEE, Mairies, BOAMP/MAPA, Google Maps, et enrichissement croisé 4 sources (ADEME RGE, Agence Bio, Maps Place Details, crawler anti-SSRF).
---

# Prospection Locale & Enrichissement 4 Sources

Utilise ce skill quand l'utilisateur veut **trouver de nouveaux clients**, cibler plusieurs métiers/codes NAF, filtrer par taille d'entreprise (effectif salarié) ou compléter des fiches sans email/téléphone.

## Procédure recommandée
1. **Cadrer le besoin** (si non précisé) : secteur(s) ou codes NAF, zone (département/ville/rayon), taille d'entreprise (`effectif_min`/`effectif_max` ou `PME`/`ETI`/`GE`), pays (`FR` ou `ES`).
2. **Sourcing officiel** :
   - Entreprises B2B/artisans : `crm_rechercher_entreprises_datagouv` (multi-secteurs `secteurs: [...]`, multi-NAF `codes_naf: [...]`, `effectif_min`/`effectif_max`) ou directement `crm_sourcer_et_inscrire_campagne` pour créer les fiches avec SIREN/NAF/effectif et les inscrire.
   - Collectivités : `crm_rechercher_mairies_datagouv`.
   - Marchés publics : `crm_rechercher_marches_publics_datagouv` (option `mapa_uniquement: true` < 50 k€).
   - **Signaux chauds BODACC** : `crm_rechercher_bodacc_signaux` (créations, rachats de fonds, changements de dirigeant par département — timing idéal).
   - **Annuaires spécialisés à contacts directs** : `crm_rechercher_annuaires_specialises` (`source`: `education` avec emails/tél. directs, `formation` Qualiopi DGEFP, `associations` RNA, `sante_finess`).
   - **Sourcing local France, Espagne & Europe sans quota** : `crm_rechercher_openstreetmap` (Overpass : hôtels, campings, restaurants, artisans, garages, santé, immobilier).
   - Commerces locaux / avis Google : `crm_recherche_google_maps`.
3. **Enrichissement croisé automatique** *(Data.gouv SIRENE ne contient pas d'email/tél)* :
   - Lancer `crm_enrichir_contact_prospect` (par `prospect_id` ou en lot `limite: 5..8`) : croise **ADEME RGE → Agence Bio → Google Maps Place Details → scan anti-SSRF du site web** (accueil + liens contact/mentions/CGV) et journalise la source vérifiée.
   - Compléter si besoin les effectifs manquants avec `crm_enrichir_effectif_prospect`.
4. **Sauvetage WhatsApp 1-clic** :
   - Pour les artisans sans email mais avec mobile `06`/`07`, générer la file via `crm_generer_file_whatsapp_campagne`.

## Garde-fous
- Toujours respecter la séparation `pays="FR"` / `pays="ES"`.
- Ne jamais inventer d'email ni stocker des coordonnées uniquement dans une note : utiliser `crm_modifier_prospect`.
