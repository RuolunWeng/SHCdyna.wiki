Bienvenue dans le wiki SHCdyna !

## Fonctionnalités

### Compilation Dynamique

- **Description** : Compiler et exécuter du code Faust en temps réel pour une performance musicale dynamique et interactive.
- **Avantages** : Passer facilement d’une pièce Faust à une autre au sein de l’application, améliorant ainsi la flexibilité et la créativité dans la composition et la performance musicale.

### Création d'Interface Utilisateur : "SHCUI"

- **Description** : Créer des interfaces utilisateur basées sur un écran multitouch pour une expérience musicale personnalisée, intuitive et expressive grâce à SHCUI (Smart Hand Computer User Interface). SHCUI permet l'intégration de divers contrôles interactifs, offrant une manipulation en temps réel des paramètres sonores dans un cadre de performance.

#### Format de Déclaration "SHCUI"

Dans votre fichier .dsp, déclarez l'interface [SHCUI] requise via des métadonnées, qui sera positionnée sur l'écran. Les types d'interface [SHCUI] incluent des types standard et des fonctions spéciales, offrant une grande flexibilité pour le contrôle sonore interactif.

**Format des Métadonnées [SHCUI]** :
```
[SHCUI:NomOnglet Type X Y L H R V B A]
```

- **NomOnglet** : Les éléments [SHCUI] peuvent être placés dans plusieurs onglets ou regroupés dans le même onglet s'ils partagent le même titre.
- **X Y L H R V B A** : 
  - **X Y** : Position en % du coin supérieur gauche du rectangle.
  - **L H** : Largeur et hauteur du rectangle en %.
  - **R V B A** : Couleur et transparence du rectangle, définies en valeurs Rouge/Vert/Bleu/Alpha (0-255).

#### **Types Disponibles [SHCUI]** :

- **_SHCUI Standard_** :
    - **button** : Envoie 1 lorsque pressé et retourne automatiquement à 0 lorsqu'il est relâché.
    - **checkbox** : Basculer entre les états 0 et 1 (éteint/allumé).
    - **hslider** : Mouvement horizontal, échelle de MIN à MAX.
    - **vslider** : Mouvement vertical, échelle de MIN à MAX.
    - **hbargraph/vbargraph** : Vumètre horizontal et vertical pour visualiser les paramètres Faust.

- **_SHCUI Spécial_** :
    - **trigCounter** : Un bouton déclencheur qui incrémente un compteur en boucle (de MIN à MAX).
    - **pad** : Envoie 1 lorsqu'il est touché et fournit les coordonnées X et Y de la position de contact. Les valeurs X et Y sont mappées aux paramètres avec des extensions _X / _Y.
    - **setRef** : Un type "button" utilisé pour initialiser les coordonnées angulaires via "setRef" (matrice de rotation).

- **_Système de Cues SHCUI_** :
    - **touchCueManager** : Une liste de cues par défaut de 1 à 10, modifiable selon les besoins.
    - **trigCue** : Un bouton déclencheur utilisé pour avancer dans la liste "touchCueManager".
    - **nextCue** : Passe à la position suivante dans la liste "touchCueManager" lorsqu'elle est déclenchée par le prochain "trigCue".
    - **prevCue** : Passe à la position précédente dans la liste "touchCueManager" lorsqu'elle est déclenchée par le prochain "trigCue".
    - **initCue** : Initialise instantanément la position dans la liste "touchCueManager".

```faust
// Exemple UI standard
  on_off = checkbox("[1]OnOff [SHCUI:DEMO checkbox 0 0 50 50 255 0 255 255]");
```
```faust
// Exemple UI spécial
  touch01X = hslider("Pad1_X",0,0,1,0.001);
  touch01Y = hslider("Pad1_Y",0,0,1,0.001);
  touchGate01 = checkbox("Pad1 [SHCUI: DEMO pad 0 0 50 50 0 255 255 200]");
```

```faust
// Exemple système de cue
  select_sample = nentry("cue [SHCUI:DEMO trigCue 50 0 50 30 255 0 0 255] [touchCueManager: {1:'Votre échantillon1';2:'Votre échantillon2';3:'Votre échantillon3'}]", 1, 1, 3, 1);
  trigNextCue = button("goNext [SHCUI: DEMO nextCue 50 30 50 30 255 255 0 150]");
  trigPrevCue = button("goPrev [SHCUI: DEMO prevCue 0 30 50 30 255 255 0 150]");
  trigInitCue = button("initCue [SHCUI: DEMO initCue 50 60 50 30 255 255 255 150]");
```


