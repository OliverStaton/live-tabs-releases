# Live Tabs

Live Tabs garde ouverts dans **Chatty** les trois meilleurs chats Twitch de ton catalogue ChatDeck et estime le temps compté pour le Drop Live. Tout se fait sur ton PC, avec **ton propre compte Twitch**. Live Tabs n'accède jamais au site ChatDeck.

## Installer

1. Télécharge `LiveTabs_<version>_x64-setup.exe` dans la [dernière version](https://github.com/OliverStaton/live-tabs-releases/releases/latest) et lance-le. Aucun droit administrateur n'est demandé.
   Windows peut afficher « Windows a protégé votre ordinateur » : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**. L'application n'est pas signée par un certificat payant.
2. Au premier lancement, la page **Mise en route** te guide :
   - **Installer Chatty** : un clic, version officielle, Java inclus. Si Chatty est déjà installé, Live Tabs le trouve toute seule.
   - **Connecter Chatty** à ton compte Twitch (bouton « Connect » dans Chatty, une seule fois).
   - **Préparer Chatty** : un clic. Live Tabs ajoute ses 4 commandes à Chatty et le lance en mode `-single`.
   - **Démarrer** : une page Twitch s'ouvre avec un code. Valide-le avec le **même compte** que dans Chatty.

## Ce qu'il faut

- Windows 10 ou 11 (64 bits) et une connexion Internet.
- Un compte Twitch, et un compte ChatDeck relié à ce compte. **Un seul compte par personne** : c'est la règle de ChatDeck.
- Rien d'autre à installer à la main : WebView2 est installé par l'installateur si besoin, et Chatty par Live Tabs.

## Mises à jour

Automatiques : l'application vérifie au démarrage puis toutes les 6 heures, installe la nouvelle version et redémarre. La surveillance reprend toute seule.
