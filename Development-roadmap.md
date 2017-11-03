This is the indicative development roadmap.

FIXME use new issues of current project instead of old project.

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
- [ ] Issue [#1](https://github.com/OSAMES/Base/issues/1) : Réalisation des parties manquantes dans le module Security, et de la partie MVC.
Scope : page de login, l'authentification, si on est loggué on va sur le dashboard avec un message d'accueil.
Se référer à la page d'analyse détaillée Confluence.
    - [x] Réaliser notre UserManager (projet Security)
    - [x] Réaliser les ViewModel (SignInViewodel), Controller (AcccountController) et vues (SignIn et AccessDenied), voir paragraphe "Eléments MVC" de l'analyse détaillée (page Confluence) qui définissent la vue de login et les actions associées.
    - [x] Activation de l'authentification dans l'application via 3 "actions" (cf analyse détaillée)
    - [x] Valider le login/logout/accès au dashboard que si loggué. A terminer (mise au carré + ergonomie)
    - [ ] Réaliser la fourniture par les extensions d'une liste de {code, label} correspondant aux permissions que cette extension fournit. Cette liste servira, en lecture depuis la DB, à injecter les policies correspondant, deux par permission : la claim correspondant à la policy a sa valeur à l'UniqueId de la permission + "|RW" ou "|RO". Le test unitaire doit valider un exemple d'usage de l'attribut Authorize avec un nom de policy (une page d'administration de Security avec accès réservé au rôle admin). Tag à prévoir : login_and_policies_gathering.
- [ ] Issue [#7](https://github.com/OSAMES/Base/issues/7) : Initialisation des permissions par les extensions. 
    - [ ] Les extensions doivent pouvoir insérer des données en complément de DatabaseInitializer dans Security.
Exemple typique : Extension1 va définir une permission extension1_admin et une autre extension1_user, chacune sera utilisée pour un élément de menu donné. On utilise la liste de données "permission" que fournit chaque extension, en ajoutant le fullname de l'assembly de l'extension.  
    - [ ] Prévoir l'insertion avec non duplication, quand l'application démarre (nouvelle interface IDatabaseInitialization avec système de priorités). 
    - [ ] Modifier l'extension Security pour qu'elle utilise cette interface pour appeler DatabaseInitializer, et le barebone pour qu'il aggrège les initialisations.
- [ ] Issue [#8](https://github.com/OSAMES/Base/issues/8) : Activation des menus selon les permissions propres à chaque extension :
Modifier MenuItem pour qu'il ait une propriété Claim (string) qui peut être nulle. Si non nulle, alors correspond à la claim qui doit être attribuée à l'utilisateur courant pour que cet item de menu puisse s'afficher, lors de la construction du menu complet. Note : la valeur de la claim est égale au nom de la policy correspondante dans le controller de l'extension.
- [ ] Issue [#6](https://github.com/OSAMES/Base/issues/6) : outil de versioning (numéro de version + tag git)
- [ ] Issue [#9](https://github.com/OSAMES/Base/issues/9) : Test de la fonctionnalité de migration EF car on va avoir des modifications DB à gérer. Réaliser les fichiers de la migration initiale et des migrations suivantes quand le besoin s'en fait sentir.
- [ ] Issue [#10](https://github.com/OSAMES/Base/issues/10) : Réaliser, dans le dashboard, menu Administration>Extensions, une page de gestion des extensions installées (lister, réinitialiser, désactiver, activer). Faire l'analyse détaillée, l'idée est de dire à ExtCore de ne pas charger d'extensions du sous-répertoire, et y stocker les extensions désactivées. Voir <https://github.com/ExtCore/ExtCore/issues/44> et l'issue [#10](../issues/10) car c'est mieux décrit qu'ici, l'ensemble des choses à faire.
- [ ] Réalisation d'un rendu de page selon le droit RO ou RW. Dans le projet Infrastructure, créer une classe abstraite ViewModelBase avec une propriété bool ReadOnly qui sera positionnée par le controller. Il sera la base de tous les ViewModels.
- [ ] Réalisation du code de sauvegarde de la page/contrôle que bien RW
- [ ] Analyse complémentaire des modules à réaliser
- [ ] Interface d'administration dans Base: extension Barebone.Security.Administration, déclarer 8 policies (2 par page/controller) et les utiliser dans les controllers.
    - [ ] Composants MVC : permissions
    - [ ] Composants MVC :  : rôles et leurs permissions
    - [ ] Composants MVC  : utilisateurs et leurs rôles
    - [ ] Composants MVC  : utilisateurs et leurs permissions
    - [ ] Composants MVC  : groupes et leurs permissions

2e étape
- [ ] Réflexion sur l'internationalisation et implémentation