### Styles SHCUI et OSC sur Android

Ouvrez la Piece intégrée **SHC_UI** pour essayer les onglets, boutons, curseurs, pads XY, champs numériques, potentiomètres, menus, choix radio, indicateurs, capteurs, niveau du microphone et cues. Cette Piece teste l'interface en silence. Pour entendre le moteur audio, ouvrez une Piece pédagogique.

| Contrôle Faust et type SHCUI | Métadonnée facultative | Affichage Android |
| --- | --- | --- |
| `hslider`, `vslider`, `nentry` | `[style:knob]` | Potentiomètre à plage linéaire |
| `hslider`, `vslider`, `nentry` | `[style:menu{'Low':48;'Middle':60;'High':72}]` | Menu dont les valeurs DSP sont explicites |
| `hslider`, `vslider` | `[style:radio{'A':0;'B':2;'C':5}]` | Choix visibles associés à ces valeurs |
| `hbargraph`, `vbargraph` | `[style:led]` ou `[style:numerical]` | Indicateur LED ou numérique |
| `nentry` | `[unit:Hz]` (facultatif) | Saisie directe et réglage par pas |

Les styles Android sont disponibles depuis la version 1.4.0. Android 1.4.2 mémorise les préférences OSC et MIDI par Piece et les applique au prochain chargement. OSC est désactivé par défaut sur une nouvelle installation; une mise à niveau conserve le comportement précédent. MIDI est désactivé par défaut et indépendant d'OSC. Interpreter et AOT vérifiée prennent en charge OSC et MIDI 1.0 CC bidirectionnel. L'Interpreter et l'AOT utilisent les chemins Faust complets et les alias déclarés dans le DSP. Touchez deux fois **Setting** pour régler l'adresse IP de destination, le port d'écoute du téléphone et le port de destination. Les ports UDP par défaut sont 5510 en entrée et 5511 en sortie. Si le port d'entrée est occupé, l'AOT essaie les ports suivants et indique le port réellement ouvert dans le journal Android.

Un alias `[osc:/gain]` convertit la plage 0–1 vers celle du paramètre DSP. Pour −60 à 0 dB, 0,25 donne −45 dB. Le retour OSC effectue la conversion inverse. Avec `[osc:/note 48 72]`, envoyez directement les valeurs MIDI 48, 60 ou 72 du menu. Les appareils doivent pouvoir communiquer sur le réseau utilisé.

<img src="https://github.com/RuolunWeng/SHCdyna/raw/main/screenshot/android-shcui-knobs.png" alt="SHC_UI knobs" width="230"> <img src="https://github.com/RuolunWeng/SHCdyna/raw/main/screenshot/android-shcui-menu.png" alt="SHC_UI menus" width="230">

Exemple Faust avec un potentiomètre, un menu et deux alias OSC.

```faust
import("stdfaust.lib");

gain = hslider("Gain[SHCUI:Play hslider 5 8 90 45 80 160 220 220][style:knob][unit:dB][osc:/gain]", -30, -60, 0, 0.5);
note = nentry("Note[SHCUI:Play nentry 5 62 90 30 80 180 140 220][style:menu{'Low':48;'Middle':60;'High':72}][osc:/note 48 72]", 60, 48, 72, 1);

process = os.osc(ba.midikey2hz(note)) * ba.db2linear(gain) * 0.1;
```

### Détection de Mouvements : "motion.lib"

- **Description** : Créer des interactions via des capteurs de mouvement intégrés dans iOS. Ces descripteurs peuvent être utilisés pour moduler divers paramètres audio en fonction des mouvements de l'utilisateur.
  
- **Types Disponibles "motion.lib"** : Inclinomètres, chocs, vitesse de rotation, captures angulaires...

#### Format de Déclaration "motion.lib"

