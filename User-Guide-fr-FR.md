# Manuel utilisateur SHCdyna

Téléchargements · [Android 1.4.2](https://github.com/RuolunWeng/SHCdyna/releases/tag/v1.4.2) · [Desktop 1.4.0](https://github.com/RuolunWeng/SHCdyna/releases/tag/v1.4.0)

SHCdyna transforme un programme Faust en instrument mobile contrôlable par le
doigt, l'inclinaison, le mouvement, le microphone et les fichiers sonores. Ce
manuel s'adresse aux musiciens, étudiants, enseignants et interprètes.

## 1. Les trois plateformes

| Plateforme | Fonction | Moteur |
| --- | --- | --- |
| Desktop Companion | Créer, sélectionner, empaqueter et transférer les Pieces; construire l'AOT Android | Windows/macOS |
| Android | Importer, jouer, lire les capteurs et utiliser l'AOT vérifiée | Interpreter par défaut; AOT optionnelle |
| iOS | Recevoir et jouer des Pieces ou Collections | Interpreter libfaust |

`.FaustPiece` et `.FaustPieceCollection` sont les formats de transfert communs.
Les Teaching Collections sont des modèles prédéfinis. Une Collection
personnalisée peut contenir n'importe quelles Pieces valides sélectionnées.

## 2. Installation

Sur Windows, lancez `SHCdyna-Desktop-Setup-x64.exe`, ouvrez **Setup** et
cliquez **Check Again**. Le paquet contient les outils Android et l'amorceur
WebView2. **Open Guided Installer** aide à installer Faust, Wasmtime, Bash, jq et
les outils d'archives. Redémarrez Desktop après leur installation.

Pour une copie distribuée, choisissez **Import or Renew License** dans Setup et
sélectionnez la `.SHCdynaLicense` fournie avec l'installateur. Le même format
fonctionne sur Windows et macOS et n'est pas lié à une machine. Setup affiche
l'expiration UTC et les jours restants; importez un nouveau fichier signé pour
renouveler la licence.

Sur macOS, ouvrez le DMG signé, placez l'application dans Applications, puis
vérifiez **Setup**. Le service macOS est utilisé par **Share to iOS...**.

Sans licence active, FaustIDE, Playground, la navigation, l'export et la
sauvegarde restent disponibles. Le transfert vers un appareil, le partage iOS
et les opérations AOT Android sont désactivés.

Installez l'APK Android depuis une source de confiance et autorisez le
microphone. Pour le transfert Desktop, activez les options développeur et le
débogage USB, connectez le téléphone et acceptez l'autorisation. Installez
SHCdyna iOS depuis sa source App Store de confiance.

## 3. Utilisation quotidienne

Dans **Browse Sources**, sélectionnez une `.FaustPiece`: elle devient la
**Current Piece**. Utilisez **Send to Android** ou **Share to iOS...**. Android
joue d'abord la Piece avec l'Interpreter. Pour l'AOT Android, ouvrez ensuite
**Deploy**, actualisez les requêtes, cochez la ligne correspondante et utilisez
**Build + Deploy**. Le titre `[AOT]` et l'état verified confirment le résultat.

L'Interpreter est le chemin immédiat et le repli protégé. L'AOT est une livraison
Android vérifiée, pas un compilateur Faust exécuté sur le téléphone. iOS reste
Interpreter-only.

**AOT signifie Ahead-Of-Time compilation, c'est-à-dire compilation anticipée.**
Le module exécutable est compilé avant l'interprétation musicale, et non quand
le téléphone ouvre la Piece. Une `.FaustPiece` contient le source Faust et ses
ressources: Android peut donc la jouer immédiatement avec Interpreter/MIR. Le
runtime Wasmtime Android charge seulement une `.cwasm` compatible déjà
précompilée; il n'est pas une chaîne complète de compilation Faust/Wasm/AOT sur
le téléphone.

Inclure cette chaîne complète augmenterait fortement la taille, les dépendances
et les risques de compatibilité. Une AOT doit aussi correspondre exactement au
source, aux ressources, à l'ABI Android, à la version Wasmtime et aux paramètres
de construction. La requête associe donc un appareil, une Piece et une révision
de source à une construction Desktop:

```text
Le téléphone reçoit la Piece -> Interpreter la joue immédiatement
-> le téléphone exporte une requête Piece/appareil
-> Desktop compile avec la chaîne complète et fiable
-> Desktop renvoie l'AOT avec manifeste, provenance et SHA-256
-> Android vérifie la correspondance exacte avant l'exécution
```

Après une modification du source ou des ressources, l'ancienne AOT devient
obsolète et doit être reconstruite. En cas d'incompatibilité de cible, digest,
capacité, démarrage ou santé audio, Android refuse l'AOT et revient à la Piece
Interpreter correspondante. Cette règle vaut aussi bien pour l'import d'une
`.FaustPiece` indépendante que pour la mise à jour d'un membre de Collection:
Android rend obsolète l'ancienne AOT du même nom, l'arrête si elle fonctionne,
charge la nouvelle source avec l'Interpreter et exporte une nouvelle requête.
Les anciens fichiers AOT sont conservés uniquement pour le diagnostic; il ne
faut pas supprimer toute la Piece pour la mettre à jour. Actualisez les requêtes
dans Desktop, puis utilisez **Build + Deploy** ou **Generate + Rebuild AOT** sur
la ligne correspondante. Ces étapes garantissent la bonne cible, la bonne
version et empêchent l'exécution d'un module incorrect ou remplacé.

## 4. Collections et mises à jour

Dans **Browse Sources**, construisez un modèle 85/T30/C30/P20/A5 ou cochez des
Pieces pour une Collection personnalisée. Donnez-lui un nom et, pour les mises
à jour, un identifiant stable. Transférez exactement le fichier vérifié créé par
Desktop.

Pour ouvrir un paquet qui se trouve ailleurs sur l'ordinateur, cliquez sur
**Open Collection File...** et choisissez directement son fichier
`.FaustPieceCollection`. Desktop le vérifie, en conserve une copie dans la
bibliothèque de Collections sans écraser un fichier différent portant le même
nom, puis restaure son nom, son `collectionId` et ses membres dans l'espace de
travail d'édition. Le bouton **Send Collection to Android** peut ensuite envoyer
immédiatement ce paquet vérifié, sans l'empaqueter à nouveau.

Retenez d'abord ceci: une **Collection est un paquet et un historique de gestion,
pas un dossier dans le téléphone**. Après l'import, chaque `.FaustPiece` reste
une Piece indépendante, utilisable et supprimable séparément.

**La mise à jour du paquet se fait dans Browse Sources, pas dans Deploy.** Browse
sélectionne les Pieces, reçoit le `collectionId`, reconstruit et transfère le
paquet. **Deploy > Imported Collection AOT** utilise ensuite ce paquet exact
après l'import Android pour créer les requêtes et déployer l'AOT. Deploy ne
modifie pas les membres et ne reconstruit pas un second paquet.

Pour publier une mise à jour:

1. Reconstruisez le paquet avec le même `collectionId`. Le même identifiant
   signifie une nouvelle révision de la même Collection.
2. Transférez exactement le nouveau fichier `.FaustPieceCollection` vers Android.
   Ne remplacez pas les fichiers manuellement et ne reconstruisez pas un second
   paquet dans Deploy.
3. Android présente chaque membre: nouveau, inchangé, mise à jour ou conflit.
   Les ajouts et mises à jour vérifiables sont cochés par défaut; vous pouvez
   décocher un membre.
4. Seuls les membres cochés changent. Les autres restent identiques. Un membre
   absent du nouveau paquet est conservé; une mise à jour ne fait pas de prune
   automatique.

Un contenu inchangé garde son AOT valide. Un contenu remplacé rend son AOT
obsolète et demande un nouveau **Build + Deploy**. Un conflit conserve l'ancienne
version. La mise à jour d'une Collection ne reconstruit donc jamais toutes les
AOT automatiquement.

### Mettre à jour une seule Piece

Il n'est pas nécessaire de mémoriser le nom, l'ID ou tous les membres. Dans
**Browse Sources**, choisissez le paquet dans **Existing collection**, puis
**Open for Editing**. Desktop vérifie le paquet, restaure son nom et son
`collectionId`, extrait tous ses membres dans le **Collection Editing Workspace**
et les sélectionne.

Dans le panneau **Update an existing Collection**, choisissez le membre
d'origine, puis **Choose Replacement FaustPiece...** et sélectionnez le nouvel
export de FaustIDE ou Playground. Son nom de téléchargement peut être différent:
Desktop conserve le nom du membre d'origine, vérifie que l'archive contient une
source DSP, puis remplace seulement la copie d'édition. Un fichier invalide
conserve l'ancien membre et un contenu identique est signalé comme inchangé.
Utilisez **Package Updated Collection** ou **Package + Send to Android**. Sur
Android, cochez seulement la ligne Update et choisissez **Import Selected**;
ouvrez d'abord la Piece avec l'Interpreter. Le scan des sources reste disponible
pour remplacer plusieurs membres.

Pour une nouvelle AOT, choisissez la Collection envoyée dans **Deploy > Imported
Collection AOT**. Recherchez et cochez la Piece modifiée, puis cliquez sur
**Utiliser la sélection** pour verrouiller cette portée avant **Generate
Requests (Selected or All)**. Conservez cette portée pour **Android Build +
Deploy AOT**. Sans **Utiliser la sélection**, chaque action cible tous les
membres. L'ancienne AOT devient
obsolète mais n'est pas supprimée physiquement. Utilisez **Android Delete AOT**
seulement pour la supprimer explicitement; la nouvelle Piece est conservée.
Si cette Piece fonctionnait auparavant en AOT, Android arrête l'ancien runtime
et revient immédiatement à l'Interpreter mis à jour. Le menu Piece et Runtime
affichent `AOT stale — rebuild required`; Desktop propose **Generate + Rebuild
AOT** pour régénérer la requête puis construire et déployer la nouvelle AOT en
une seule action confirmée.

Pour supprimer, distinguez trois objets:

| Action | Résultat | Ne fait pas |
| --- | --- | --- |
| Supprimer ou déplacer le fichier Collection du Desktop | Supprime seulement le paquet de transfert local | Ne supprime pas les Pieces déjà importées sur Android |
| **Android Delete AOT** | Supprime l'AOT de la portée verrouillée, ou de tous les membres par défaut | Ne supprime pas les Pieces |
| **Android Delete Pieces** | Supprime les Pieces et leurs traces AOT/déploiement dans la portée verrouillée, ou tous les membres par défaut | Ne supprime pas les sources Desktop |

La suppression de toute la Collection est disponible sans portée verrouillée
et demande toujours une confirmation. Utilisez-la avec prudence : une Piece
peut être utilisée seule ou par une autre Collection.
Si une Piece appartient à plusieurs Collections, l'omettre de la prochaine
révision peut retirer son lien avec cette Collection tout en la conservant sur le
téléphone pour l'autre Collection. La commande **Android Delete Pieces**, elle,
supprime physiquement la Piece sélectionnée et ses traces AOT/déploiement; ce
n'est pas un simple détachement. Ne l'utilisez pas pour une Piece partagée.

Utilisez **Android Delete AOT** pour supprimer seulement l'AOT. Utilisez
**Android Delete Pieces** seulement après avoir vérifié qu'aucune autre
Collection installée ne référence la Piece. Les actions ciblent tous les
membres par défaut. Pour limiter la portée, recherchez ou cochez des lignes,
puis cliquez sur **Utiliser la sélection** ; les coches seules ne changent pas
la portée active. Effacer la portée verrouillée rétablit tous les membres.

## 5. Tutoriel Teaching Pieces

Suivez **T (fondamentaux) -> C (combinaisons) -> P (systèmes de performance)**.
T01-T05 présentent les oscillateurs et le signal; T06-T10 le toucher; T11-T15
les capteurs de mouvement; T16-T20 le microphone; T21-T25 le rythme et les
scènes; T26-T30 la synthèse et l'espace. C01-C30 combinent ces modules et
P01-P20 ajoutent les fichiers sonores et le routage de sources. A01-A05
réinterprètent des leçons du cours Faust DSP pour le tactile et les capteurs du téléphone.

### T01: premier instrument

```faust
freq = hslider("Frequency [unit:Hz] [SHCUI: Tone hslider 0 0 72 24 40 170 255 220]",
               440, 80, 1600, 1) : si.smoo;
amp = vslider("Amplitude [SHCUI: Tone vslider 72 0 28 72 40 255 150 220]",
              0.2, 0, 0.5, 0.001) : si.smoo;
gate = checkbox("Play [SHCUI: Tone checkbox 0 24 72 48 40 220 90 220]") : si.smoo;
process = os.osc(freq) * amp * gate <: _,_;
```

L'oscillateur produit le son, les deux curseurs contrôlent fréquence et niveau,
et `gate` protège le démarrage. `SHCUI` place les contrôles en pourcentage de la
surface mobile. T06 mappe X sur la fréquence de coupure et Y sur la résonance.
T11 mappe `[motion:ixp]` sur la hauteur: le mouvement change le contrôle, mais
le bouton Play reste nécessaire.

T16 mélange le microphone et un filtre commandé par l'inclinaison. T25 utilise
des Cue pour passer entre Silence, Drone, Wind et Pulse. T27 sépare fréquence,
ratio et index FM. C01 combine Pad, inclinaison et secousse. P01 joue un fichier
sonore en boucle; l'inclinaison règle la vitesse et le gyroscope le filtre.

Pour chaque exemple de mouvement: autorisez les capteurs, observez le repos,
bougez un axe lentement, revenez au centre, essayez un geste rapide et comparez
Interpreter et AOT. Un paramètre Faust caché réservé au mouvement n'est pas un
curseur tactile.

## 6. Styles SHCUI et OSC sur Android

Ouvrez la Piece intégrée **SHC_UI** pour essayer les onglets, boutons, curseurs, pads XY, champs numériques, potentiomètres, menus, choix radio, indicateurs, capteurs, niveau du microphone et cues. Cette Piece teste l'interface en silence. Pour entendre le moteur audio, ouvrez une Piece pédagogique.

| Contrôle Faust et type SHCUI | Métadonnée facultative | Affichage Android |
| --- | --- | --- |
| `hslider`, `vslider`, `nentry` | `[style:knob]` | Potentiomètre à plage linéaire |
| `hslider`, `vslider`, `nentry` | `[style:menu{'Low':48;'Middle':60;'High':72}]` | Menu dont les valeurs DSP sont explicites |
| `hslider`, `vslider` | `[style:radio{'A':0;'B':2;'C':5}]` | Choix visibles associés à ces valeurs |
| `hbargraph`, `vbargraph` | `[style:led]` ou `[style:numerical]` | Indicateur LED ou numérique |
| `nentry` | `[unit:Hz]` (facultatif) | Saisie directe et réglage par pas |

Les styles Android sont disponibles depuis la version 1.4.0. Android 1.4.2 mémorise les préférences OSC et MIDI par Piece et les applique au prochain chargement. OSC est désactivé par défaut sur une nouvelle installation; une mise à niveau conserve le comportement OSC précédent. MIDI est désactivé par défaut et fonctionne indépendamment d'OSC. Interpreter et AOT vérifiée prennent en charge OSC et MIDI 1.0 CC bidirectionnel. L'Interpreter et l'AOT utilisent les chemins Faust complets et les alias déclarés dans le DSP. Touchez deux fois **Setting** pour régler l'adresse IP de destination, le port d'écoute du téléphone et le port de destination. Les ports UDP par défaut sont 5510 en entrée et 5511 en sortie. Si le port d'entrée est occupé, l'AOT essaie les ports suivants et indique le port réellement ouvert dans le journal Android. Sélectionnez un appareil MIDI Android dans les réglages pour router les contrôles CC associés.

Un alias `[osc:/gain]` convertit la plage 0–1 vers celle du paramètre DSP. Pour −60 à 0 dB, 0,25 donne −45 dB. Le retour OSC effectue la conversion inverse. Avec `[osc:/note 48 72]`, envoyez directement les valeurs MIDI 48, 60 ou 72 du menu. Les appareils doivent pouvoir communiquer sur le réseau utilisé.

[Référence SHCUI et OSC](https://github.com/RuolunWeng/SHCdyna/wiki/Manual_FR)

iOS 1.5.2 enrichit SHCUI avec des potentiomètres, menus, sélecteurs radio, champs numériques, indicateurs LED et afficheurs numériques. iOS continue d’exécuter les Pieces avec l’Interpreter libfaust.

## 7. Dépannage

| Problème | Première action |
| --- | --- |
| Fenêtre Desktop blanche | Redémarrer, vérifier WebView2 et App ready |
| Android absent | USB debugging, autorisation, puis Refresh Devices |
| Transfert impossible | Vérifier SHCdyna, l'appareil et l'archive |
| Conflit de Collection | Examiner les modifications locales et choisir explicitement |
| AOT indisponible | Vérifier AOT ready, la requête correspondante et stale |
| Bruit en AOT | Comparer avec Interpreter; vérifier entrées, capteurs et fichiers sonores |
| Mouvement inactif | Vérifier permissions, capteurs et chemin Faust |
| AOT iOS absente | Normal: iOS utilise Interpreter |
| Suppression échouée | Actualiser et sélectionner des lignes explicites |

Pour un rapport, indiquez version, plateforme, nom de Piece, mode d'exécution,
étapes et heure approximative. Ne partagez pas de numéros d'appareil, clés,
identifiants ou fichiers privés.
