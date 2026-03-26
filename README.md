"# lab5-android" 
# 📱 Converter Tabs App (Android - Java)

## 📌 Description

Cette application Android permet de convertir :

* 🌡️ les **températures** (Celsius ↔ Fahrenheit)
* 📏 les **distances** (Kilomètres ↔ Miles)

Elle est composée de deux onglets (tabs) utilisant **Fragments** et **ViewPager2**.

---

## 🎯 Objectifs du Lab

* Manipuler les **Fragments**
* Utiliser **ViewPager2 + TabLayout**
* Implémenter des conversions simples
* Gérer les événements utilisateur (boutons, radio buttons)
* Ajouter une confirmation lors de la fermeture de l’application

---

## 🧱 Architecture du projet

```
MainActivity.java
│
├── ViewPagerAdapter.java
│
├── TempFragment.java
├── DistanceFragment.java
│
└── res/layout/
    ├── activity_main.xml
    ├── fragment_temp.xml
    └── fragment_distance.xml
```

---

## ⚙️ Fonctionnalités

### 🌡️ Onglet Température

* Conversion :

  * Celsius → Fahrenheit
  * Fahrenheit → Celsius
* Saisie d’une valeur
* Affichage du résultat

### 📏 Onglet Distance

* Conversion :

  * Km → Miles
  * Miles → Km
* Saisie d’une valeur
* Affichage du résultat

---

## 🔢 Formules utilisées

* **C → F** :
  `F = (C × 9/5) + 32`

* **F → C** :
  `C = (F − 32) × 5/9`

* **Km → Miles** :
  `Miles = Km × 0.621`

* **Miles → Km** :
  `Km = Miles ÷ 0.621`

---

## 🚪 Gestion de la sortie

Lorsque l’utilisateur appuie sur le bouton retour :

* Une boîte de dialogue s’affiche
* Confirmation demandée avant de quitter l’application

---

## 🛠️ Technologies utilisées

* Java
* Android Studio
* ViewPager2
* TabLayout (Material Design)
* Fragments

---

## 🎬 Démo

### 📷 Interface principale

* Deux onglets : Température et Distance
* Interface simple et intuitive
* 


https://github.com/user-attachments/assets/f3c479d4-6089-47bb-86d4-e6bfbd4c486d


### 🔁 Exemple 1 : Température

<img width="567" height="464" alt="image" src="https://github.com/user-attachments/assets/4c19f770-fe52-49df-b513-29669c3a42f7" />


### 🔁 Exemple 2 : Distance
<img width="568" height="437" alt="image" src="https://github.com/user-attachments/assets/25636e87-8f4f-4213-b541-d4f5d482f415" />


---

## 👨‍💻 Auteur

* Nom : NOUHAYLA SABIQ
* Module : Programmation Mobile
* Encadrant : M.LACHGUAR

---

## ✅ Conclusion

Ce lab permet de comprendre :

* la navigation avec onglets
* la gestion des fragments
* l’interaction utilisateur dans Android

---
