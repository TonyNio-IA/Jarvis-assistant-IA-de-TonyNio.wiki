# La maison

Les appareils doivent être accessibles depuis le PC. Les besoins de connexion et les autorisations dépendent de chaque service.

- **Freebox** : « connecte-toi à la Freebox », puis valide sur l'écran de la box. Ensuite : « est-ce que j'ai eu des appels ? », « est-ce qu'Internet marche ? », « combien d'appareils sont connectés ? ». Wi-Fi invité : « crée un Wi-Fi invité pour 2 heures » : un **QR code** s'affiche, tes invités le scannent avec leur téléphone (après avoir donné les droits à l'application « Jarvis » dans Freebox OS).
- **Télé (Freebox Player POP ou autre Android TV)** : « associe la télé », puis « allume la télé », « mets France 2 », « monte le son de la télé de 5 », « lance Netflix sur la télé ».
- **Apple TV** : « associe l'Apple TV », puis « mets l'Apple TV en pause », « qu'est-ce qui passe sur l'Apple TV ? ».
- **PlayStation 5** : « est-ce que la PS5 est allumée ? ». Pour l'allumer ou la mettre en veille, « relie la PS5 » une fois.
- **Imprimante réseau** : « il reste combien d'encre ? », « l'imprimante est allumée ? ».

En mode enfant, Jarvis n'allume ni la télé, ni l'Apple TV, ni la console.

*Réseau et mot de passe fictifs. Utilise le QR code de ton propre PC.*

<p align="center"><img src="https://raw.githubusercontent.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/main/docs/wifi_invite_qr.png" alt="Le QR code du Wi-Fi invité" width="320"></p>

## Home Assistant et Tuya

Pour commencer, vérifie que ton appareil apparaît déjà dans Home Assistant et que tu peux le commander depuis ce service. Pour un appareil **Tuya**, passe aussi par Home Assistant. Jarvis 2.22 ne propose pas de connexion directe à Tuya.

1. Dis « **Jarvis, configure Home Assistant** » ou ouvre **Réglages → Comptes → Home Assistant → Configurer**.
2. Dans Jarvis, indique ton serveur. Utilise **Créer un jeton** puis **Coller le jeton**. Garde ce jeton privé.
3. Clique sur **Tester la connexion**. En cas d’échec, vérifie que Home Assistant est joignable depuis ce PC.
4. Choisis l’appareil, donne-lui un nom vocal, clique sur **Autoriser** puis **Enregistrer**.

Les commandes disponibles dépendent de l’appareil. Si tu demandes de l’aide, précise le type d’appareil et l’étape qui bloque. Ne publie ni adresse privée, ni identifiant, ni jeton.
