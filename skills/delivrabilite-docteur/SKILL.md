---
name: delivrabilite-docteur
description: Diagnostiquer, réparer et sécuriser la délivrabilité d'une campagne avant décollage sur ExploDev CRM — Docteur Campagne 1-clic, simulation 4 semaines, Pack Test S1→S4, Mode Bac à Sable, audit DNS SPF/DKIM/DMARC et mode doux boîtes grand public.
---

# Docteur Campagne & Délivrabilité Avant Décollage

Utilise ce skill quand l'utilisateur veut **vérifier une campagne avant envoi**, résoudre des problèmes de spam/rebonds/DNS, réparer des anomalies ou tester le rendu réel mobile/desktop.

## Procédure systématique Avant Décollage
1. **Docteur Campagne** : lancer `crm_auto_reparer_campagne` (d'abord `appliquer: false` pour diagnostiquer, puis `appliquer: true` si anomalies : délais S2–S4 à 0, emails/mobiles/SIREN coincés dans les notes, prospects sans email).
2. **Simulation 4 semaines complète** : exécuter `crm_simuler_campagne_4_semaines` → vérifier :
   - Feu vert décollage (`score_global`),
   - Dates calendaires ouvrées `S1→S4` et charge quotidienne,
   - Zéro variable non résolue (`{entreprise}`, `{ville}`) et zéro balise `[photo:...]` cassée,
   - Présence d'une seule mention `STOP`,
   - Longueur d'objet ≤ 60 caractères sur mobile.
3. **Contrôle boîte mail & DNS (`/campagnes?tab=boite-mail`)** :
   - La configuration de la boîte d'envoi dispose désormais de son onglet dédié **`/campagnes?tab=boite-mail`** (avec boutons explicites *Modifier les identifiants* et *Déconnecter cette boîte mail*, ou en MCP via **`crm_deconnecter_boite_mail`**).
   - En **Mode Agence** (`Particulier` / `Pro` / `Agence`), chaque sous-espace client dispose de sa propre boîte d'envoi isolée sous `FORCE RLS` (vérifier l'espace actif via `crm_lister_espaces_agence` / `crm_basculer_espace_client`).
   - Appeler `crm_verifier_dns_expediteur` :
     - Sur **domaine personnalisé** (`@entreprise.fr`) : vérifier `SPF`, `DKIM` (avec `dkim_selecteur` si besoin, ex. Infomaniak) et `DMARC`.
     - Sur **boîte grand public** (`@gmail.com`, `@orange.fr`, `@free.fr`, `@outlook.fr`, `@yahoo.fr`…) : rassurer l'utilisateur (zéro réglage DNS requis) et conseiller le **mode doux (15–20 mails/jour)** pour protéger sa boîte perso.
4. **Validation humaine réelle (garde-fou absolu)** :
   - Proposer l'envoi du **Pack Test S1→S4** dans la propre boîte du propriétaire via `crm_envoyer_test_campagne` (0 prospect externe contacté),
   - Et/ou activer le **Mode Bac à Sable** (`crm_piloter_autopilote` avec `statut: "test"`) avant tout passage en `semi-auto` ou `auto`.

## 5. Cockpit Délivrabilité (`/delivrabilite`) & Relais Géré ExploDev (Option B)
En plus du Docteur Campagne, 4 outils MCP dédiés pilotent la réputation d'envoi sur `/delivrabilite` :
- **`crm_analyser_dmarc_rua`** : parse et enregistre un rapport DMARC agrégé RUA (`xml_ou_base64` : `.xml`, `.xml.gz` ou `.zip`, anti-XXE et anti-bombe 2 Mio, sans contenu d'e-mail) ou liste les derniers rapports avec recommandations DMARC actionnables.
- **`crm_verifier_listes_noires_dnsbl`** : vérifie une IPv4 publique ou un domaine public sur les listes noires DNSBL/URIBL via Cloudflare DoH (anti-SSRF, filtrage quota Spamhaus) et persiste l'historique.
- **`crm_gerer_domaine_relais_explo`** : gère le **Relais d'Envoi Géré ExploDev (Option B)** — `status`/`list` (état & calendrier warm-up), `provision` (sous-domaine dédié SPF/DKIM/DMARC avec warm-up progressif obligatoire `10 → 25 → 50 → 100 → 200/j` et coupe-circuit automatique réputation `> 3,0 %` rebonds ou `> 0,10 %` plaintes sur `≥ 20` envois / 7 j), ou `verify_dns` (contrôle DNS DoH).
- **`crm_calculer_heure_optimale_et_engagement`** : recalcule le scoring d'engagement (`chaud` / `tiède` / `froid` / `dormant`) et l'heure d'envoi optimale `Europe/Paris` par prospect par inférence bayésienne, avec hygiène optionnelle des rebonds durs et plaintes.
