# **SuiviUsagerPro - Guide de l'utilisateur**

## **Introduction**
**SuiviUsagerPro** est une application de bureau portable conçue pour aider les conseillers numériques à gérer leurs usagers et ateliers.

## **Configuration requise**
- **Système d'exploitation** : Windows 10 ou plus récent
- **Espace disque** : 100 Mo minimum
- **RAM** : 4 Go recommandé
- **Résolution d'écran** : 1280x720 minimum

## **Installation**
1. Téléchargez le fichier `SuiviUsagerPro.exe` depuis ce [[lien](https://github.com/Idao-dev/Suivi_Usager_Pro/releases/download/NewReleases/SuiviUsagerPro_v1.0.2.exe)](https://github.com/Idao-dev/Suivi_Usager_Pro/releases/download/NewReleases/SuiviUsagerPro_v1.0.2.exe).
2. Placez le fichier `.exe` dans un dossier de votre choix.
3. Double-cliquez sur `SuiviUsagerPro.exe` pour lancer l'application.
4. Un dossier **"data"** sera automatiquement créé à côté de l'exécutable pour contenir la base de données.
5. Un sous-dossier **"exports"** dans **"data"** contiendra les sauvegardes au format `.csv`.

---

## **Fonctionnalités principales**

### **1. Tableau de bord**
- Vue d’ensemble des ateliers mensuels.
- Statistiques sur les types d'ateliers.
- Nombre total d'usagers et d'ateliers.
- Courbe mensuelle des 12 derniers mois.


### **2. Fonctionnalités globales**
- Barre de recherche rapide.
- Sélection du conseiller actif.

![Capture d'écran](https://github.com/Idao-dev/Suivi_Usager_Pro/blob/main/docs/specifications/Dashbord.png)

---

### **3. Gestion des usagers**
- Ajout de nouveaux usagers.
- Liste paginée avec fonction de recherche.
- Édition et suppression d’usagers.
- Ajout rapide d’ateliers pour un usager.

![Capture d'écran](https://github.com/Idao-dev/Suivi_Usager_Pro/blob/main/docs/specifications/user%20management.png)

---

### **4. Historique des ateliers**
- Consultation détaillée des ateliers réalisés.

---

### **5. Gestion des données**
- Exportation en CSV (usagers, ateliers, données complètes).
- Gestion RGPD (suppression des usagers inactifs).
- Importation de données.

---

### **6. Paramètres**
- Gestion des conseillers numériques.
- Personnalisation de l'interface.
- Configuration des options RGPD.

![Capture d'écran](https://github.com/Idao-dev/Suivi_Usager_Pro/blob/main/docs/specifications/Setting.png)

---

## **Sauvegarde et restauration**
- **Sauvegarde manuelle** : Copiez le dossier **"data"** dans un emplacement sécurisé.
- **Restauration** : Remplacez le dossier **"data"** dans le dossier contenant l'exécutable.

---

## **Guide rapide**

### **Ajouter un nouvel usager**
1. Cliquez sur **"Ajouter un usager"** dans le menu principal.
2. Remplissez les champs obligatoires (Nom, Prénom, Téléphone).
3. Ajoutez des informations supplémentaires si nécessaire.
4. Cliquez sur **"Valider"** pour créer le nouvel usager.

---

### **Enregistrer un atelier**
1. Recherchez l’usager via la barre de recherche ou la liste des usagers.
2. Cliquez sur **"Ajouter un atelier"** pour cet usager.
3. Sélectionnez la date, le type d'atelier et le conseiller.
4. Ajoutez une description, si nécessaire.
5. Indiquez si l’atelier est payant.
6. Cliquez sur **"Valider"**.

---

### **Exporter/Importer les données**
1. Accédez à **"Gestion des données"** dans le menu.
2. Sélectionnez le type de données à exporter/importer (usagers, ateliers ou toutes les données).
3. Cliquez sur **"Exporter"** pour générer le fichier, qui sera enregistré dans `../data/exports/`.

---

## **Options**

### **Gérer les ateliers payants**
1. Allez dans les **"Paramètres"**.
2. Dans la section **"Paramètres des ateliers"** :
   - Configurez le nombre d’ateliers avant un paiement.
   - Définissez quels types d’ateliers sont payants.

---

### **Gérer les conseillers**
1. Accédez aux **"Paramètres"**.
2. Dans **"Gestion des conseillers"** :
   - Ajoutez un nouveau conseiller en entrant son nom.
   - Supprimez un conseiller existant.

---

### **Confidentialité et RGPD**
**SuiviUsagerPro** est conçu pour respecter le RGPD :
- Les données sont stockées localement sur votre machine.
- Exportation ou suppression des données à la demande d’un usager.
- L'application ne collecte ni ne transmet de données personnelles.
- Configuration de la durée de conservation des données.

![Capture d'écran](https://github.com/Idao-dev/Suivi_Usager_Pro/blob/main/docs/specifications/Data%20management.png)

---

## **Résolution des problèmes courants**
- **L'application ne démarre pas** : Vérifiez vos droits d'exécution et assurez-vous que le fichier n'est pas bloqué.
- **Erreur de base de données** : Confirmez que le dossier **"data"** est présent et non corrompu.
- **Affichage incorrect** : Mettez à jour vos pilotes graphiques.

---

## **Support**
Pour toute assistance, rejoignez notre serveur [Discord](https://discord.gg/FD4DdWEQ) : [Discord](https://discord.gg/FD4DdWEQ).  
En cas de problème, sauvegardez le fichier `app.log` dans un autre emplacement et faites des captures d’écran pour faciliter le diagnostic.

