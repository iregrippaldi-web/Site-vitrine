# Journal des prompts et traçabilité IA – TP Site Vitrine (M2 STAPS)

**Projet :** Altitude & Foulées (Club de trail running et coaching à Annecy)  
**LLM utilisé :** Gemini

---

## Étape 1 : Définition de la stratégie marketing et des personas

### Prompt utilisé
> « Agis comme un consultant en marketing digital spécialisé dans le sport. Aide-moi à définir la stratégie complète d'un site vitrine pour un club de trail running et coaching en montagne basé à Annecy (Altitude & Foulées) destiné aux coureurs sur route qui veulent passer au trail. Rédige les 8 rubriques demandées : présentation, persona principal et secondaire, objectifs SMART, définition des leads, pipeline de conversion, KPI, stratégie d'acquisition et contraintes RGPD. »

### Analyse critique et corrections apportées
- **Apports :** L'IA a structuré les 8 rubriques de façon cohérente avec les attentes du TP et a proposé des personas réalistes adaptés au bassin annécien (utilisation de Strava et d'Instagram).
- **Corrections :** J'ai ajusté les objectifs SMART et les volumes du pipeline (400 visiteurs/mois et 45 leads sur 3 mois) pour qu'ils soient réalistes pour un lancement local avec un petit budget de 350 €, et j'ai précisé les massifs locaux (Semnoz, Bauges).

---

## Étape 2 : Conception du questionnaire de collecte de leads (Google Forms)

### Prompt utilisé
> « Propose-moi une liste de 8 questions pertinentes et rapides à remplir pour un formulaire Google Forms destiné à convertir les visiteurs du site Altitude & Foulées en leads qualifiés, en intégrant le consentement RGPD. »

### Analyse critique et corrections apportées
- **Apports :** Les questions proposées couvrent bien l'identité, le niveau sportif, l'objectif et la source d'acquisition avec des choix multiples faciles à analyser dans Google Sheets.
- **Corrections :** J'ai rendu le numéro de téléphone facultatif afin de ne pas freiner la conversion des leads froids, et j'ai reformulé la case à cocher RGPD pour préciser la durée de conservation de 12 mois.

---

## Étape 3 : Génération de l'architecture HTML5 et de la feuille de style CSS3

### Prompt utilisé
> « Génère une feuille de style externe style.css moderne, responsive (avec viewport et media queries) et sans framework, ainsi que la structure HTML5 de la page d'accueil index.html et des pages offres.html, apropos.html, temoignages.html, formulaire.html et informations.html pour le site Altitude & Foulées. Intègre un menu identique sur toutes les pages et des appels à l'action clairs. »

### Analyse critique et corrections apportées
- **Apports :** Le code HTML/CSS généré est propre, sémantique, responsive sur mobile grâce aux grilles CSS et aux media queries, et partage une seule feuille de style externe.
- **Corrections :** J'ai vérifié tous les liens relatifs du menu sur chacune des 6 pages, intégré le lien réel de mon Google Forms (`https://forms.gle/ujiS7P8Q2biCcDVw5`) avec l'attribut `target="_blank"`, et ajouté des attributs `alt` descriptifs sur chaque image.

---

## Étape 4 : Rédaction des contenus pratiques et élimination des textes génériques

### Prompt utilisé
> « Rédige les contenus détaillés de la page Nos Offres (avec des tarifs réalistes en euros) et de la FAQ pour lever les freins des coureurs débutants en trail à Annecy (niveau requis, matériel obligatoire, certificat médical). »

### Analyse critique et corrections apportées
- **Apports :** Les formulations sont orientées vers la rassurance et la conversion, sans texte générique de remplissage.
- **Corrections :** J'ai actualisé la mention du certificat médical en ajoutant le Parcours Prévention Santé (PPS) désormais en vigueur pour la course à pied en France.

---

## Sources et crédits des images

Les visuels inclus dans le dossier `images/` (`hero-trail.jpg`, `coaching-groupe.jpg`, `coach-montagne.jpg`) sont des visuels locaux de démonstration générés pour le prototype ; en production, ils peuvent être remplacés par des photographies libres de droits issues d'Unsplash ou de Pexels avec mention de la source et de la licence.
