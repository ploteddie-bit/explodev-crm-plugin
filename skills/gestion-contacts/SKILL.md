---
name: gestion-contacts
description: Organiser, nettoyer et maintenir la base prospects d'ExploDev CRM — recherche multi-critères FR/ES, extraction d'emails/mobiles des notes, enrichissement effectifs/contacts, fusion de doublons sans perte, relances et opt-out STOP.
---

# Gestion & Hygiène des Contacts Prospects

Utilise ce skill pour **chercher, nettoyer, dédoublonner, qualifier ou relancer** des fiches prospects dans ExploDev CRM.

## Bonnes pratiques opérationnelles
1. **Recherche précise** : `crm_chercher_prospects` supporte la tolérance aux fautes, `secteurs: [...]`, `effectif_min`/`effectif_max`, `statut` et `pays` (`FR`/`ES`).
2. **Toujours structurer les coordonnées** :
   - Utiliser `crm_modifier_prospect` pour renseigner `email`, `telephone_mobile`, `telephone_fixe`, `site_web`, `siren`, `code_naf`, `effectif_estime` (débloque automatiquement les campagnes `sans_email`).
   - Utiliser `crm_extraire_emails_notes` pour récupérer automatiquement les emails/mobiles laissés dans d'anciennes notes.
3. **Fusion sans perte** : avant d'appeler `crm_fusionner_prospects`, lire les fiches candidates (`crm_lire_fiche`) et présenter clairement la fiche maître (`main_id`) et les doublons (`duplicate_ids`).
4. **Suivi commercial, messages & modèles** :
   - Lister les urgences via `crm_lister_relances`,
   - Horodater les contacts via `crm_marquer_contacte`, `crm_ajouter_note_historique` et `crm_programmer_relance`,
   - Gérer les messages individuels (`crm_lister_messages`, `crm_programmer_message`) et les modèles réutilisables (`crm_lister_templates`, `crm_ajouter_template`, `crm_modifier_template`, `crm_supprimer_template`).
5. **Respect strict des exclusions** : toute demande de désinscription doit passer immédiatement par `crm_gerer_optout` (liste globale STOP).
6. **Garde-fou opérations destructives** : toujours prévisualiser et demander confirmation avant `crm_supprimer_prospect` ou une fusion de masse.
