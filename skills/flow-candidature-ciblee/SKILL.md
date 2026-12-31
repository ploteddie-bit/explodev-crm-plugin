---
name: flow-candidature-ciblee
description: Piloter une campagne de candidature ciblée de bout en bout (profil Particulier C2B) : Master CV JSON, radar SIRENE + BODACC + recrutement, adaptation CV Google Docs/Stitch contrôlée par crm_auditer_sortie_ia, séquences S1–S4 avec micro-audit S2 offert, suivi /candidatures, RDV gcalendar/Meet + brief 60s et justificatif mensuel format libre France Travail.
---

# Flow Candidature Ciblée (ExploDev CRM — Profil Particulier)

Utilise ce skill lorsqu'un utilisateur (profil **Particulier / Candidat**) souhaite rechercher des entreprises qui recrutent, adapter son CV sans aucune hallucination, préparer et suivre ses candidatures, planifier ses entretiens et exporter son justificatif mensuel de recherche d'emploi.

## Verrous humains & garde-fous absolus
1. **Zéro hallucination (Master CV = source de vérité unique)** : toute adaptation de CV ou de lettre doit être auditée contre `master-cv.schema.json` via `crm_auditer_sortie_ia` avant présentation. Interdiction stricte d'inventer un diplôme, un chiffre, une entreprise ou une date.
2. **Zéro envoi automatique sans validation humaine** : aucun email (S1–S4, pack test, relance) n'est envoyé sans validation explicite et Pack Test vert.
3. **Zéro pièce jointe directe dans `crm-mailer`** : le CV adapté est partagé via un lien Drive / kDrive contrôlé (`cv_url` + `cv_doc_id`).
4. **Honnêteté réglementaire France Travail** : le justificatif exporté est toujours présenté comme **« Justificatif de recherche d'emploi — format libre à joindre à votre actualisation France Travail »** (jamais « document officiel France Travail »). La preuve de remise indique uniquement **« remis au serveur destinataire (SMTP 250 / Message-ID) »** (ou « ouvert/lu » uniquement si le tracking existant le prouve).

## Étape 1 — Master CV JSON (`master-cv.schema.json`)
- Demande ou charge le **Master CV** du candidat conforme à `plugins/explodev-crm/skills/flow-candidature-ciblee/master-cv.schema.json`.
- Vérifie la présence de `identite`, `postes_cibles` (codes NAF, zones, intitulés), `experiences` (avec `realisations_verifiees` et `source_preuve`), `formations`, `competences` et `regles_verite`.

