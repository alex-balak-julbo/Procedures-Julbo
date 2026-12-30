# Procédure : désactiver les abonnements et nettoyer les requêtes batch dans Sage X3 V12

**Environnement illustré :** TEST  
**Objectif :** désactiver les abonnements concernés, supprimer leurs requêtes restantes en état **Bloqué** ou **Attente**, puis poursuivre le traitement dans Gildas.

> [!WARNING]
> Cette opération modifie la planification batch et supprime des requêtes. Vérifier le dossier, le code abonnement et le code tâche avant toute suppression. Ne pas supprimer les tâches d'autres abonnements ni les requêtes en cours d'exécution.

## 1. Désactiver les abonnements

1. Dans **Sage X3 V12**, ouvrir **Exploitation > Serveur batch > Gestion des abonnements**.
2. Rechercher l'abonnement concerné dans la liste de gauche.
3. Ouvrir sa fiche et relever son **Code abonnement**, son **Dossier** et son **Code tâche**.
4. Décocher **Actif** si la case est cochée.
5. Enregistrer la modification avec l'icône **Enregistrer**.
6. Recommencer pour tous les abonnements concernés.

![Gestion des abonnements](images/abonnements.png)

*Exemple illustré : abonnement `YPORTACH10`, dossier `EXPLOIT`, tâche `AIMP`, case « Actif » non cochée.*

## 2. Ouvrir la gestion des requêtes

1. Aller dans **Exploitation > Serveur batch > Gestion des requêtes**.
2. Cliquer sur **Sélection...** dans le panneau droit pour limiter la liste.
3. Dans **Critères de sélection**, choisir un critère adapté, notamment le **Code tâche** et le **Dossier** si proposés par l'écran.
4. Valider avec **OK**.
5. Contrôler les résultats : la sélection par code tâche peut aussi afficher des requêtes qui ne proviennent pas de l'abonnement visé.

![Liste des requêtes batch](images/gestion_requetes.png)

![Critères de sélection des requêtes](images/selection_requetes.png)

## 3. Supprimer les requêtes restantes

Pour chaque requête identifiée comme appartenant à l'abonnement désactivé :

1. Vérifier la colonne **État**.
2. Ne traiter que les requêtes en état **Bloqué** ou **Attente**.
3. **Double-cliquer** sur la ligne de la requête pour la sélectionner/ouvrir.
4. Cliquer sur l'icône **poubelle** dans la barre d'actions à droite.
5. Confirmer la suppression si une confirmation apparaît.
6. Actualiser la liste et recommencer jusqu'à ce qu'il ne reste aucune requête **Bloqué** ou **Attente** de cet abonnement.

> [!IMPORTANT]
> Ne pas supprimer indistinctement toutes les lignes d'un même code tâche. Vérifier le lien avec l'abonnement concerné. Les requêtes **Terminée** ne font pas partie du nettoyage demandé.

## 4. Contrôler le résultat

- L'abonnement est **inactif** : la case **Actif** est décochée.
- Il ne reste plus de requêtes **Bloqué** ou **Attente** associées à cet abonnement.
- Les autres abonnements et leurs requêtes sont conservés.

## 5. Poursuivre dans Gildas

Une fois le nettoyage des requêtes terminé :

1. Ouvrir **Gildas**.
2. Aller dans **Gestion > Gestion des données**.

**Suite de l'opération :** l'action à réaliser dans « Gestion des données » n'est pas précisée dans les éléments fournis. Ne pas lancer de traitement ou de suppression supplémentaire sans instruction correspondante.

## Références et captures

- Document source : `Inventaire.pdf`, 23 décembre 2026.
- Captures Sage X3 V12 fournies : **Gestion des abonnements**, **Gestion des requêtes**, **Critères de sélection**.

**Pour GitHub :** placer les captures dans le dossier `images/` du dépôt, avec les noms `abonnements.png`, `gestion_requetes.png` et `selection_requetes.png`. Les chemins ci-dessus sont relatifs à un fichier Markdown situé à la racine du dépôt.
