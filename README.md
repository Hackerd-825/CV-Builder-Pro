# ✦ CV Builder Pro

**CV Builder Pro** est une application web interactive et moderne entièrement contenue dans un **fichier unique (Single-File HTML)**. Elle permet de créer, personnaliser en temps réel et exporter un CV professionnel au format PDF grâce à la bibliothèque `html2pdf.js`.

---

## ✨ Fonctionnalités principales

* **Éditeur en temps réel (Split-Screen) :** Visualisez instantanément chaque modification apportée à votre CV dans l'aperçu dynamique à droite.
* **Gestion complète du profil :**
* **Identité & Coordonnées :** Prénom, nom, titre du poste, email, téléphone, adresse, site web/LinkedIn.
* **Photo de profil :** Intégration et encodage direct de votre image locale dans le PDF.
* **Résumé professionnel :** Description courte pour valoriser vos objectifs.


* **Parcours dynamique :**
* Ajout, modification et suppression illimités d'**expériences professionnelles**.
* Ajout, modification et suppression illimités de **formations**.


* **Compétences & Langues :**
* Saisie libre des compétences et des qualités.
* Gestion des langues parlées avec indication du niveau (ex: *Courant*, *Niveau C1*).


* **Personnalisation du style :**
* Sélecteur de couleur dynamique pour la barre latérale du CV.
* Choix de l'affichage des compétences et qualités (sous forme de **liste à puces** ou de **tags / badges**).


* **Export PDF Haute Qualité :** Génération instantanée et téléchargement d'un fichier PDF au format A4 optimisé pour l'impression ou l'envoi par e-mail (`CV_Prenom_NOM.pdf`).

---

## 🚀 Utilisation rapide

Aucune installation complexe, aucun serveur Node.js ou outil de build n'est requis !

1. Téléchargez ou copiez le code source dans un fichier nommé `index.html`.
2. Double-cliquez sur le fichier pour l'ouvrir dans **n'importe quel navigateur web moderne** (Chrome, Firefox, Edge, Safari).
3. Remplissez les champs de l'éditeur, personnalisez le design et cliquez sur **« ⬇ Télécharger en PDF »**.

---

## 🛠️ Stack Technique

* **HTML5 / CSS3 :** Utilisation des grilles CSS (`CSS Grid`) et de variables de style pour un design épuré, moderne et responsive.
* **JavaScript (Vanilla) :** Gestion de l'état global (`state`), manipulation du DOM et réactivité en temps réel sans framework lourd.
* **html2pdf.js :** Librairie externe (chargée via CDN) combinant `html2canvas` et `jsPDF` pour convertir fidèlement le rendu HTML en document PDF.
