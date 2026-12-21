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

La 2.18 peut commander certains appareils déjà associés à Home Assistant, notamment des volets et des aspirateurs compatibles. L’ouverture d’un volet demande une confirmation. La prise en charge dépend de l’appareil et des commandes qu’il expose.

Les réglages de la 2.18 ne proposent pas d’assistant de première association Home Assistant ni de connexion directe à Tuya. Pour vérifier ton cas, précise le type d’appareil et ta version dans **Aide → Assistance**. Ne partage jamais de jeton ni d’adresse privée.
