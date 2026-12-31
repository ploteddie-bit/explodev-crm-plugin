---
name: explodev-crm
description: Guide opérationnel global d'ExploDev CRM SaaS (https://crm.explodev.dev/mcp — 112 outils MCP OAuth 2.1, isolation FORCE RLS) : prospection multi-sources, enrichissement, campagnes S1–S4, délivrabilité, pipeline, multicanal, intégrations et espaces Agence.
---

# ExploDev CRM SaaS — Guide opérationnel MCP (112 outils)

Ce plugin connecte Antigravity directement au serveur MCP SaaS **`https://crm.explodev.dev/mcp`** (Streamable HTTP + OAuth 2.1 + isolation multi-tenant RLS).

## 1. Démarrage, Profils (Particulier / Pro / Agence), Cockpit Workflow & Vérification de version
- Appeler `crm_etat_autopilote` ou `crm_verifier_sante` : retourne les KPIs, quotas mensuels, la version courante du serveur (`app_version`), le lien du plugin `.zip` (`plugin_download_url`) et le bloc `copilote_contexte`.
- **Modèle commercial en 3 Tiers (DELTOPIDE S.L. — NIF `B24976516`)** :
  - **Particulier** (`particulier`, C2B) & **Pro / Entreprise** (`pro`, B2B) : **Tier 1 gratuit** (0 €/an, sans CB) jusqu'à **2 campagnes simultanées**.
  - **Agence Marketing** (`agence`) : test gratuit jusqu'à 2 campagnes simultanées, puis forfaits annuels par virement SEPA sur facture (**Tier 2 : 10 sous-espaces clients `FORCE RLS`, 187 € HT/an l'An 1 à -60 %** ; **Tier 3 : illimité + compute/IA réel ou 0 € en BYOK, 568 € HT/an l'An 1 à -40 %**), pilotables via `/agence` ou en MCP :
    - `crm_lister_espaces_agence` — liste l'espace principal et les sous-espaces clients avec leurs quotas.
    - `crm_creer_espace_client` — crée un nouveau sous-espace client isolé sous `FORCE RLS`.
    - `crm_basculer_espace_client` — bascule le contexte de session/MCP actif vers un sous-espace client (ou retour à l'espace Agence).
- **Orientation GPS UI & Outils Lots 81–84** :
  - `crm_guide_ia` — **Concierge/Guide MCP hybride (lecture seule)** : analyse l'état réel de l'espace et des 5 Portes, classe l'intention FR/ES (10 classes), applique le garde-fou anti-boucle sous **Verrou Humain Dur** et renvoie les prochains outils + l'URL UI-GPS exacte.
  - `crm_orienter_utilisateur` — renvoie les coordonnées GPS UI (Inodes) et ancres exactes CRM/vitrine.
  - `crm_connecter_resend` — configure Resend (région UE `eu-west-1` Dublin obligatoire, quota gratuit 3 000/mois).
  - `crm_suivi_envois_campagne` — lit les 4 états d'envoi (`sent`, `delivered`/`bounced`, `opened`, `forwarded`) et l'état du coupe-circuit anti-rebond.
  - `crm_verifier_liste_opposition` — contrôle SHA-256 contre la Liste Robinson publique (`/ne-pas-demarcher`).
  - `crm_lancer_job_ia` / `crm_etat_job_ia` / `crm_reviser_propositions_ia` / `crm_regler_niveau_confiance_ia` — **Inférence en Verre** (jobs SSE en direct, validation par différence sourcée, rollback 30 min et niveaux `N1`/`N2`/`N3` sous **Verrou Humain Dur**).
  - `crm_observatoire_uia_mie` / `crm_auditer_sortie_ia` — **Observatoire UIA/MIE natif en Rust** (métriques 30 j zéro PII sur `/harnais#gps-harnais-uia-mie` et évaluation anti-fausse-fluidité / ancrage factuel / accord d'entités critiques avant action).
  - `crm_configurer_canal_mobile` / `crm_enregistrer_optin_mobile` / `crm_preparer_envoi_multicanal` / `crm_exporter_brouillon_annonces` — **Multicanal (`/multicanal`)** : SMS 1-clic, passerelle Pi 5 `crm-sms-edge`, BYOK OVHcloud/smsmode (art. L.32-3 CPCE), WhatsApp Cloud API sur opt-in scellé SHA3-512 sous Verrou Humain Dur, et export brouillons Google Ads CSV / Meta Ads JSON.
  - `crm_gerer_formulaire_entrant` / `crm_gerer_landing_page_stitch` — **Acquisition Entrante (`/entrant`)** : formulaires PoW SHA-256 local sans CAPTCHA tiers (`/f/{slug}` + `embed.js`), consentement RGPD scellé SHA3-512, double opt-in PQC 2 temps, landing pages Stitch (`/p/{slug}`) 100 % échappées + CSP stricte et suivi visites `/t/v/{token}` sans cookie tiers.
  - `crm_scorer_prospect_explicable` / `crm_gerer_pipeline_affaires` — **Pipeline & Lead Scoring explicable (`/pipeline`)** : étapes paramétrables, prévision pondérée 70 % étape + 30 % score, scoring explicable transparent conforme art. 22 RGPD + 6ᵉ modèle ONNX INT8 en best-effort avec repli déterministe garanti.
- **Cockpit guidé** : `crm_workflow_demarrer`, `crm_workflow_etat`, `crm_workflow_avancer`, ou l'outil composite ultra-économe **`crm_preparer_campagne_complete`** (crée la campagne, source, inscrit et rédige S1–S4 en 1 seul appel).
- Si l'espace est vierge (`0` campagne), proposer de lancer `crm_profil_entreprise_check` (SIRENE, BODACC, Google, site, presse) et poser 3 questions courtes (offre, cible/zone, objectif).

## 2. Prospection multi-secteurs & effectif INSEE
- **`crm_rechercher_entreprises_datagouv`** : recherche multi-secteurs (`secteurs: ["restaurant", "épicerie fine", "traiteur"]`), multi-NAF (`codes_naf: ["56.10A", "47.29Z"]`), département et filtrage taille d'entreprise (`effectif_min`, `effectif_max`, `categorie_entreprise: "PME"|"ETI"|"GE"`). Déduplication automatique par SIREN.
- **`crm_sourcer_et_inscrire_campagne`** : source en multi-secteurs/effectif, crée les fiches avec `siren`, `code_naf`, `tranche_effectif`, `effectif_estime` et inscrit dans la campagne.
- **`crm_rechercher_mairies_datagouv`** & **`crm_rechercher_marches_publics_datagouv`** (dont `mapa_uniquement: true`).
- **`crm_rechercher_bodacc_signaux`**, **`crm_rechercher_annuaires_specialises`** (`education`, `formation`, `associations`, `sante_finess`) & **`crm_rechercher_openstreetmap`** (sourcing local FR/ES/EU sans quota Maps).
- **Audit SEO/GEO & Harnais Proactif** : **`crm_auditer_site_seo_geo`** (crawl multi-pages anti-SSRF, meta, alt, `llms.txt`, JSON-LD, mots-clés, canaux sociaux + RAG privé), **`crm_analyser_concurrents_tendances`** (SIRENE + tendances publiques) & **`crm_lancer_mission_harnais`** (boucle lecture seule avec routeur API RGPD 2 voies `PublicWeb` vs `PrivateCrm`).
- **`crm_chercher_prospects`** : recherche dans la base existante avec filtres `secteurs`, `effectif_min`, `effectif_max`, `pays` (`FR`/`ES`), `statut`, `q`.

## 3. Enrichissement multi-sources vérifiées & WhatsApp
Data.gouv SIRENE ne contenant pas d'email/téléphone, enchaîner :
1. **`crm_enrichir_contact_prospect`** *(par `prospect_id` ou en lot `limite: 5..8`)* : croise automatiquement :
   - **Annuaire officiel ADEME RGE** (`data.ademe.fr`, match SIREN → email, tél, site, certification RGE),
   - **Annuaire officiel Agence Bio** (`opendata.agencebio.org` → email, tél, site, gérant),
   - **Google Maps Places** (`TextSearch` + `Place Details` → téléphone mobile/fixe, site web, note),
   - **Crawler site web anti-SSRF élargi** (accueil + liens internes contact/mentions/CGV).
   Enregistre automatiquement la fiche, débloque la campagne et journalise la **source vérifiée** dans l'historique.
2. **`crm_enrichir_effectif_prospect`** : retrouve effectif INSEE, SIREN et NAF sur une fiche existante.
3. **`crm_modifier_prospect`** : met à jour `email`, `telephone_mobile`, `telephone_fixe`, `site_web`, `secteur_activite`, `statut_actuel` et débloque automatiquement les inscriptions `sans_email`.
4. **`crm_extraire_emails_notes`** : extrait les emails/mobiles déjà consignés dans les notes ou historiques d'activités.
5. **`crm_generer_file_whatsapp_campagne`** : génère les messages courts S1–S4 et liens `wa.me` 1-clic (priorise les artisans sans email mais avec mobile `06`/`07`).

## 4. Campagnes S1–S4, Salves programmées, RAG, photos & Contrôle Avant Décollage
- **Création, Salves & Stratégie** : `crm_creer_campagne`, **`crm_programmer_salve_emails`** (salve ponctuelle 1-e-mail à date/heure Europe/Paris + cadence douce + bilan ntfy), `crm_modifier_strategie_campagne` (dont `debut_programme_paris` pour démarrage différé), `crm_inscrire_prospects_campagne`, `crm_enrichir_emails_campagne`, `crm_ajuster_duree_campagne`, `crm_corriger_email_ia`, `crm_generer_apercu_campagne`.
- **RAG scientifique & Labo A/B auto-apprenant** : `crm_construire_prompt_adaptatif` / `crm_rechercher_science_vente` + `crm_configurer_variante_ab_campagne` (variantes A/B/C sur S1–S4 reliées au RAG) + `crm_evaluer_ab_campagne` (scoreboard + promotion automatique du gagnant) + `crm_enregistrer_retour_science`.
- **Médiathèque multi-photos** : `crm_lister_photos_campagne` (métadonnées seules, 0 pixel), `crm_ajouter_photo_campagne` (CDR anti-EXIF/anti-SSRF, max 6), `crm_supprimer_photo_campagne`. Syntaxe dans `crm_modifier_etape_campagne` : `[photo:slug]`, `[grille:s1,s2]`, `[video:slug|url]`, `[bouton:Label|url]`.
- **Avant tout envoi réel** :
  1. `crm_auto_reparer_campagne` → **Docteur Campagne** : diagnostic (`appliquer: false`) ou auto-réparation (`appliquer: true`) en 1 clic (délais S2–S4, emails/mobiles/SIREN dans les notes, enrichissement multi-sources plafonné, contrôle DNS, score Avant/Après).
  2. `crm_simuler_campagne_4_semaines` → audit complet S1→S4 (dates, anti-spam, variables/photos cassées, cohérence, calendrier de charge, Feu vert décollage).
  3. `crm_verifier_dns_expediteur` → contrôle `SPF` / `DKIM` / `DMARC`.
  4. **Boîte mail d'envoi (`/campagnes?tab=boite-mail`)** : onglet dédié pour connecter/modifier/tester sa boîte SMTP/OAuth ; **`crm_deconnecter_boite_mail`** permet de déconnecter proprement la boîte mail de l'espace (ou du sous-espace client actif).
  5. `crm_envoyer_test_campagne` → envoie 1 période ou le Pack Test complet S1→S4 dans la propre boîte connectée du propriétaire.
  6. `crm_piloter_autopilote` (`statut: "test"` pour bac à sable, `"semi-auto"`, `"auto"`, `"pause"`, `"terminee"`).

## 5. Automatisations & rafraîchissement MCP
- **`crm_programmer_automatisation`** : rapport quotidien ntfy (ex. 20h00 Paris) ou alerte réponse chaude.
- En cas d'ajout de nouveaux outils sur `crm.explodev.dev`, cliquer sur **« 🔄 Forcer la synchro des IA »** sur `https://crm.explodev.dev/connect-ia` pour déclencher la resynchronisation automatique (`Mcp-Session-Id` + SSE `notifications/tools/list_changed`).
