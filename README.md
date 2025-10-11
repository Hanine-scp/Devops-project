Description du projet

Ce projet a été réalisé dans le cadre d’un Devoir Surveillé (DS) dont l’objectif principal est la mise en place d’un pipeline CI/CD complet avec **Jenkins** pour un projet **Java/Maven**. L’environnement de travail, incluant **Jenkins**, **SonarQube** et **Docker**, étant déjà installé, le but est de construire un pipeline automatisé capable de cloner le projet depuis **GitHub**, de le compiler et le builder à l’aide de **Maven**, d’analyser la qualité du code avec **SonarQube**, puis de générer une image Docker prête à être déployée. Après avoir décompressé le projet fourni (*StudentDashboard.zip*), il a été poussé dans un dépôt GitHub, puis intégré dans un job **Pipeline** sur Jenkins à l’aide d’un fichier **Jenkinsfile** propre et structuré.
Ce pipeline suit plusieurs étapes essentielles : récupération du code source, compilation et construction de l’application, analyse de la qualité logicielle, et enfin création d’une image Docker. 
Les livrables attendus incluent le dépôt GitHub contenant le projet et le Jenkinsfile, ainsi que des captures d’écran montrant l’exécution complète du pipeline, le rapport d’analyse SonarQube et la création réussie de l’image Docker. 
L’objectif final de ce travail est de maîtriser l’automatisation du cycle d’intégration et de déploiement continu, d’assurer la qualité logicielle à travers SonarQube, et de préparer l’application à une mise en production grâce à Docker.


