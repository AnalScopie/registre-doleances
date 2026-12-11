# Registre des doléances

Petite application pour classer des doléances citoyennes, pensée pour les archivistes.

1. On prend en photo une doléance, ou on choisit un scan.
2. On appuie sur **Classer** : la doléance est lue et rangée dans un ou plusieurs thèmes (grille « Domaines principaux V1 » + 16 thèmes du quotidien).
3. On vérifie, puis on range la doléance dans le **registre** : une ligne par doléance, filtrable par thème, enregistrable en tableau Excel/LibreOffice (CSV).

## Où sont les données ?

- Le registre reste sur l'ordinateur de la personne (dans l'application, ou dans un dossier choisi avec Chrome/Edge).
- Les photos sont envoyées uniquement au service d'intelligence artificielle choisi dans les Réglages, pour être lues.

## Lecture automatique

Chaque structure utilise son propre service : Claude (Anthropic), OpenAI, Mistral, Gemini (offre payante), Albert ou tout service compatible OpenAI.
Le service informatique règle la clé une fois, puis crée un **fichier de réglages** que les archivistes importent en un clic (« J'ai reçu un fichier de réglages »).
Sans réglage, l'application classe le texte recopié à la main par mots-clés.

## Installation

L'application est un site statique (HTML) installable comme une application (PWA). Elle est publiée avec GitHub Pages depuis la branche `main`.

## Langues

L'interface existe en français, anglais, arabe (de droite à gauche), indonésien et hindi : menu « Langue » en haut, ou lien `?lang=en`, `?lang=ar`, `?lang=id`, `?lang=hi`.
Les textes sont dans `i18n.js` ; les traductions autres que le français sont automatiques et doivent être relues par une personne de la langue.
Les codes des thèmes (`#ACCES_AUX_SOINS`…) sont les mêmes dans toutes les langues, pour comparer des registres de pays différents.
La lecture automatique recopie la doléance dans sa langue d'origine, indique la langue et ajoute une traduction (réglage « Traduire les doléances en »).
