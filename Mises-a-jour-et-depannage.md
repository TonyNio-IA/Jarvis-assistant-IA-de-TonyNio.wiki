# Mises à jour et dépannage

## Les mises à jour

Jarvis vérifie les mises à jour au démarrage. Une version facultative demande ton accord. Une mise à jour obligatoire peut démarrer automatiquement, parfois après un délai. La 2.18 précise dans le diagnostic ce qui retarde son lancement. Tes réglages, souvenirs, rappels et listes sont conservés.

À la voix : « **cherche les mises à jour** », « **mets-toi à jour** », « **quelle est ta version ?** », « **quoi de neuf ?** ».

## Jarvis ne se met plus à jour

Depuis la 2.02, quand une mise à jour échoue, Jarvis cherche pourquoi (place sur le disque, fichier bloqué, connexion, antivirus), réessaie tout seul si le fichier était bloqué, et ouvre le Bloc-notes avec les étapes à suivre.

Dans tous les cas, tu peux faire la mise à jour à la main, en deux minutes. **Tes réglages, profils et souvenirs sont gardés.**

1. Ouvre le **Terminal** (touche Windows + X, puis « Terminal »).
2. Colle cette ligne $\color{limegreen}{\textsf{\textbf{(méthode recommandée)}}}$, puis appuie sur Entrée :

```
$f="$env:TEMP\Installer-Jarvis.bat"; iwr https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/releases/latest/download/Installer-Jarvis.bat -OutFile $f; Start-Process $f
```

3. Dans la fenêtre qui s'ouvre, choisis **« Mettre à jour (ou réparer) »**.

Ensuite, les mises à jour se font de nouveau toutes seules. Voir aussi [la discussion épinglée](https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/discussions/1).

## Le micro ne répond plus

Écris dans la fenêtre de discussion au-dessus du réacteur. En 2.18, Jarvis réessaie de joindre le périphérique. Écris « change de micro » pour choisir une autre entrée. Vérifie aussi le micro sélectionné et son niveau dans les paramètres de son de Windows. Si le problème revient à la sortie de veille, précise-le dans **Aide → Assistance**.

## Autres soucis

- **Windows bloque le fichier** — Garde les protections actives et vérifie la provenance du fichier. Voir [[Installation]].
- **Jarvis n'entend pas ou comprend mal** : « fais un diagnostic » vérifie le micro, le haut-parleur, la reconnaissance vocale, l'assistant IA, la connexion et le disque (aussi dans Réglages, **Mon PC**, partie Santé). Tu peux lui apprendre tes mots : « quand tu entends mes mots, c'est mets-moi ».
- **Un assistant IA ne répond pas** : Jarvis dit pourquoi ; voir [[Assistants IA|Assistants-IA]].
- **PC modeste** : le **mode léger** (Réglages, Apparence ou Mon PC) remet l'ancien réacteur, plus économe.
- **Jarvis plante** : un gardien le relance tout seul ; « Jarvis, redémarre-toi » le relance aussi.

## Écrire au créateur

Dis « **Jarvis, envoie un message à ton créateur** », ou Réglages, **Aide** : signaler un problème, proposer une amélioration, ou discuter. Le créateur répond au même endroit ; il peut aussi t'envoyer une fiche d'aide qui s'ouvre sur ton PC (« rouvre la note de Tonynio » pour la relire). N'écris ni mot de passe ni information personnelle.
