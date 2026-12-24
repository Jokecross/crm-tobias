# À compléter — CRM de Tobias (NoFace IA Academy)

> **22/12/2026.** Copie du CRM de notre client précédent, en local seulement. Entrée
> **gratuite** : pas d'onglet Opt-in, le lead arrive dans les Leads du jour et un sales
> l'appelle. Tout ce qui parle ci-dessous de Whop et d'un accès payé décrit le mode payant,
> qui reste disponible mais éteint.

## Branchements (rien n'est en ligne, aucun projet Supabase créé : accord de Martin requis)
- [ ] **Projet Supabase de Tobias** `[À FOURNIR : à créer]`. Puis, dans le SQL Editor :
      `supabase/INSTALLATION.sql` (ou `scripts/installation-a-coller.sql`, fabriqué par
      `bash scripts/generer-a-coller.sh`). Désactiver « Allow new users to sign up ».
- [ ] `SUPABASE_URL` et `SUPABASE_ANON` en haut du script d'`index.html` `[À FOURNIR]` (vides).
- [ ] `SUPABASE_URL` et `SUPABASE_ANON_KEY` dans `rapport.html` `[À FOURNIR]` (vides).
- [ ] Les mêmes dans la page de vente (`~/Loseless Tobias/Page de vente`) et dans le `.env`
      de l'espace membre.
- [ ] **Espace membre de Tobias** `[À FOURNIR : pas encore construit]`, puis `ESPACE_URL` dans
      `index.html` une fois en ligne. Tant qu'elle est vide, le CRM ne fabrique pas de lien d'accès.
- [ ] Adresse du CRM (domaine Vercel) `[À FOURNIR]`, pour le lien du rapport.
- [ ] Dépôt git et projet Vercel : pas créés (`.gitignore` et `.vercelignore` sont prêts).
- [ ] Clé du rapport : `node scripts/cle-rapport.mjs`, puis la ligne SQL affichée.
- [ ] Après les essais sur le vrai projet : `supabase/remise-a-zero.sql`.
- [ ] À refaire sur le vrai projet : un lead envoyé par la vraie page (vérifier qu'il arrive
      dans les Leads du jour avec son niveau et son pays), sa prise, une vente, le lien d'accès.

## Le formulaire de la page
- [x] La base accepte le lead de Tobias tel que la page l'envoie : `source = 'tobias'`,
      `situation`, `pays`, `consent_appel`, sans `majeur` (testé en local, étape 16).
- [ ] La colonne `leads.majeur` vient du modèle et ne sert pas chez Tobias (toujours vide).
      On la garde ou on la retire ? `[À DÉCIDER]`
- [ ] La réponse « Où en es-tu ? » s'affiche en pastille sur la carte du lead (Leads du jour).
      Elle n'a pas de ligne dédiée dans le panneau de la fiche (comme dans le modèle) : à
      ajouter si les sales la veulent aussi là. `[À DÉCIDER]`

## L'offre
- [ ] **Prix et commissions des 3 abonnements : PROVISOIRES.** Ce sont les valeurs par défaut
      du modèle (table `tarifs_offres`) : Mensuel Builder 200 $ → 15 $, Annuel Starter 250 $ →
      20 $, Annuel Builder 475 $ → 50 $ de commission fixe par vente.
      `[À FOURNIR par Martin : prix et commissions des sales pour Tobias]`. Pour en changer,
      dans le SQL Editor (exemple de forme, valeurs à remplacer) :
      ```sql
      update public.tarifs_offres set prix = <prix>, commission_fixe = <commission> where statut = 'monthly';
      update public.leads set cash_collecte = cash_collecte where status::text in ('monthly','yearly','yearly_builder');
      ```
      Le CRM relit ces valeurs à la connexion. Si les noms des offres changent, les libellés
      sont dans `STATUTS` (index.html) et `tarifs_offres.libelle`.
- [ ] Devise : les abonnements s'affichent en $ (comme le modèle). `[À CONFIRMER]`
- [ ] Répartition des modules par formule (`plans.dernier_module`) `[À FOURNIR : programme de Tobias]`.
- [ ] Workshop : les jours portent des titres d'attente « Jour N [À FOURNIR] » ; le prompt du
      jour 0 (`workshop_reglages.prompt_j0`) est vide. Le CRM l'affiche sous le lien d'accès
      seulement quand il est saisi en base. `[À FOURNIR : contenus de Tobias]`
- [ ] Offre d'accompagnement de fin de programme (`prochaines_etapes`, éteinte) `[À COMPLÉTER]`.
- [ ] Date de l'appel réservé : dépend de ce que fait la page merci de Tobias (réservation
      maison `rdv_reserver` ou non). `[À DÉCIDER]`

## L'équipe
- [ ] Setters `[À FOURNIR : prénoms et adresses e-mail]` → `scripts/equipe.json` (copie de
      `equipe.exemple.json`, hors git).
- [ ] Administrateurs `[À FOURNIR : qui]` → `node scripts/creer-comptes.mjs` une fois la base
      créée. Mots de passe de 20 caractères tirés au hasard, écrits dans `scripts/comptes.csv`
      (hors git, jamais en ligne). Admin du CRM = admin de l'espace membre.
- [ ] Horaires des setters `[À FOURNIR]`.
- [ ] Un compte en vue réduite pour Tobias (onglets choisis) ? → `staff.vues`. `[À DÉCIDER]`

## Suivi Meta (pixel + API Conversions)
- [ ] Fonction `supabase/functions/meta-vente` à déployer (Verify JWT activé) ; les colonnes
      `meta_vente_*` sont dans INSTALLATION.sql. À chaque vente enregistrée, le CRM l'appelle.
- [ ] Secrets Supabase : `META_PIXEL_ID` et `META_CAPI_TOKEN` `[À FOURNIR]`. Tant qu'ils
      manquent, la fonction ne fait rien.
- [ ] Devise envoyée à Meta : `USD` par défaut (secret `META_DEVISE` pour en changer).
- [ ] Même identifiant de pixel dans les réglages de la page de vente.

## Paiement Whop (mode payant, éteint)
- [ ] Rien à faire tant que l'entrée reste gratuite. Si elle devient payante :
      `ENTREE_PAYANTE = true` et `PRIX_ACCES` dans `index.html`,
      `update crm_reglages set entree_gratuite = false`, plan Whop `[À FOURNIR]`, fonction
      `supabase/functions/whop-webhook` (Verify JWT désactivé, secret `WHOP_WEBHOOK_SECRET`).

## Réglages du CRM (index.html)
- [ ] Récompenses du classement `[À FOURNIR]` → `RECOMPENSES` (vide = le bloc ne s'affiche pas).
- [ ] Seuils des cartes de taux (55 % de closing, 65 % de connection rate, repris tels quels)
      `[À CONFIRMER]`.

## À décider
- [ ] Alertes Slack : laquelle veut-on `[À FOURNIR]`.
- [ ] Durée de conservation des leads et des enregistrements d'appels (page légale), région
      du projet Supabase.
