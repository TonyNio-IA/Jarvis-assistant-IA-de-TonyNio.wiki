# Installer Jarvis

## Ce qu'il te faut

- **Windows 10 ou 11** (64 bits) et un **micro**.
- Une connexion Internet pendant l'installation, et environ **3 Go** libres sur le disque.
- Facultatif : un **abonnement Claude** (Pro ou supérieur), pour utiliser Claude. Sans lui, tu peux brancher **Gemini**, gratuit mais limité (voir [[Assistants IA|Assistants-IA]]). Sans aucun assistant, Jarvis répond quand même aux commandes immédiates : heure, météo, minuteurs, fenêtres, musique.
- Rien d'autre à payer : la reconnaissance vocale et la voix utilisent des outils gratuits.

## Méthode recommandée : une ligne dans le Terminal

$\color{limegreen}{\textsf{\textbf{(méthode recommandée, elle marche sur tous les PC)}}}$

1. Appuie sur la touche **Windows + X**, puis choisis **Terminal** (ou **Windows PowerShell**).
2. Copie cette ligne, colle-la dans la fenêtre (clic droit), puis appuie sur **Entrée** :

```
$f="$env:TEMP\Installer-Jarvis.bat"; iwr https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/releases/latest/download/Installer-Jarvis.bat -OutFile $f; Start-Process $f
```

3. La fenêtre d'installation de Jarvis s'ouvre. Rien n'est installé avant ton accord dans la fenêtre.

**Avant de coller la ligne, vérifie** qu'elle vient de cette page officielle et qu'elle ne contient qu'une seule adresse, qui commence par `https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/`. Ne colle jamais dans le Terminal une commande reçue par message, par mail ou trouvée sur un autre site.

En cas de blocage, garde les protections Windows actives. Vérifie la provenance du fichier et, si elle figure dans la publication, son empreinte SHA-256. En cas de doute, arrête l’installation et demande de l’aide.

## Autre méthode : le fichier Installer-Jarvis.exe

1. Télécharge [Installer-Jarvis.exe](https://github.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/releases/latest/download/Installer-Jarvis.exe) (environ 250 Ko).
2. Vérifie la provenance et l’empreinte avant de le lancer. Si Windows ou un antivirus le bloque, ne force pas l’exécution. Note le message affiché et demande de l’aide sans partager de données personnelles.

## Dans la fenêtre d'installation

<p align="center">
<img src="https://raw.githubusercontent.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/main/docs/installateur_accueil.png" alt="L'installateur : les questions du début" width="49%">
<img src="https://raw.githubusercontent.com/TonyNio-IA/Jarvis-assistant-IA-de-TonyNio/main/docs/installateur_progression.png" alt="L'installateur pendant l'installation" width="49%">
</p>

*Exemple d’une installation sans Claude. La progression illustrée est simulée.*

1. **Réponds aux questions** : ton prénom, ta ville et son code postal, la voix de Jarvis (homme ou femme), s'il te tutoie ou te vouvoie, et si tu veux utiliser ton abonnement Claude (tu pourras le relier plus tard).
2. Lis les conditions et choisis ce que tu souhaites partager. Avec **Rien** ou **Rapport technique**, les rapports ne transmettent jamais ta voix. Le **rapport complet** peut inclure des échanges et de courts extraits de demandes ratées. Tu peux modifier ce choix dans **Réglages → Rapports**. [[Voir les limites et la durée de conservation|FAQ]]
3. L’installation se fait toute seule, en 10 à 20 minutes environ. Elle met en place Python 3.14, les composants Microsoft Visual C++ (Windows demande ton autorisation : réponds **Oui**), Jarvis et ses modèles vocaux dans `C:\Jarvis`, Claude Code si tu l'as choisi, et un raccourci sur le Bureau et au démarrage de Windows.
4. **Si tu as choisi Claude**, ton navigateur s'ouvre : connecte-toi à ton compte Claude, accepte l'autorisation, puis reviens dans l'installateur.
5. **À la fin, Jarvis démarre.** Le premier lancement prend une minute ou deux (il télécharge son second modèle vocal).

Après l’installation, vérifie la version dans **Réglages → À propos**. La version installée peut différer de la dernière publication.

Ensuite : [[Premiers pas|Premiers-pas]].

## Après le premier démarrage

Une nouvelle installation démarre sur la version stable, actuellement **2.21**. La dernière version publique est **2.22**. Dis « Jarvis, quelle est ta version ? », puis « Jarvis, cherche les mises à jour ». [[Découvrir les commandes vocales|Commandes-vocales]]