Dans votre fichier .dsp, déclarez les contrôleurs de mouvement dont vous avez besoin comme suit :
```faust
//Support pour «motion.lib»
  titi = hslider("titi[motion:ixp]",0,0,1,0.01);
  toto = hslider("toto[motion:totalMotion]",0,0,1,0.01);
  tata = hslider("tata[motion:totalaccel]",0,0,1,0.01);
```
#### Configuration des Paramètres "motion.lib"
Double-cliquez sur "Réglage" pour configurer les paramètres "motion.lib" depuis l'application.

### Gestion de Communication : "osc"

- **Description** : Permettre l'interaction et le contrôle à distance des paramètres audio à partir d'autres applications musicales ou inversement. Le protocole OSC (Open Sound Control) est utilisé pour la communication réseau entre applications musicales.

#### Format de Déclaration "osc"
Dans votre fichier .dsp, déclarez l'interface [osc:] requise dans les métadonnées :
```faust
//Support pour «osc»
touchGate = checkbox("SHC_Pad [SHCUI: DEMO pad 0 0 100 100 0 255 0 200] [osc:/touchgate]");
```

#### Configuration "osc"
Assurez-vous que votre appareil iOS est connecté au même réseau que votre ordinateur, par exemple. Double-cliquez sur "Réglage" pour configurer les paramètres OSC depuis l'application.

### Affichage Supplémentaire de Paramètres : "showName"
- **Description** : Affichage permettant de régler certains paramètres via l'interface de réglage utilisateur.
#### Format de Déclaration "showName"
Dans votre fichier .dsp, déclarez l'interface [showName:] requise dans les métadonnées :
```faust
//Support pour «showName»
parameter = nentry("UIparamName [showName:paramName]", def, min, max, step);
```
#### Configuration "showName"
Double-cliquez sur "Réglage" pour configurer les paramètres depuis l'application.

## Installation

