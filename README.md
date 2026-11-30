# Interconnexion de forêts Active Directory et PKI d'entreprise sous Windows Server 2019

Ce laboratoire est la suite logique du [déploiement d'une infrastructure Active Directory et d'un serveur de fichiers](https://github.com/ordinotech/windows-server-ad-file-server). Il reprend son domaine `contosoGL.com`, son contrôleur de domaine et son serveur de fichiers `SRV-FS01`.

Laboratoire de mise en place d'une relation d'approbation de forêt bidirectionnelle entre deux domaines Active Directory indépendants (`contosoGL.com` et `fabrikam.com`), avec authentification sélective, imbrication de groupes de type AGUDLP pour l'accès à un partage de fichiers, puis déploiement d'une autorité de certification d'entreprise (AD CS) avec inscription automatique des certificats par GPO, inscription manuelle par le web et authentification IIS par certificat client.

![Bannière](images/001-banniere.png)

## Objectifs

- Interconnecter deux forêts Active Directory par un Forest Trust bidirectionnel.
- Restreindre l'accès inter-forêts avec l'authentification sélective.
- Appliquer la chaîne de groupes AGUDLP pour attribuer des permissions NTFS à des utilisateurs d'une autre forêt.
- Déployer une Enterprise Root CA (RSA 4096 bits, SHA-256).
- Automatiser l'inscription des certificats utilisateur et ordinateur avec des modèles dupliqués et une GPO.
- Diagnostiquer les problèmes courants : redirecteurs DNS, droits de partage, points de distribution CRL.

## Prérequis

Ce laboratoire prolonge celui consacré à [l'infrastructure Active Directory et au serveur de fichiers](https://github.com/ordinotech/windows-server-ad-file-server). Il suppose en place :

- Un contrôleur de domaine `contosoGL.com` opérationnel (`DC`, 10.0.0.128).
- Un serveur de fichiers `SRV-FS01` membre de ce domaine.
- Un poste Windows 10 joint à `contosoGL.com`.
- Un second serveur Windows Server 2019 vierge, destiné à devenir le contrôleur de la forêt `fabrikam.com`.
- Un second poste Windows 10 pour le domaine `fabrikam.com`.
- Un hyperviseur (VMware Workstation dans ce laboratoire) et un réseau commun 10.0.0.0/24 entre toutes les machines.

## Architecture

| Machine | Rôle | Adresse IP |
|---|---|---|
| `DC` | Contrôleur de domaine `contosoGL.com`, DNS, AD CS (CA racine d'entreprise), IIS | 10.0.0.128 |
| `DC01` | Contrôleur de domaine `fabrikam.com`, DNS | 10.0.0.130 |
| `SRV-FS01` | Serveur de fichiers membre de `contosoGL.com` | 10.0.0.129 |
| `Win10-Client` | Poste joint à `contosoGL.com` (tests PKI) | DHCP, DNS 10.0.0.128 |
| `ClientFabrikam` | Poste joint à `fabrikam.com` (tests inter-forêts) | DHCP, DNS 10.0.0.130 |

`contosoGL.com` héberge les ressources (partage de fichiers, PKI). `fabrikam.com` représente une filiale dont les employés du service Ventes doivent collaborer sur un dossier commun hébergé chez `contosoGL.com`.

Le chemin d'accès suit la chaîne AGUDLP :

```
Utilisateur Fabrikam
   -> Groupe global GG-Ventes-Fabrikam (fabrikam.com)
      -> Groupe universel UG-Projets-Commun (fabrikam.com)
         -> Groupe de domaine local DLG-Acces-Modif-Projets (contosoGL.com)
            -> Permissions NTFS Modify sur C:\Projets_Communs
```

## Section 1 : préparation du domaine fabrikam.com

### Adressage et nom du serveur

Un contrôleur de domaine doit disposer d'une adresse IP fixe, car les autres machines le localisent par son adresse. Le serveur prend l'adresse 10.0.0.130, son DNS préféré pointe sur lui-même (127.0.0.1) puisqu'il hébergera le rôle DNS, et il est renommé `DC01` avant la promotion : renommer un contrôleur de domaine après coup est nettement plus délicat.

![Renommage en DC01](images/002-fabrikam-nom-dc01.png)

![IP statique du serveur](images/003-fabrikam-ip-statique.png)

![Propriétés du serveur après renommage](images/004-fabrikam-proprietes-serveur.png)

### Installation d'AD DS et création de la forêt

Les rôles AD DS et DNS sont installés, puis le serveur est promu avec l'option *Add a new forest* et le nom racine `fabrikam.com`. Les niveaux fonctionnels sont alignés sur la plus ancienne version de Windows Server présente dans l'environnement (Windows Server 2016 ici). Le mot de passe DSRM sert au démarrage en mode restauration des services d'annuaire si l'AD ne démarre plus.

![Rôles AD DS et DNS](images/005-fabrikam-installation-roles.png)

![Nouvelle forêt fabrikam.com](images/006-fabrikam-nouvelle-foret.png)

![Nom NetBIOS FABRIKAM](images/007-fabrikam-nom-netbios.png)

![Récapitulatif de la promotion](images/008-fabrikam-recapitulatif-promotion.png)

![Ouverture d'ADUC depuis Server Manager](images/009-fabrikam-outils-aduc.png)

### Unités d'organisation et utilisateurs

Une OU `Ventes` est créée dans chaque domaine. `VentesUserF1` (domaine `fabrikam.com`) représente l'employé qui devra accéder aux ressources de `contosoGL.com`. `VentesUser1` (domaine `contosoGL.com`) représente un employé local.

Dans `fabrikam.com` :

![VentesUserF1 dans fabrikam.com](images/010-fabrikam-utilisateur-ventesuserf1.png)

Dans `contosoGL.com` :

![VentesUser1 dans contosoGL.com](images/011-contoso-utilisateur-ventesuser1.png)

### Jonction des clients

Le DNS du client doit d'abord pointer vers le contrôleur du domaine cible, sinon le nom de domaine ne se résout pas et la jonction échoue. Le type d'appartenance passe ensuite de *Workgroup* à *Domain*, avec les identifiants d'un compte administrateur du domaine. Après redémarrage, l'objet ordinateur apparaît dans le conteneur *Computers* d'ADUC.

Poste de `contosoGL.com` :

![Configuration IP du client contosoGL](images/012-client-contoso-ipconfig.png)

Poste de `fabrikam.com` :

![Renommage du client Fabrikam](images/013-client-fabrikam-renommage.png)

![DNS du client pointant sur 10.0.0.130](images/014-client-fabrikam-dns.png)

![Identifiants de jonction](images/015-client-fabrikam-jonction-identifiants.png)

![Bienvenue dans le domaine FABRIKAM](images/016-client-fabrikam-bienvenue.png)

![whoami sur le client Fabrikam](images/017-client-fabrikam-whoami.png)

![Client présent dans ADUC](images/018-fabrikam-aduc-ordinateur-client.png)

## Section 2 : Forest Trust bidirectionnel

### Redirecteurs DNS conditionnels

Un Forest Trust est une relation de confiance entre deux forêts entières, transitive contrairement à un External Trust limité à un seul domaine. Avant de créer l'approbation, chaque contrôleur doit pouvoir résoudre les noms de l'autre forêt. Sans redirecteurs conditionnels des deux côtés, l'assistant de création ne trouve pas le contrôleur distant et propose un trust de type Kerberos *Realm*, ce qui trahit un problème de résolution de noms.

![Assistant proposant un Realm trust faute de résolution DNS](images/019-trust-erreur-realm.png)

Sur `contosoGL.com`, un redirecteur conditionnel pour `fabrikam.com` vers 10.0.0.130 :

![Redirecteur conditionnel côté contosoGL](images/020-dns-redirecteur-contoso.png)

Sur `fabrikam.com`, un redirecteur conditionnel pour `contosoGL.com` vers 10.0.0.128 :

![Redirecteur conditionnel côté fabrikam](images/021-dns-redirecteur-fabrikam.png)

La résolution est validée par un `ping` du nom de domaine distant depuis chaque contrôleur.

### Création de l'approbation

Depuis *Active Directory Domains and Trusts* sur `DC`, l'assistant *New Trust* est lancé avec les choix suivants :

- Type : *Forest trust*, transitif entre deux forêts.
- Direction : *Two-way*, les utilisateurs de chaque forêt pouvant être authentifiés dans l'autre.
- Identifiants : un compte administrateur de la forêt distante (`FABRIKAM\Administrator`).
- Authentification sortante : *Selective authentication*, pour qu'aucun utilisateur de `fabrikam.com` n'accède aux ressources de `contosoGL.com` sans autorisation explicite sur le serveur de destination.

![Type d'approbation : Forest trust](images/022-trust-type-foret.png)

![Direction bidirectionnelle](images/023-trust-direction-bidirectionnel.png)

![Identifiants du domaine distant](images/024-trust-identifiants-fabrikam.png)

![Niveau d'authentification : sélective](images/025-trust-niveau-authentification.png)

![Fin de l'assistant](images/026-trust-assistant-termine.png)

![Approbation listée dans les propriétés du domaine](images/027-trust-proprietes.png)

![Onglet Authentication](images/028-trust-onglet-authentification.png)

### Validation de l'approbation

Trois outils servent à vérifier l'état de l'approbation :

- `netdom` : gestion en ligne de commande des approbations, des jonctions et des noms DNS.
- `nltest` : diagnostic des canaux sécurisés entre contrôleurs de domaine.
- `/sc_verify` : vérification du canal sécurisé entre le contrôleur local et le domaine distant.

![nltest /sc_verify:fabrikam.com](images/029-validation-nltest.png)

Création de l'approbation en ligne de commande (le mot de passe est masqué) :

![netdom trust](images/030-validation-netdom.png)

![Validation de l'approbation](images/031-validation-trust-valide.png)

### Activation de l'authentification sélective

L'option est vérifiée du côté de chaque forêt, dans l'onglet *Authentication* des propriétés de l'approbation.

![Validation du sens entrant](images/032-selective-validation-entrant.png)

![Authentification sélective côté fabrikam](images/033-selective-fabrikam-1.png)

![Confirmation de l'option](images/034-selective-fabrikam-2.png)

## Section 3 : groupes et imbrication (AGUDLP)

Les groupes globaux ne contiennent que des comptes de leur propre domaine et ne peuvent pas être membres directs d'un groupe local d'une autre forêt. Un groupe universel sert d'intermédiaire visible dans les deux forêts.

Dans `fabrikam.com`, le groupe global `GG-Ventes-Fabrikam` regroupe les utilisateurs du service Ventes (VentesUserF1) :

![GG-Ventes-Fabrikam](images/035-groupe-global-gg-ventes-fabrikam.png)

Toujours dans `fabrikam.com`, le groupe universel `UG-Projets-Commun` contient le groupe global :

![UG-Projets-Commun](images/036-groupe-universel-ug-projets-commun.png)

Dans `contosoGL.com`, le groupe de domaine local `DLG-Acces-Modif-Projets` reçoit les permissions sur la ressource. Un groupe de domaine local peut accueillir des membres de n'importe quel domaine ou forêt approuvé. Le groupe `GG-Ventes-Fabrikam` y est ajouté :

![DLG-Acces-Modif-Projets](images/037-groupe-domain-local-dlg-acces-modif.png)

## Section 4 : dossier partagé et permissions

Lors d'un accès par le réseau, les permissions de partage et les permissions NTFS se cumulent, et la plus restrictive l'emporte. Un dossier `C:\Projets_Communs` est créé sur `SRV-FS01` et partagé sous le nom `Projets_Commun`. Le groupe `Domain Users` reçoit d'abord la lecture sur le partage (accès réseau minimal).

![Permissions de partage](images/038-partage-permissions-dlg.png)

![Partage Projets_Commun](images/039-partage-proprietes-projets-communs.png)

Côté NTFS, le groupe `DLG-Acces-Modif-Projets` reçoit *Modify*, `Administrators` et `SYSTEM` conservent le contrôle total, et les entrées par défaut (`Everyone`, `Users`) sont retirées.

![Entrée NTFS pour le groupe DLG](images/040-ntfs-entree-dlg.png)

![Paramètres de sécurité avancés](images/041-ntfs-parametres-avances.png)

## Section 5 : tests et dépannage

### Premier test : accès bloqué par l'authentification sélective

Depuis `ClientFabrikam`, `VentesUserF1` tente d'ouvrir `\\SRV-FS01`. L'accès échoue avec un message évoquant un pare-feu d'authentification : c'est le comportement attendu de l'authentification sélective.

![Accès refusé par l'authentification sélective](images/042-test-acces-refuse-pare-feu.png)

### Dépannage 1 : droit Allowed to authenticate

Avec l'authentification sélective, le droit *Allowed to authenticate* doit être accordé explicitement sur l'objet ordinateur du serveur de ressources. Dans ADUC, sur les propriétés de l'objet `SRV-FS01`, onglet *Security*, le groupe `GG-Ventes-Fabrikam` est ajouté (avec les identifiants de la forêt `fabrikam.com` pour résoudre le groupe), puis le droit est coché.

![Ajout du groupe sur l'objet ordinateur](images/043-depannage-allowed-to-authenticate-ajout.png)

![Droit Allowed to authenticate](images/044-depannage-allowed-to-authenticate-coche.png)

### Deuxième test : accès au partage refusé

Le serveur est désormais joignable et le partage visible, mais l'ouverture du dossier échoue.

![Accès au partage refusé](images/045-test-acces-partage-refuse.png)

### Dépannage 2 : permissions de partage

Le diagnostic passe par l'onglet *Effective Access* des paramètres de sécurité avancés, en évaluant le groupe `DLG-Acces-Modif-Projets`. Toutes les permissions sont bloquées par le niveau *Share* : `Domain Users` est un groupe global qui ne contient que des comptes du domaine `contosoGL.com`, de sorte que l'utilisateur de la forêt approuvée n'y entre pas, et le partage reste limité à *Read*.

![Accès effectif avant correction](images/046-depannage-acces-effectif-avant.png)

La correction recommandée consiste à accorder *Full Control* sur le partage au groupe `DLG-Acces-Modif-Projets`, la restriction réelle étant ensuite assurée par les permissions NTFS.

![Full Control sur le partage pour le groupe DLG](images/047-depannage-partage-dlg-full-control.png)

Les permissions effectives du groupe se limitent alors à *Modify*, c'est-à-dire à celles du NTFS (les droits de modification des permissions et de propriété restent refusés).

![Accès effectif après correction](images/048-depannage-acces-effectif-apres.png)

### Troisième test : lecture, écriture et suppression

`VentesUserF1` crée, modifie puis supprime des fichiers dans le dossier partagé.

![Fichiers créés dans le partage](images/049-test-fichiers-crees.png)

![Modification d'un fichier](images/050-test-modification-bloc-notes.png)

![Confirmation de suppression](images/051-test-suppression-confirmation.png)

![Résultat après suppression](images/052-test-suppression-resultat.png)

## Section 6 : préparation de la PKI

Les GPO d'inscription automatique sont liées à des OU précises. Deux OU sont créées dans `contosoGL.com` : `Utilisateurs-PKI`, qui accueille l'utilisateur de test `TestUserPKI`, et `Ordinateurs-PKI`, destinée au poste client.

![OU PKI et utilisateur de test](images/053-pki-ou-et-utilisateur-test.png)

Le client doit être déplacé manuellement depuis le conteneur *Computers* par défaut, car une GPO ne peut pas être liée à un conteneur (seulement à un site, un domaine ou une OU).

![Déplacement du client](images/054-pki-deplacement-client.png)

![Client dans l'OU Ordinateurs-PKI](images/055-pki-client-dans-ou.png)

## Section 7 : Enterprise Root CA

Sur `DC`, le rôle *Active Directory Certificate Services* est installé avec deux services : *Certification Authority* et *Certification Authority Web Enrollment* (demandes par navigateur, qui installe aussi IIS).

![Fonctionnalités requises pour AD CS](images/056-adcs-fonctionnalites-requises.png)

![Confirmation de l'installation](images/057-adcs-confirmation-installation.png)

Choix de configuration :

- **Enterprise CA** plutôt que Standalone : intégration à Active Directory, publication automatique des certificats, modèles de certificats et inscription automatique par GPO.
- **Root CA** : première autorité de l'infrastructure. En production, une racine hors ligne et une CA subordonnée seraient préférables.
- **RSA 4096 bits** et **SHA-256**, validité de 5 ans.
- Nom de l'autorité : `contosoGL-Root-CA`.

![Enterprise CA](images/058-adcs-type-installation.png)

![Root CA](images/059-adcs-type-ca-racine.png)

![Cryptographie](images/060-adcs-cryptographie.png)

![Nom de la CA](images/061-adcs-nom-ca.png)

![Durée de validité](images/062-adcs-duree-validite.png)

![Confirmation de la configuration](images/063-adcs-confirmation-configuration.png)

![Configuration réussie](images/064-adcs-resultats.png)

## Section 8 : modèles de certificats et inscription automatique

### Modèles dupliqués

Plutôt que de partir de zéro, les modèles *Computer* et *User* sont dupliqués puis personnalisés. `Computer-Auth-Contoso` sert à authentifier les machines et `User-Auth-Contoso` les utilisateurs. Dans l'onglet *Security*, les droits *Enroll* et *Autoenroll* sont accordés à `Authenticated Users`, ce qui couvre l'ensemble des machines et utilisateurs du domaine.

Modèle `Computer-Auth-Contoso` (validité 1 an, renouvellement 6 semaines, nom construit depuis l'AD avec le nom DNS) :

![Général](images/065-modele-ordinateur-general.png)

![Nom de l'objet](images/066-modele-ordinateur-nom-objet.png)

![Sécurité](images/067-modele-ordinateur-securite.png)

![Extensions](images/068-modele-ordinateur-extensions.png)

Modèle `User-Auth-Contoso` (publication dans l'AD, nom distinctif complet et UPN) :

![Général](images/069-modele-utilisateur-general.png)

![Nom de l'objet](images/070-modele-utilisateur-nom-objet.png)

![Extensions](images/071-modele-utilisateur-extensions.png)

![Sécurité](images/072-modele-utilisateur-securite.png)

### Publication des modèles

Les deux modèles sont publiés sur la CA et apparaissent dans *Certificate Templates*.

![Modèles publiés](images/073-modeles-publies.png)

### GPO d'inscription automatique

La GPO `PKI-AutoEnrollment` active l'inscription automatique dans *Public Key Policies* pour la configuration ordinateur et la configuration utilisateur. Les options *Renew expired certificates* et *Update certificates that use certificate templates* permettent au client de remplacer automatiquement un certificat qui expire ou dont le modèle a changé.

![Éditeur de GPO, configuration ordinateur](images/074-gpo-editeur-ordinateur.png)

![Auto-Enrollment, configuration ordinateur](images/075-gpo-autoenrollment-ordinateur.png)

![Auto-Enrollment, configuration utilisateur](images/076-gpo-autoenrollment-utilisateur.png)

La GPO est liée aux deux OU, `Ordinateurs-PKI` et `Utilisateurs-PKI` :

![Sélection de la GPO à lier](images/077-gpo-selection-lien.png)

![GPO liée aux deux OU](images/078-gpo-liens-ou.png)

## Section 9 : tests d'inscription depuis le client

### Inscription automatique

Après `gpupdate /force`, la console `certmgr.msc` montre le certificat utilisateur `User-Auth-Contoso` (magasin personnel de l'utilisateur) et le certificat machine `Computer-Auth-Contoso` (magasin de l'ordinateur local). `certutil -pulse` peut accélérer le processus si l'inscription ne se déclenche pas.

![Certificats obtenus par inscription automatique](images/079-enrollment-auto-gpupdate.png)

### Inscription manuelle par le web

Le portail `https://dc.contosogl.com/certsrv` est exposé par IIS sur le contrôleur. Une liaison HTTPS est ajoutée au site par défaut, avec un certificat de la CA.

![Liaison HTTPS du site par défaut](images/080-iis-liaison-https.png)

![Certificat du serveur](images/081-iis-certificat-serveur.png)

![Site par défaut](images/082-iis-site-par-defaut.png)

Depuis le client, `TestUserPKI` s'authentifie sur le portail avec ses identifiants de domaine.

![Fenêtre d'authentification](images/083-web-enrollment-authentification.png)

![Identifiants de TestUserPKI](images/084-web-enrollment-identifiants.png)

![Accueil du portail](images/085-web-enrollment-accueil.png)

La demande manuelle exige une requête de signature (CSR) générée au préalable depuis `certmgr.msc`. Soumettre le formulaire sans la coller provoque une erreur.

![Demande de certificat](images/086-web-enrollment-demande.png)

![Demande vide refusée](images/087-web-enrollment-demande-vide.png)

La requête est collée avec le modèle `User-Auth-Contoso`, puis le certificat émis est téléchargé et importé dans le magasin de l'utilisateur.

![CSR soumise](images/088-web-enrollment-csr.png)

![Certificat émis](images/089-web-enrollment-certificat-emis.png)

![Ouverture du fichier téléchargé](images/090-web-enrollment-ouverture-fichier.png)

![Certificat](images/091-web-enrollment-certificat.png)

![Assistant d'importation](images/092-web-enrollment-assistant-import.png)

![Fin de l'import](images/093-web-enrollment-fin-import.png)

![Import réussi](images/094-web-enrollment-import-reussi.png)

L'utilisateur dispose alors de deux certificats distincts, l'un obtenu automatiquement, l'autre manuellement.

![Deux certificats dans le magasin personnel](images/095-deux-certificats-utilisateur.png)

![Détails du premier certificat](images/096-certificat-auto-details.png)

![Détails du second certificat](images/097-certificat-manuel-details.png)

## Section 10 : authentification par certificat et vérification CRL/AIA

### Authentification IIS par certificat client

Le site IIS est configuré avec SSL obligatoire et *Client certificates : Require*. À la navigation, le navigateur propose de choisir un certificat client. Si la CA est reconnue comme approuvée et le certificat valide, l'accès est accordé sans mot de passe.

![SSL requis et certificat client exigé](images/098-iis-ssl-certificat-client-requis.png)

![Sélection du certificat dans le navigateur](images/099-test-selection-certificat-navigateur.png)

![Accès accordé à la page IIS](images/100-test-page-iis-acces-accorde.png)

### Dépannage : points de distribution CRL/AIA

Un certificat valide peut être rejeté si le client ne parvient pas à vérifier sa révocation. Chaque certificat contient les URL du point de distribution de la CRL (CDP) et de l'information d'accès à l'autorité (AIA). Les certificats émis ici n'exposent qu'un chemin LDAP, inutilisable par un client qui ne fait pas partie du réseau interne.

![Seul un lien LDAP dans le certificat](images/101-crl-aia-ldap-seulement.png)

Une extension HTTP est ajoutée dans les propriétés de la CA (onglet *Extensions*, *CRL Distribution Point*), avec *Include in the CDP extension of issued certificates* coché :

```
http://<ServerDNSName>/CertEnroll/<CaName><CRLNameSuffix><DeltaCRLAllowed>.crl
```

![Extension HTTP du CDP](images/102-crl-cdp-extension-http.png)

Les certificats déjà émis ne contiennent pas la nouvelle URL. Ils sont supprimés du magasin personnel depuis `certmgr.msc`, puis `gpupdate /force` provoque une nouvelle inscription avec la nouvelle extension.

![Nouveau certificat avec l'URL HTTP](images/103-crl-nouveau-certificat.png)

Avant la modification :

![Avant](images/104-crl-avant-1.png)

![Avant, suite](images/105-crl-avant-2.png)

Après la modification, la CRL est récupérable par un simple navigateur via HTTP :

![Après](images/106-crl-apres-1.png)

![Après, suite](images/107-crl-apres-2.png)

## Bilan

La chaîne AGUDLP réduit l'accès de la filiale à un seul groupe de domaine local, et l'authentification sélective exige un accord explicite sur chaque serveur de ressources. Côté trust, trois blocages se sont enchaînés : redirecteurs DNS absents, droit *Allowed to authenticate* manquant, puis droits de partage limités par un groupe global. Chacun relève d'une couche différente, ce qui rend l'ordre du diagnostic plus utile que n'importe quelle commande.

Côté PKI, les modèles dupliqués et la GPO d'inscription automatique évitent toute intervention sur les postes, à condition que les URL de révocation soient joignables en HTTP. Une racine unique et en ligne convient à un laboratoire ; ailleurs, une racine hors ligne et une CA subordonnée seraient de mise.
