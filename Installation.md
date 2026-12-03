# Installer Jarvis

## Ce qu'il te faut

- **Windows 11** (64 bits) et un **micro**.
- Une connexion Internet pendant l'installation, et environ **3 Go** libres sur le disque.
- Facultatif : un **abonnement Claude** (Pro ou supérieur), pour lui poser toutes tes questions. Sans lui, tu peux brancher **Gemini**, gratuit mais limité (voir [[Assistants IA|Assistants-IA]]). Sans aucun assistant, Jarvis répond quand même aux commandes immédiates : heure, météo, minuteurs, fenêtres, musique.
- Rien d'autre à payer : la reconnaissance vocale et la voix utilisent des outils gratuits.

## Méthode recommandée : une ligne dans le Terminal

$\color{limegreen}{\textsf{\textbf{(méthode recommandée, elle marche sur tous les PC)}}}$

1. Appuie sur la touche **Windows + X**, puis choisis **Terminal** (ou **Windows PowerShell**).
2. Copie cette ligne, colle-la dans la fenêtre (clic droit), puis appuie sur **Entrée** :

```
$f="$env:TEMP\Installer-Jarvis.bat"; iwr https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/releases/latest/download/Installer-Jarvis.bat -OutFile $f; Start-Process $f
```

3. La fenêtre d'installation de Jarvis s'ouvre. Rien n'est installé avant que tu cliques sur « Installer ».

**Avant de coller la ligne, vérifie** qu'elle vient de cette page officielle et qu'elle ne contient qu'une seule adresse, qui commence par `https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/`. Ne colle jamais dans le Terminal une commande reçue par message, par mail ou trouvée sur un autre site.

**Pourquoi cette méthode ?** Windows bloque souvent un petit programme gratuit téléchargé par le navigateur (« Contrôle intelligent des applications »). Ici, le fichier est téléchargé par Windows lui-même : rien n'est désactivé, et ça marche sur tous les PC. Ne désactive pas le Contrôle intelligent des applications : Windows ne permet plus de le réactiver sans réinitialiser le PC.

## Autre méthode : le fichier Installer-Jarvis.exe

1. Télécharge [Installer-Jarvis.exe](https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/releases/latest/download/Installer-Jarvis.exe) (environ 250 Ko).
2. Double-clique dessus. Si Windows affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis **Exécuter quand même**.
3. S'il affiche « Contrôle intelligent des applications a bloqué un fichier », il n'y a pas de bouton pour passer : utilise la méthode recommandée ci-dessus.

Si ton antivirus refuse le .exe, prends [Installer-Jarvis.bat](https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/releases/latest/download/Installer-Jarvis.bat) : c'est la même installation.

## Dans la fenêtre d'installation

<p align="center">
<img src="https://raw.githubusercontent.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/main/docs/installateur_accueil.png" alt="L'installateur : les questions du début" width="49%">
<img src="https://raw.githubusercontent.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/main/docs/installateur_progression.png" alt="L'installateur pendant l'installation" width="49%">
</p>

1. **Réponds aux questions** : ton prénom, ta ville et son code postal, la voix de Jarvis (homme ou femme), s'il te tutoie ou te vouvoie, et si tu veux utiliser ton abonnement Claude (tu pourras le relier plus tard).
2. L'installation se fait toute seule, en une dizaine de minutes. Elle met en place Python 3.14, les composants Microsoft Visual C++ (Windows demande ton autorisation : réponds **Oui**), Jarvis et ses modèles vocaux dans `C:\Jarvis`, Claude Code si tu l'as choisi, et un raccourci sur le Bureau et au démarrage de Windows.
3. **Si tu as choisi Claude**, ton navigateur s'ouvre : connecte-toi à ton compte Claude, accepte l'autorisation, puis reviens dans l'installateur.
4. **À la fin, Jarvis démarre.** Le premier lancement prend une minute ou deux (il télécharge son second modèle vocal).

Ensuite : [[Premiers pas|Premiers-pas]].
