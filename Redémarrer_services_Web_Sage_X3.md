# Procédure : redémarrer les services Web SOAP dans Sage X3 V12

**Environnement illustré :** PRODUCTION  
**Objet :** arrêter puis relancer un pool de services Web SOAP sans redémarrer le serveur Syracuse.

> [!WARNING]
> En production, l'arrêt d'un pool peut interrompre les appels SOAP en cours.
> Prévenir les équipes concernées et choisir un créneau adapté.
> Ne pas utiliser **Tout arrêter** si un seul pool doit être relancé.

## 1. Accéder à la configuration des pools SOAP

1. Se connecter à **Sage X3 V12** avec les droits d'administration nécessaires.
2. Ouvrir **Administration > Administration > Services web > Configuration pools Classic SOAP**.

![Accès à la configuration des pools Classic SOAP](images/service_web_menu.png)

*Capture 1 : accès à la configuration des pools Classic SOAP depuis le menu Administration.*

## 2. Identifier le pool concerné

Dans la page **Liste de pools SOAP**, repérer l'alias et son point de connexion.

![Liste des pools SOAP](images/services_web_liste.png)

*Capture 2 : liste des pools SOAP disponibles dans Sage X3 V12.*

| Alias | Point de connexion |
|---|---|
| `POOLJULBOV12` | Dossier de Réingénierie XTU |
| `POOLV12REC` | PRODUCTION |

Pour le point de connexion **PRODUCTION** montré dans les captures, le pool est **`POOLV12REC`**.

Vérifier qu'il correspond bien à l'intégration à relancer.

## 3. Ouvrir le menu du pool

1. Repérer la ligne **`POOLV12REC`**.
2. Cliquer sur les **trois points verticaux (⋮)** juste à droite de l'icône crayon.
3. Le menu contextuel affiche notamment :
   - **Arrêter**
   - **Lancer/Actualiser**

![Menu contextuel du pool POOLV12REC](images/service_web_stop_restart.png)

*Capture 3 : menu contextuel du pool POOLV12REC avec les actions Arrêter et Lancer/Actualiser.*

## 4. Redémarrer le pool SOAP

1. Dans le menu de **`POOLV12REC`**, cliquer sur **Arrêter**.
2. Attendre que l'arrêt soit terminé.
3. Cliquer sur **Actualiser** si nécessaire.
4. Ouvrir à nouveau le menu **⋮** du **même pool**.
5. Cliquer sur **Lancer/Actualiser**.
6. Actualiser la liste pour vérifier l'état du pool.

> [!IMPORTANT]
> Les actions **Tout arrêter** et **Tout démarrer** peuvent concerner plusieurs pools.
>
> Pour une relance ciblée, utiliser uniquement les actions de la ligne du pool sélectionné.

## 5. Vérifier le fonctionnement

Après le redémarrage :

- Vérifier que **Arrêté manuellement** ne signale plus un arrêt du pool.
- Vérifier que le pool est correctement démarré.
- Ne pas confondre **Lancement auto.** (démarrage automatique lors du démarrage de Syracuse) avec la preuve que les appels SOAP fonctionnent.
- Exécuter un **appel SOAP de test** depuis l'application consommatrice ou l'outil de test habituel.
- En cas d'échec, consulter les journaux Syracuse et les paramètres du pool avant d'envisager une intervention plus large.

## Références

- Captures Sage X3 V12 fournies dans la conversation.
- Sage Knowledgebase : **Arrêt pool de WebServices**, solution `220125200003893`.
- Sage Knowledgebase : **How do I configure and test SOAP web services in Sage X3 Product Update 9 and later?**, solution `225924150080556`.
