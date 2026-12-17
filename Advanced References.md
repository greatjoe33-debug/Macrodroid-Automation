# Référence technique MacroDroid avancée

## Architecture d'une macro
- **Triggers (Déclencheurs) :** Événements qui démarrent la macro. Toujours anticiper les déclenchements multiples rapides (debounce / état précédent).
- **Constraints (Contraintes) :** Conditions évaluées pour autoriser l'exécution (réseau, écran, batterie, heure, variable).
- **Actions :** Séquence exécutée dans l'ordre. Attention aux actions asynchrones (requêtes HTTP, scripts, lancements d'apps) qui nécessitent parfois un délai ou une vérification de retour.
- **Local vs Global Variables :** Préférer les variables locales quand l'état ne sert que pendant une exécution ; utiliser des variables globales (booléens, entiers, chaînes, dictionnaires/tableaux) pour partager un état entre macros.

## Fonctions avancées clés
- **Shell Script / Root (`su`) :** Permet d'interroger l'état système, modifier des réglages privilégiés ou exécuter des commandes rapides. Toujours vérifier le code de retour (`$?`), éviter les commandes bloquantes sans timeout et garder la commande courte.
- **Intents & Termux :** Déclencher des actions externes ou déléguer des traitements lourds/scriptés (Python, Bash, SSH) à Termux / Termux:API.
- **Webhooks / HTTP :** Communiquer avec les services du homelab via LAN ou Tailscale. Toujours gérer les timeouts et les cas où la cible est injoignable.
- **Magic Texts :** Utiliser les Magic Texts avec précaution en vérifiant le format exact retourné (ex. texte vide ou `(null)` quand une info est absente).

## Méthode de validation avant test
1. Tracer le déclencheur et sa fréquence potentielle.
2. Lister les contraintes bloquantes et les garde-fous anti-boucle.
3. Vérifier chaque action une par une (prérequis, permissions, root, timeout, fallback).
4. Identifier les points qui doivent être confirmés sur l'appareil avant de lancer l'essai réel.
