## Huddle Landing Page:
# Projet : Clone de Page d'Accueil Responsive

Ce projet est une reproduction fidèle (clone) de la page d'accueil d'une plateforme communautaire, en mettant l'accent sur l'implémentation d'un design entièrement **responsive** en utilisant **HTML5** et **CSS3 Flexbox**.

---

## Fonctionnalités

* **Design Responsive Complet :** La mise en page s'adapte parfaitement à toutes les tailles d'écran (Mobile, Tablette, Desktop).
* **Mise en Page Flexbox :** Utilisation intensive de Flexbox pour un alignement et une distribution de l'espace efficaces.
* **Gestion du Footer Avancée :** Implémentation d'un double alignement sur mobile : le **logo est ancré à gauche**, tandis que les autres blocs de contenu (liens, contact) sont **centrés**.
* **Icônes Sociales :** Intégration des icônes de contact et sociales via Font Awesome.
* **Effets d'Interaction :** Effets de survol (`:hover`) sur les boutons et les icônes sociales.

---

## Technologies

| Élément | Technologie |
| :--- | :--- |
| **Structure** | HTML5 (Sémantique) |
| **Style & Layout** | CSS3 (Flexbox et Media Queries) |
| **Typographie** | Google Fonts (Poppins & Open Sans) |
| **Icônes** | Font Awesome |

---

## Notes de Responsive Design

Le responsive est géré principalement par les media queries à **1200px** et **768px**.

* **Alignement Sélectif du Footer (≤ 768px)** :
    * Le conteneur (`.element-paragh`) utilise `align-items: flex-start;` pour ancrer la ligne de base à gauche (où se trouve le logo).
    * Les blocs de contenu (`.element1`, `.liste`, `.icons`) utilisent `margin-left: auto; margin-right: auto;` pour se centrer **dans l'espace disponible** sous le logo, réalisant ainsi l'effet de double alignement désiré.


---
# Le projet :
![La capture du haeder de la page](./images/Capture.png)