## Étape 2 — Radar d'opportunités (`SIRENE` + `BODACC` + `crm_detecter_recrutement_entreprise`)
1. **Sourcing ciblé** : appelle `crm_rechercher_entreprises_datagouv` (codes NAF, département/ville, effectif) et `crm_rechercher_bodacc_signaux` (créations, rachats, nominations récentes = besoins en recrutement).
2. **Détection des signaux de recrutement** : pour chaque entreprise pertinente possédant un site web, appelle `crm_detecter_recrutement_entreprise` (scan anti-SSRF de la page d'accueil + jusqu'à 2 pages carrière `/recrutement`, `/carrieres`, `/emploi`, `/jobs`, `/careers` ; détecte le niveau `Actif | Probable | Aucun`, l'URL carrière et l'email RH prioritaire `rh@`, `recrutement@`, `jobs@`, `talent@`, `drh@`, `careers@` ; ne remplit `email` sur la fiche que s'il est vide).

## Étape 3 — Adaptation CV (Google Docs / Stitch) & Contrôle `crm_auditer_sortie_ia`
1. **Templates disponibles** :
   - **Stitch** : projet « ExploDev — CV Candidature Ciblée » (`projects/2991468729390530403`, `https://stitch.google.com/projects/2991468729390530403`) — 2 templates A4 ATS-friendly (`794×1123`) :
     - *Atelier Moderne — A4 ATS* : `node_6185264421453970425` (`stitch://projects/2991468729390530403/files/screens/atelier-moderne/AtelierModerne.html`)
     - *Direction Sobre — A4 ATS* : `node_9669257008844324708` (`stitch://projects/2991468729390530403/files/screens/direction-sobre/DirectionSobre.html`)
   - **Google Docs (`gdocs`)** : modèle maître ATS-friendly (`1fhddhtw_4seRcoeQsGnePBkTCW2CMxFHkVakEmXhmYQ`, `https://docs.google.com/document/d/1fhddhtw_4seRcoeQsGnePBkTCW2CMxFHkVakEmXhmYQ/edit`), calibré sur **1 page A4** avec `Portfolio : {{LIEN_PORTFOLIO}}` sur sa propre sous-ligne dédiée sous `{{VILLE}} ({{DEPARTEMENT}}) | {{TELEPHONE}} | {{EMAIL}}`.
     - Placeholders exacts : `{{NOM}}`, `{{TITRE_POSTE}}`, `{{VILLE}}`, `{{DEPARTEMENT}}`, `{{TELEPHONE}}`, `{{EMAIL}}`, `{{LIEN_PORTFOLIO}}`, `{{ACCROCHE}}`, `{{COMPETENCES}}`, `{{EXPERIENCES}}`, `{{FORMATION}}`, `{{LANGUES}}`.
     - Procédure : `gdrive mutate cp 1fhddhtw_4seRcoeQsGnePBkTCW2CMxFHkVakEmXhmYQ "<titre>"` → `gdocs mutate sed <NEW_ID> -f <sed_file>` → `gdrive readonly export <NEW_ID> ./cv-candidature.pdf --format pdf` (lien Drive/kDrive pour le CRM, zéro pièce jointe `crm-mailer`).
    - Garde-fous E2E (qualité ATS, validés sur `[TEST E2E v2] CV Camille Martin — 2026-12-29`, ID `17h69OxDYkOAGB82s1hnFJAbjRcCj7xIFpOxHnGc43J8`) :
      - Échapper les `/` en `\/` dans les fichiers `.sed` passés à `gdocs mutate sed`.
      - Conserver `Portfolio : {{LIEN_PORTFOLIO}}` sur sa propre sous-ligne dédiée (vérifié E2E : `pdftotext` extrait `https://example.com/camille-martin` intact sans césure sur tiret).
      - Vérifier après export avec `pdfinfo` que le CV tient sur **1 page A4** (`Pages: 1` validé avec le modèle calibré) et condenser `{{ACCROCHE}}` ou `{{EXPERIENCES}}` uniquement en cas de contenu exceptionnellement long.
2. **Contrôle anti-hallucination obligatoire** : appelle `crm_auditer_sortie_ia` en comparant le texte adapté (`sortie_ia`) au **Master CV JSON** (`contexte_source`) pour vérifier qu'aucune date, métrique, entreprise ou compétence n'a été inventée ou altérée.
3. Enregistre la candidature en brouillon via `crm_suivre_candidature` (autorisé sous scope `crm:prepare` sans envoi externe) avec `cv_url` et `cv_doc_id`.

## Étape 4 — Validation humaine, Pack Test & Séquence S1–S4
1. Rédige les 4 messages S1 → S4 adaptés au poste :
   - **S1** : candidature ciblée courte + lien CV + accroche liée au signal détecté (BODACC ou page carrière).
   - **S2 (relance valeur)** : **« micro-audit offert »** — appuie-toi sur `crm_auditer_site_seo_geo` et/ou `psi_audit_url` sur le site public de l'entreprise pour offrir 2–3 constats actionnables concrets.
   - **S3 / S4** : relance courtoise de clôture avec lien vers la page carrières / disponibilité d'échange.
2. Passe par le **Pack Test** et soumets à la **validation humaine explicite** avant tout lancement.
3. Suis les statuts via `crm_suivre_candidature` et `crm_lister_candidatures` (`/candidatures`).

## Étape 5 — Entretien (`gcalendar` + Google Meet) & Brief pré-entretien 60 s
1. Lorsqu'un entretien est confirmé, crée l'événement dans **Google Calendar** avec génération automatique du lien **Google Meet** (`AGY_ACCOUNT=plot.eddie@gmail.com gcalendar mutate create --summary "..." --start "<RFC3339>" --end "<RFC3339>" --gvc --attendee "<email>" --send-updates all`) ou exporte le fichier `.ics` RFC 5545 depuis `/candidatures`, puis mets à jour `rdv_type`, `rdv_at`, `rdv_lieu_ou_lien`, `rdv_calendar_event_id` via `crm_suivre_candidature`.
2. **Brief pré-entretien 60 s** : appelle `crm_lire_fiche` + `crm_rechercher_bodacc_signaux` sur l'entreprise pour restituer en 5 points : activité/effectif, signaux BODACC récents, accroche S1/S2 envoyée, contacts connus, 2 questions pertinentes à poser.

## Étape 6 — Export justificatif mensuel France Travail
- En fin de mois ou à la demande, appelle `crm_exporter_justificatif_france_travail` (`date_debut`, `date_fin`, `format`: `html` | `csv` | `json`).
- Le document inclut la chaîne cryptographique append-only (`SHA3-512` et, si clé serveur configurée, signature `ML-DSA-87`) et le libellé exact : **« Justificatif de recherche d'emploi — format libre à joindre à votre actualisation France Travail »**.
