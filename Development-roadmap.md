This is the indicative development roadmap.

- [x] Analyse globale (entités, principes)
- [x] Implémentation des entités
- [x] Implémentation des interfaces des repositories
- [x] Implémentation des repositories DB-agnostiques
- [x] Implémentation des repositories pour Sqlite - pas nécessaire
- [x] Implémentation de EntityRegistrar (DB-agnostique et Sqlite)
- [x] Création initiale de la DB Security sqlite
- [x] Module applicatif d'inserts d'initialisation de la DB Security (rôles, groupes, permissions, utilisateurs)
- [x] Module de calcul des permissions finales d'un utilisateur + test unitaire. Correction oubli. Tags permission_manager, permission_manager_2, user_manager_login.
- [x] Mise à jour ExtCore 3.1.0
- [x] Issue [#4](https://github.com/SOFTINUX/Base/issues/4) : Réalisation des parties manquantes dans le module Security, et de la partie MVC.
Scope : page de login, l'authentification, si on est loggué on va sur le dashboard avec un message d'accueil.
Se référer à la page d'analyse détaillée Confluence.
    - [x] Réaliser notre UserManager (projet Security)
    - [x] Réaliser les ViewModel (SignInViewodel), Controller (AcccountController) et vues (SignIn et AccessDenied), voir paragraphe "Eléments MVC" de l'analyse détaillée (page Confluence) qui définissent la vue de login et les actions associées.
    - [x] Activation de l'authentification dans l'application via 3 "actions" (cf analyse détaillée)
    - [x] Valider le login/logout/accès au dashboard que si loggué. A terminer (mise au carré + ergonomie)
    - [x] Faire fonctionner un attribut "Authorize" dans Extension 1
      - [x] Implémenter Security.Attributes.Authorize qui ne crashe pas si la policy qu'il référence n'existe pas
      - [x] Paramétrer en DB (par un utilitaire TU) la permission "Admin" de "Extension 1" et l'association au role "Admin". vérifier que l'utilisateur "admin" a accès à la page et "user" a "access denied".
- [ ] Issue [#9](https://github.com/SOFTINUX/Base/issues/9) : Activation des menus selon les permissions propres à chaque extension : utiliser Security.Common.AuthorizeAttribute pour chaque MenuItem et les interpréter dans le Barebone.
- [ ] Issue [#11](https://github.com/SOFTINUX/Base/issues/11) : outil de versioning (numéro de version + tag git)
- [x] Issue [#8](https://github.com/SOFTINUX/Base/issues/8) : Test de la fonctionnalité de migration EF car on va avoir des modifications DB à gérer. Réaliser les fichiers de la migration initiale et des migrations suivantes quand le besoin s'en fait sentir.

- [ ] Analyse complémentaire des modules à réaliser
- [ ] Issue [#19](https://github.com/SOFTINUX/Base/issues/197) Interface d'administration dans le projet Security.

2e étape
- [ ] Réflexion sur l'internationalisation et implémentation
- [ ] Issue [#7](https://github.com/SOFTINUX/Base/issues/7) : Gestion dynamique des extensions. Prévoir une réunion. Réaliser, dans le dashboard, menu Administration>Extensions, une page de gestion des extensions installées (lister, réinitialiser, désactiver, activer). Faire l'analyse détaillée, l'idée est de dire à ExtCore de ne pas charger d'extensions du sous-répertoire, et y stocker les extensions désactivées. Voir <https://github.com/ExtCore/ExtCore/issues/44> et l'issue [#10](../issues/10) car c'est mieux décrit qu'ici, l'ensemble des choses à faire.