Téléchargez les paquets Android et Desktop dans les [Releases GitHub](https://github.com/RuolunWeng/SHCdyna/releases). Pour iOS, installez SHCdyna depuis l’[App Store](https://apps.apple.com/app/shcdyna/id6504476288).

## Utilisation

### Pièces Intégrées
1. Double-cliquez sur "Pièce".
2. Double-cliquez sur la pièce SmartFaust pour sélectionner et jouer.

Note : 
- Vous ne pouvez pas supprimer les pièces intégrées.

### Créez Votre Instrument
1. Préparez votre "yourInstrument.dsp" programmé en langage Faust.
2. Compressez directement tous les fichiers sources (sons, bibliothèques) dans un fichier .zip.
3. Renommez ce fichier en "yourInstrument.FaustPiece".
4. Transférez la Piece depuis Desktop Companion. AirDrop est aussi disponible sur iOS.
5. Double-cliquez sur "Charger" pour rechercher et charger votre .FaustPiece depuis SHCdyna.
6. Double-cliquez sur la pièce dans le menu pour la jouer ou la supprimer.

Note : 
- Assurez-vous que votre .FaustPiece contient au moins un fichier "yourInstrument.dsp" portant le même nom que le fichier .zip.
- Pas d'espaces dans le nom de votre .FaustPiece, les noms des pièces intégrées ne sont pas autorisés.
- Veillez à maintenir la cohérence des noms lors de la conservation d'anciens fichiers.
- L'application vous notifiera de tout problème rencontré lors de la vérification du fichier.

#### Démo 
- **Exemple_1 sinusoïde** : 
  - 2 Sinusoïdes : "freq" et "vol" contrôlés par les mouvements SHCdyna et SHCUI
  - Code FAUST complet [sinusoide.dsp](https://faustide.grame.fr/?autorun=1&voices=0&name=sinusoide&inline=ZGVjbGFyZSBuYW1lICJzaW51c29pZGUiOwpkZWNsYXJlIGF1dGhvciAiR2FtZUxBTiI7CgppbXBvcnQgKCJzdGRmYXVzdC5saWIiKTsKCi8vLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tCi8vIE1haW4gUHJvY2VzcyBfIDIgU2ludXNvaWRlcyBfIGZyZXEgYW5kIHZvbCBjb250cm9sbGVkIGJ5IHNtYXJ0cGhvbmUgbW90aW9uCnByb2Nlc3MgPSBtb2RlX3N3aXRjaCA6IG9zLm9zYyAqIDAuMzMzICogdm9sdW1lIDw6IHNpbnVzX3JldmVyYixfIDogZHJ5X3dldCA8OiBsaW1pdGVyIDo-XyAqIG9uX29mZjsKCi8qCi0tLVNwZWNpYWwgbWV0YWRhdGEgVUkgRm9yIFNIQyBbU0hDVUldLS0tCltTSENVSTpUYWJUaXRsZSBUeXBlcyBYIFkgVyBIIFIgRyBCIEFdClRhYlRpdGxlID0%2BIGNvdWxkIGJlIHB1dCBpbiBzZXZlcmFsIHRhYnMgb3IgdGhlIHNhbWUgdGFiIGlmIHRoZXkgaGF2ZSB0aGUgc2FtZSB0aXRsZSBuYW1lClR5cGVzID0%2BICJidXR0b24iImNoZWNrYm94IiJoc2xpZGVyIiJ2c2xpZGVyIgogICAgICAgICAidHJpZ0N1ZSIibmV4dEN1ZSIicHJldkN1ZSIiaW5pdEN1ZSIic2V0UmVmIiJ0cmlnQ291bnRlciIicGFkIgpYIFkgVyBIID0%2BIGZyYW1lIENvb3JkaW5hdGlvbiBYL1k7IFdpZHRoL0hlaWdodCBbaW4gcGVyY2VudCAwLTEwMF0gClIgRyBCIEEgPT4gZnJhbWUgQ29sb3IgaW4gUmVkL0dyZWVuL0JsdWUvQWxwaGEgWzAtMjU1XQotLS0KKi8KLy8tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0KLy8gLS0tVXBkYXRlIGZvciBTSEMgW1NIQ1VJXS0tLSAKLy8gX19fQWRkIGEgY2hlY2tib3ggYXMgYSBPTi9PRkZfXwpvbl9vZmYgPSBjaGVja2JveCgiWzFdT25PZmYgW1NIQ1VJOkRFTU8gY2hlY2tib3ggMCAwIDUwIDUwIDI1NSAwIDI1NSAyNTVdIik7Ci8vIC0tLVVwZGF0ZSBmb3IgU0hDIFtTSENVSV0tLS0gCi8vIF9fX0FkZCBhIHRyaWdDb3VudGVyIHRvIHRyaWcgYmV0d2VlbiBzb3VuZCBtb2R1bGVfc2ludXNfXwovLyBEZWZhdWx0IG1vZGUgPSBzbGlkZSAoMCkKdG9nZ2xlX21vZGUgPSBjaGVja2JveCgiWzBdU0xJREVfU0NBTEUgW1NIQ1VJOkRFTU8gdHJpZ0NvdW50ZXIgNTAgMCA1MCA1MCAwIDI1NSAyNTUgMjU1XSIpOwoKLy8tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0KbW9kZV9zd2l0Y2ggPSBzZWxlY3QyKHRvZ2dsZV9tb2RlLCBmcmVxX3NsaWRlLCBzY2FsZSk7CmZyZXFfc2xpZGUgPSBoc2xpZGVyKCJTbGlkZSBbdW5pdDpIel1bYWNjOjAgMCAtMTAgMCAxMF1baGlkZGVuOjBdIiwgZnJlcSg1KSwgZnJlcSgwKSwgZnJlcSgxMCksIDAuMDAxKSA6IHNpLnNtb290aCgwLjk5OCk7CmZyZXFfc2NhbGUgPSBoc2xpZGVyKCJSYWRpbyBbdW5pdDpIel1bYWNjOjAgMCAtMTAgMCAxMF1baGlkZGVuOjBdIiwgMSwgMCwgKE4tMSksIDEpOwp2b2x1bWUgPSBoc2xpZGVyKCJWb2x1bWUgW2hpZGRlbjowXVthY2M6MSAwIC05IDAgMTBdIiwgMC4zNSwgMCwgMC43LCAwLjAwMSk6c2kuc21vb3RoKDAuOTkxKTptaW4oMSk6bWF4KDApOwoKCi8vLS0tLS0tLS0tLS0tLS0tLS0gRnJlcXVlbmNpZXMgLS0tLS0tLS0tLS0tLS0tLS0tLS0vLwpOID0gMTE7CnNjYWxlID0gcGFyKGksIE4sIGZyZXEoaSkgKiBjaG9pY2UoaSkpIDo%2BXzsKY2hvaWNlKG4pID0gYWJzKGZyZXFfc2NhbGUgLSBuKSA8IDAuNTsKCmZyZXEoMCkgPSA1MjMuNTsKZnJlcSgxKSA9IDU4Ny4zOwpmcmVxKDIpID0gNjIyLjM7CmZyZXEoMykgPSA3ODQ7CmZyZXEoNCkgPSA4MzAuNjsKZnJlcSg1KSA9IDEwNDYuNTsKZnJlcSg2KSA9IDExNzQuNzsKZnJlcSg3KSA9IDEyNDQuNTsKZnJlcSg4KSA9IDE1Njg7CmZyZXEoOSkgPSAxNjYxLjI7CmZyZXEoMTApID0gMjA5MzsKCi8vLS0tLS0tLS0tLS0tLS0tLS0gTGltaXRlciAtLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS8vCmxpbWl0ZXIoeCx5KSA9IHgqY29lZmYseSpjb2VmZgp3aXRoIHsKICAgIGVwc2lsb24gPSAxLyg0NDEwMCoxLjApOwogICAgcGVhayA9IG1heChhYnMoeCksYWJzKHkpKSA6IG1heCB%2BIC0oZXBzaWxvbik7CiAgICBjb2VmZiA9IDEuMC9tYXgoMS4wLHBlYWspOwp9OwoKLy8tLS0tLS0tLS0tLS0tLS0tLS0gUmV2ZXJiIC0tLS0tLS0tLS0tLS0tLS0tLS0tLS0vLwpzaW51c19yZXZlcmIgPSBfPDogaW5zdHJSZXZlcmIgOj5fOwoKaW5zdHJSZXZlcmIgPSBfLF8gPDogKihyZXZlcmJHYWluKSwqKHJldmVyYkdhaW4pLCooMSAtIHJldmVyYkdhaW4pLCooMSAtIHJldmVyYkdhaW4pIDoKcmUueml0YV9yZXYxX3N0ZXJlbyhyZGVsLGYxLGYyLHQ2MGRjLHQ2MG0sZnNtYXgpLF8sXyA8OiBfLCEsXywhLCEsXywhLF8gOiArLCsKd2l0aCB7CiAgIHJldmVyYkdhaW4gPSAwLjQ7CiAgIHJvb21TaXplID0gMjsKICAgcmRlbCA9IDIwOwogICBmMSA9IDIwMDsKICAgZjIgPSA2MDAwOwogICB0NjBkYyA9IHJvb21TaXplKjM7CiAgIHQ2MG0gPSByb29tU2l6ZSoyOwogICBmc21heCA9IDQ4MDAwOwp9OwoKZHJ5X3dldCh4LHkpID0gKHgqYykgKyAoeSooMS1jKSkgd2l0aCB7CiAgICBjID0gdnNsaWRlcigiWzFdIERyeS9XZXQgTWl4IFtoaWRkZW46MV1bc3R5bGU6a25vYl0iLCAxLDAsMS4wLDAuMDEpIDogc2kuc21vbzsKfTsK)
  - ![](https://github.com/RuolunWeng/SHCdyna/blob/main/screenshot/Example_1.png)

- **Example_2 SoloDemo_SHCUI_Cue**: 
  - 3 sound generators(Sinusoide, Wind, Rain): ccontrôlés par les mouvements SHCdyna Cue System et SHCUI
  - code FAUST complet: [SoloDemo_SHCUI_Cue.dsp](https://faustide.grame.fr/?autorun=1&voices=0&name=soloDemo_SHCUI_Cue&inline=ZGVjbGFyZSBuYW1lIAkJIlNvbG9EZW1vX1NIQ1VJX0N1ZSI7CmRlY2xhcmUgdmVyc2lvbiAJIjMuNyI7CmRlY2xhcmUgYXV0aG9yIAkJIkFsbGVuIjsKCgoKCnByb2Nlc3MgPSByYWluR2VuLCB3aW5kR2VuLCBzaW51c0dlbiA6Pl8sKF8gCgkJCQkJCQkJCQkJPDphdHRhY2goXyx0cmlnTmV4dEN1ZSksCgkJCQkJCQkJCQkJYXR0YWNoKF8sdHJpZ1ByZXZDdWUpLAoJCQkJCQkJCQkJCWF0dGFjaChfLHRyaWdJbml0Q3VlKSwKCQkJCQkJCQkJCQlhdHRhY2goXyx0cmlnc2V0UmVmKTo-Lyg0KSk7CgoKCi8vIGRlY2xhcmUgY29ubmVjdGlvbiBVSQpjdWVOdW0gPSBuZW50cnkoImN1ZSBbU0hDVUk6IEN1ZSB0cmlnQ3VlIDAgMCA1MCAzMCAyNTUgMCAwIDE1MF0gW3RvdWNoQ3VlTWFuYWdlcjogezA6J2luaXQnOyAxOidyYWluR2VuJzsgMjond2luZEdlbic7IDM6ICdzaW51c0dlbid9XSIsMCwwLDMsMSk7CnRyaWdOZXh0Q3VlID0gYnV0dG9uKCJnb05leHQgW1NIQ1VJOiBDdWUgbmV4dEN1ZSA1MCAzMCA1MCAzMCAyNTUgMjU1IDAgMTUwXSIpOwp0cmlnUHJldkN1ZSA9IGJ1dHRvbigiZ29QcmV2IFtTSENVSTogQ3VlIHByZXZDdWUgMCAzMCA1MCAzMCAyNTUgMjU1IDAgMTUwXSIpOwp0cmlnSW5pdEN1ZSA9IGJ1dHRvbigiaW5pdEN1ZSBbU0hDVUk6IEN1ZSBpbml0Q3VlIDUwIDAgNTAgMzAgMjU1IDI1NSAyNTUgMTUwXSIpOwoKdHJpZ3NldFJlZiA9IGJ1dHRvbigic2V0cmVmX3JvdGFbb3NjOi9zZXRSZWZdW1NIQ1VJOiBNYXN0ZXIgc2V0UmVmIDUwIDAgNTAgMjUgMCAwIDI1NSAyNTVdIik7Cgp0b3VjaEdhdGUgPSBjaGVja2JveCgiT25PZmYgW1NIQ1VJOiBNYXN0ZXIgY2hlY2tib3ggMCAwIDUwIDI1IDAgMjU1IDAgMTUwXSIpOwp2b2x1bWUgPSBoc2xpZGVyKCJNYXN0ZXJWb2wgW1NIQ1VJOiBNYXN0ZXIgaHNsaWRlciAwIDI1IDEwMCAyNSAwIDI1NSAyNTUgMTUwXSIsMCwwLDEsMC4wMSk7CnBhcmFtID0gaHNsaWRlcigicGFyYW1bbW90aW9uOkFtcFpdIiwwLDAsMSwwLjAxKTsKCgovLy0tLS0tLS0tLS0tLS0tLS0tLS0tLS1gcmFpbmAtLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLQovLyBBIHZlcnkgc2ltcGxlIHJhaW4gc2ltdWxhdG9yCi8vCi8vICMjIyMgVXNhZ2UKLy8KLy8gYGBgCi8vICByYWluKGQsbCkgOiBfLF8KLy8gYGBgCi8vCi8vIFdoZXJlOgovLwovLyAqIGBkYDogaXMgdGhlIGRlbnNpdHkgb2YgdGhlIHJhaW46IGJldHdlZW4gMCBhbmQgMQovLyAqIGBsYDogaXMgdGhlIGxldmVsICh2b2x1bWUpIG9mIHRoZSByYWluOiBiZXR3ZWVuIDAgYW5kIDEKLy8KLy8tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tCgppbXBvcnQoInN0ZGZhdXN0LmxpYiIpOwoKcmFpbihkZW5zaXR5LGxldmVsKSA9IG5vLm11bHRpbm9pc2UoMikgOiBwYXIoaSwgMiwgZHJvcCkgOiBwYXIoaSwgMiwgKihsZXZlbCkpCgl3aXRoIHsKCQlkcm9wID0gXyA8OiBAKDEpLCAoYWJzIDwgZGVuc2l0eSkgOiAqOwoJfTsKCnJhaW5HZW4gID0gCXJhaW4gKAoJCQkJaHNsaWRlcigidjpyYWluL2RlbnNpdHkgW3Nob3dOYW1lOiByYWluL2RlbnNpdHldIiwgMC4zLCAwLCAxLCAwLjAxKSwKCQkJCXBhcmFtKihjdWVOdW09PTEpKiB0b3VjaEdhdGUgKiB2b2x1bWUKCQkJCS8vaHNsaWRlcigidjpyYWluL3ZvbHVtZSIsIDAuNSwgMCwgMSwgMC4wMSkKCQkJKTsKCgovLy0tLS0tLS0tLS0tLS0tLS0tLS0tLS1gd2luZGAtLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLQovLyBBIHZlcnkgc2ltcGxlIHdpbmQgc2ltdWxhdG9yLCBiYXNlZCBvbiBhIGZpbHRlcmVkIHdoaXRlIG5vaXNlCi8vCi8vICMjIyMgVXNhZ2UKLy8KLy8gYGBgCi8vICB3aW5kKGYpIDogXwovLyBgYGAKLy8KLy8gV2hlcmU6Ci8vCi8vICogYGZgOiBpcyB0aGUgZm9yY2Ugb2YgdGhlIHdpbmQ6IGJldHdlZW4gMCBhbmQgMQovLwovLy0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0KCmltcG9ydCgic3RkZmF1c3QubGliIik7Cgp3aW5kKGZvcmNlLGxldmVsKSA9IG5vLm11bHRpbm9pc2UoMikgOiBwYXIoaSwgMiwgdmUubW9vZ192Y2ZfMmJuKGZvcmNlLGZyZXEpKSA6IHBhcihpLCAyLCAqKGZvcmNlKSkgOiBwYXIoaSwgMiwgKihsZXZlbCkpCgl3aXRoIHsKCQlmcmVxID0gKGZvcmNlKjg3KSsxIDogYmEucGlhbm9rZXkyaHo7Cgl9OwoKd2luZEdlbiA9IC8vd2luZCAoIGhzbGlkZXIoInY6d2luZC9mb3JjZSIsMC42NiwwLDEsMC4wMSkgOiBzaS5zbW9vdGggKDAuOTk3KSApOwoJCXdpbmQgKCBwYXJhbSA6IHNpLnNtb290aCAoMC45OTcpICwgdm9sdW1lICogKGN1ZU51bSA9PSAyKSAqIHRvdWNoR2F0ZSApIDsKCgovLy0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tCi8vIAkJCVNpbnVzb2lkYWwgT3NjaWxsYXRvcgovLy0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tLS0tCgppbXBvcnQoInN0ZGZhdXN0LmxpYiIpOwoKdm9sIAkJCT0gdm9sdW1lICogKGN1ZU51bSA9PSAzKSAqIHRvdWNoR2F0ZSA6IHNpLnNtb28gOy8vaHNsaWRlcigidm9sdW1lIFt1bml0OmRCXSIsIDAsIC05NiwgMCwgMC4xKSA6IGJhLmRiMmxpbmVhciA6IHNpLnNtb28gOwpmcmVxIAkJCT0gcGFyYW0qODgwKzQ0MDsgLy9oc2xpZGVyKCJmcmVxIFt1bml0Okh6XSIsIDEwMDAsIDIwLCAyNDAwMCwgMSk7CgpzaW51c0dlbiAJCT0gb3Mub3NjKGZyZXEpIDw6IF8qIHZvbCwgXyogdm9sOwo%3D)
  - ![](https://github.com/RuolunWeng/SHCdyna/blob/main/screenshot/Example_2_1.png)
  - ![](https://github.com/RuolunWeng/SHCdyna/blob/main/screenshot/Example_2_2.png)
---

## Plus d'Info
L'application **SHCdyna** est la suite du projet Open Source **‘faust2smartphone’**. **‘faust2smartphone’** permet de générer des applications autonomes iOS/Android pour le **Smart Hand Computer** à partir du même code utilisé pour **SHCdyna**.

**Liens Utiles**:  
- [SHCdyna](https://www.lisilog.com/en/shcdyna-en/)  
- [faust2smartphone](https://github.com/RuolunWeng/faust2smartphone)  
- [Smart Hand Computer](https://www.lisilog.com/en/shc-2/)
