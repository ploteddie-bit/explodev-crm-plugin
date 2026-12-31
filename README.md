# ExploDev CRM — Plugin IA Officiel (v0.94.0)

Connecte **Antigravity**, **Claude**, **Cursor** ou tout client MCP compatible directement à votre espace **ExploDev CRM SaaS** (`https://crm.explodev.dev/mcp` — OAuth 2.1 + isolation multi-tenant RLS, édité par **DELTOPIDE S.L.** : Tier 1 gratuit jusqu'à 2 campagnes pour **Particulier · Pro**, forfaits annuels Agence Tier 2/3).

## Contenu du bundle

- **1 Serveur MCP** (`crm`, **112 outils** sécurisés + **6 playbooks RAG**) — incluant **Intégrations Ouvertes (`/integrations`)** (`crm_gerer_webhooks_sortants`, `crm_gerer_calendrier_rdv`, `crm_importer_migration_crm`, `crm_generer_kit_integration_nocode`), **Acquisition Entrante (`/entrant`)** (`crm_gerer_formulaire_entrant`, `crm_gerer_landing_page_stitch`), **Pipeline & Lead Scoring explicable (`/pipeline`)** (`crm_scorer_prospect_explicable`, `crm_gerer_pipeline_affaires`), **Délivrabilité (`/delivrabilite`)** (`crm_analyser_dmarc_rua`, `crm_verifier_listes_noires_dnsbl`, `crm_gerer_domaine_relais_explo` Relais Géré Option B, `crm_calculer_heure_optimale_et_engagement`), **Multicanal SMS/WhatsApp/Ads (`/multicanal`)** (`crm_configurer_canal_mobile`, `crm_enregistrer_optin_mobile`, `crm_preparer_envoi_multicanal`, `crm_exporter_brouillon_annonces`), **Automatisations comportementales** (`crm_creer_automatisation_comportementale`, `crm_simuler_automatisation`, `crm_lister_evenements_contact`, `crm_enregistrer_evenement_contact`), **Flow Candidature Ciblée** (`crm_detecter_recrutement_entreprise`, `crm_suivre_candidature`, `crm_lister_candidatures`, `crm_exporter_justificatif_france_travail`), **Concierge MCP hybride** (`crm_guide_ia`, lecture seule, anti-boucle, 10 classes FR/ES, Verrou Humain Dur), **Frise des 5 Portes**, **Inférence en Verre SSE** (`crm_lancer_job_ia`, `crm_etat_job_ia`, `crm_reviser_propositions_ia`, `crm_regler_niveau_confiance_ia`), **Observatoire UIA/MIE natif en Rust** (`crm_observatoire_uia_mie` pour la synthèse 30 j zéro PII `/harnais#gps-harnais-uia-mie` et `crm_auditer_sortie_ia` pour l'audit d'ancrage/anti-fausse-fluidité), orientation GPS UI (`crm_orienter_utilisateur`), relais **Resend UE** (`crm_connecter_resend`), suivi 4 états (`crm_suivi_envois_campagne`) et **Liste Robinson** (`crm_verifier_liste_opposition`).
- **Suivi des mises à jour** : [CHANGELOG.md](https://github.com/ploteddie-bit/crm-ultimate/blob/main/CHANGELOG.md) — vérifié automatiquement via `crm_verifier_sante` (`app_version` & `plugin_download_url`).
- **6 Skills spécialisés** (+ 1 guide routeur `explodev-crm`) :
  - `prospection-locale` — Sourcing Data.gouv SIRENE multi-secteurs & effectifs INSEE, Mairies, BOAMP/MAPA, Maps, enrichissement croisé 4 sources.
  - `campagne-strategist` — Séquences S1–S4, RAG scientifique, Labo A/B, studio multi-photos CDR, WhatsApp 1-clic.
  - `delivrabilite-docteur` — Docteur Campagne 1-clic, simulation 4 semaines, Pack Test, Mode Bac à Sable, DNS, DMARC RUA, DNSBL/URIBL, Relais Géré ExploDev (Option B), heure optimale bayésienne & mode doux boîtes grand public.
  - `gestion-contacts` — Recherche FR/ES, extraction emails/SIREN des notes, fusion doublons sans perte, relances et opt-out STOP.
  - `pilotage-automatisations` — Autopilote, rapports quotidiens 20h `ntfy`, alertes réponses chaudes, santé & quotas.
  - `automatisations-comportementales` — 20 recettes B2B, simulation obligatoire 14 j, garde-fous STOP/Robinson & activation `crm:write`.
  - `analyste-croissance` — Entonnoir, scoreboard A/B + promotions gagnants, apprentissage RAG terrain, audit entreprise, PageSpeed, **audit site SEO/GEO/SAO**, **veille concurrents/tendances** et **harnais agentique souverain 2 voies**.
- **5 Commandes prêtes à l'emploi** (`commands/`) :
  - `/sante-prospects` — Audit qualité de votre base prospects.
  - `/docteur-campagne` — Contrôle & auto-réparation avant décollage.
  - `/bilan-campagne` — KPIs, réponses chaudes, Labo A/B & WhatsApp.
  - `/sourcer-prospects` — Prospection Data.gouv + enrichissement 4 sources.
  - `/digest-hebdo` — Synthèse hebdomadaire complète & top 3 priorités.
- **2 Subagents cadrés** (`agents/`) :
  - `nettoyage-prospects` — Opérations de masse avec prévisualisation obligatoire avant modification/fusion.
  - `planificateur-prospection` — **Lecture seule** : plan de prospection 30/60 jours ancré dans vos vraies données + RAG.
- **1 Règle globale** (`rules/AGENTS.md`) — Séparation FR/ES, garde-fous Avant Décollage et confidentialité.
