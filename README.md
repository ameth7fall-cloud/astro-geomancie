# Astro-Géomancie — prototype Flutter

Application de démonstration Android/iOS, pensée pour fonctionner hors connexion.

## Lancer le projet
1. Installer Flutter (stable) et Android Studio ou Xcode.
2. Dans ce dossier, lancer `flutter pub get`.
3. Lancer `flutter run`.
4. Pour Android : `flutter build apk --release`.
5. Pour iOS : `flutter build ios --release` sur macOS avec Xcode.

## Ce que contient cette première version
- Interface mystique sombre et or.
- Navigation Accueil / Astrologie / Géomancie / Profil.
- Sélection de langue : français, arabe, wolof, anglais (interface de départ).
- Tirage aléatoire d'une figure parmi les 16 figures classiques, avec symbole et courte piste de réflexion.
- Espace Fâ séparé, réservé à l'intégration d'un corpus traditionnel validé.
- Aucune dépendance réseau dans le prototype.

## Limites à connaître
- C'est un prototype de départ, pas encore une application publiée sur les stores.
- Les textes astrologiques sont actuellement des exemples génériques, pas un calcul de thème astral.
- Les traductions wolof et arabe doivent être relues par des locuteurs natifs.
- Le module Fâ n'effectue pas encore de tirage rituel : ses méthodes, noms, signes et interprétations doivent être fournis ou validés par des personnes compétentes de la tradition concernée. Il ne faut pas présenter un algorithme inventé comme une pratique traditionnelle authentique.
- Le tirage classique actuel est une démonstration aléatoire d'une figure isolée, pas un thème géomantique complet à 12 maisons.

## Prochaines étapes recommandées
1. Valider le contenu traditionnel du Fâ et le protocole de tirage classique.
2. Ajouter un vrai thème géomantique complet et ses règles de calcul.
3. Ajouter le calcul du signe à partir de la date de naissance, puis le thème astral si l'heure et le lieu sont fournis.
4. Faire relire et compléter les quatre traductions.
5. Ajouter tests, accessibilité, sauvegarde locale et politique de confidentialité.
