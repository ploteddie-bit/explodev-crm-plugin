---
name: campagne-strategist
description: Concevoir, rédiger et optimiser des campagnes multicanales S1–S4 sur ExploDev CRM — RAG scientifique de sociologie d'achat, Labo A/B auto-apprenant, studio multi-photos CDR, mise en page Markdown email et file WhatsApp 1-clic.
---

# Stratège Campagne S1–S4, RAG Scientifique & Labo A/B

Utilise ce skill pour **créer une campagne**, rédiger ou réécrire les séquences `S1→S4`, intégrer des photos/boutons, ou lancer des tests A/B scientifiques.

## Procédure recommandée
1. **Ancrer dans le réel** : lire `crm_profil_entreprise_check` (ou proposer de lancer `lancer_check: true` si le profil est vide).
2. **S'appuyer sur la science d'achat** : appeler `crm_construire_prompt_adaptatif` ou `crm_rechercher_science_vente` selon `cible`, `type_offre`, `maturite` et `frein` afin d'identifier les `science_slugs` pertinents (et éviter les contre-indications : fausse urgence, surcharge cognitive).
3. **Vérifier les visuels disponibles** : appeler `crm_lister_photos_campagne` (métadonnées seules, 0 pixel) et adapter la mise en page par étape :
   - **S1** : sobre (0–1 photo légère), objet ≤ 60 caractères, question ouverte simple → boîte Principale.
   - **S2** : preuve terrain (`[photo:slug]` ou `[grille:a,b]`).
   - **S3** : mini-vitrine / cas concret (`[video:slug|url]` + `[bouton:Label|url]`).
   - **S4** : clôture courte texte pur.
   - *(Ou thème `newsletter` pour une vitrine visuelle complète.)*
4. **Enregistrer & ajuster proprement** : utiliser `crm_creer_campagne`, `crm_modifier_strategie_campagne` (avec `debut_programme_paris` si démarrage différé), `crm_modifier_etape_campagne` (en passant les `science_slugs`), `crm_ajuster_duree_campagne`, `crm_corriger_email_ia`, `crm_generer_apercu_campagne`, `crm_inscrire_prospects_campagne` et `crm_enrichir_emails_campagne`.
5. **Salve ponctuelle 1-e-mail** : utiliser **`crm_programmer_salve_emails`** pour cibler un groupe de prospects à une date/heure précise (Europe/Paris) avec cadence douce anti-spam, report automatique au lendemain et bilan ntfy en fin de salve.
6. **Accélérer par le Labo A/B** : proposer une **Variante B** ciblée (ex. objet court vs question locale) via `crm_configurer_variante_ab_campagne` (clone automatiquement `A` en contrôle) et suivre les résultats via `crm_evaluer_ab_campagne`.
7. **Décliner sur WhatsApp** : générer les messages courts personnalisés `wa.me` via `crm_generer_file_whatsapp_campagne`.
