#  Projet : Gestion des Réservations de Salles

**Technologies :** JPA – Hibernate – H2 Database  

---

##  Description

Ce projet consiste à développer une application de gestion de réservations de salles en utilisant :  

- **JPA (Java Persistence API)**  
- **Hibernate ORM**  
- **Base de données H2** (en mémoire)  
- **Maven**  

### Objectifs

-  Recherche des salles disponibles par créneau horaire  
-  Recherche multi-critères (capacité, bâtiment, étage…)  
-  Pagination des résultats  

---

##  Environnement d’Exécution

- **Java :** OpenJDK 25  
- **IDE :** IntelliJ IDEA  
- **Base de données :** H2 (en mémoire)  
- **ORM :** Hibernate 5.6.5.Final  

---
## 📁 Structure du projet
![alt text](screenshots/img0.jpg)

##  Lancement de l’Application

L’exécution démarre avec :  
`com.example.App`

---

##  Initialisation de la Base de Données

Au démarrage :  

- Hibernate configure la connexion  
- Les tables sont supprimées si elles existent  
- Les tables sont recréées automatiquement  
- Les contraintes (clé étrangère, unique) sont ajoutées  
- Les données de test sont insérées  

###  Screenshots

  

- **Screenshot 1 – Création des Tables**  
  ![Screenshot 1](screenshots/img1.jpg) 
  ![Screenshot 1](screenshots/img2.jpg)
  ![Screenshot 1](screenshots/img3.jpg)
  ![Screenshot 1](screenshots/img4.jpg) 


- **Screenshot 2 – Insertion des Données de Test**  
  ![Screenshot 1](screenshots/img5.jpg) 
  ![Screenshot 1](screenshots/img6.jpg)
  ![Screenshot 1](screenshots/img7.jpg)

---

## 🔎 Test 1 : Recherche des Salles Disponibles

Deux recherches sont effectuées avec deux créneaux différents.  

###  Screenshots

- **Screenshot 4 – Créneau 1**  
  ![Screenshot 1](screenshots/img8.jpg) 
  ![Screenshot 1](screenshots/img9.jpg)

- **Screenshot 5 – Créneau 2**  
  ![Screenshot 1](screenshots/img10.jpg) 
  ![Screenshot 1](screenshots/img11.jpg) 

---

##  Test 2 : Recherche Multi-Critères

Filtrer les salles selon différents critères.  

###  Screenshots

- **Screenshot 6 – Capacité ≥ 30**  
  
  ![Screenshot 1](screenshots/img12.jpg)  


- **Screenshot 7 – Recherche par Bâtiment**  
  ![Screenshot 1](screenshots/img14.jpg)  
 
- **Screenshot 8 – Recherche Capacité + Étage**  
  ![Screenshot 1](screenshots/img16.jpg)  
   


---

##  Test 3 : Pagination

Paramètres :  

- Taille de page : 2  
- Total des salles : 5  
- Total des pages : 3  

###  Screenshots

- **Screenshot 9 – Nombre Total de Pages**  

  ![Screenshot 1](screenshots/img18.jpg)    

- **Screenshot 10 – Page 1**  
![Screenshot 1](screenshots/img19.jpg) 
- **Screenshot 11 – Page 2**  
![Screenshot 1](screenshots/img20.jpg) 
- **Screenshot 12 – Page 3**  
![Screenshot 1](screenshots/img21.jpg) 
- **Screenshot 13 – Informations Complètes de Pagination**  
![Screenshot 1](screenshots/img22.jpg) 
---

##  Fermeture de l’Application

- Suppression automatique des tables  
- Fermeture du pool de connexions  
- Message : Process finished with exit code 0  

**Screenshot 14 – Fermeture Hibernate**  
![Screenshot 1](screenshots/img23.jpg) 
![Screenshot 1](screenshots/img24.jpg) 

---

##  Conclusion

Ce projet a permis de :  

- Implémenter une requête pour trouver les salles disponibles par créneau horaire  
- Mettre en place une recherche multi-critères dynamique  
- Développer un système de pagination complet  
- Comprendre le cycle de vie d’Hibernate (création → insertion → requêtes → suppression)  

Ces fonctionnalités sont essentielles pour développer une application de réservation performante et bien structurée.