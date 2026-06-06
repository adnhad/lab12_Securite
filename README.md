# Bypass Root Detection avec Medusa

## Objectif

Ce rapport presente un test de **bypass de detection root** sur l'application Android **UnCrackable Level 2** avec l'outil **Medusa**.

L'objectif est de documenter les etapes realisees pour contourner une detection root basee sur **RootBeer**, afin de continuer l'analyse dynamique de l'application dans un environnement Android controle.

> Ce travail est realise uniquement dans un cadre de laboratoire de securite mobile.

## Informations generales

| Element | Valeur |
|---|---|
| Application analysee | UnCrackable Level 2 |
| Package Android | `owasp.mstg.uncrackable2` |
| Outil principal | Medusa |
| Module Medusa | `root_detection/rootbeer_detection_bypass` |
| Instrumentation | Frida |
| Device utilise | Android Emulator 5554 |
| Environnement | Windows / PowerShell |

## 1. Installation et preparation de Medusa

![Installation de Medusa](images/2.png)

Cette capture montre la preparation de l'environnement Medusa depuis PowerShell.

Les commandes visibles sont :

```bash
git clone https://github.com/ch0pin/medusa
cd medusa
pip install -r requirements.txt
```

Medusa est d'abord clone depuis GitHub, puis ses dependances Python sont installees avec `pip`.

On observe plusieurs dependances importantes :

- `frida`
- `frida-tools`
- `androguard`
- `requests`
- `apkInspector`
- `cmd2`
- `click`
- `PyYAML`

Ces dependances permettent a Medusa d'interagir avec Android, d'utiliser Frida pour l'instrumentation dynamique et de charger ses modules d'analyse ou de bypass.

## 2. Lancement de Medusa

![Lancement de Medusa](images/3.png)

Medusa est lance avec la commande :

```bash
py medusa.py
```

Au demarrage, l'outil charge ses modules :

```text
Loading modules...
Total modules available 124
All one....
```

La capture montre ensuite les devices disponibles :

```text
0) Local System
1) Local Socket
2) GDB Remote Stub
3) Android Emulator 5554
```

Le device interessant pour ce test est :

```text
emulator-5554
```

Cela confirme que l'emulateur Android est bien detecte par Medusa et peut etre utilise comme cible.

## 3. Identification de l'application cible avec Frida

![Identification du package avec Frida](images/1.png)

Avant de lancer le bypass, la commande suivante est utilisee pour lister les applications disponibles sur le device Android :

```bash
frida-ps -Uai
```

Dans la liste, l'application cible apparait sous le nom :

```text
Uncrackable Level 2
```

Son identifiant Android est :

```text
owasp.mstg.uncrackable2
```

Cette etape est essentielle, car Medusa doit connaitre le package exact pour s'attacher a la bonne application. Une erreur dans le package empecherait le module de bypass d'etre applique correctement.

## 4. Selection du module RootBeer Detection Bypass

![Selection du module RootBeer](images/4.png)

Dans l'interface Medusa, le module suivant est selectionne :

```text
use root_detection/rootbeer_detection_bypass
```

Medusa confirme ensuite le module actif :

```text
Current Mods:
0) root_detection/rootbeer_detection_bypass
```

Ce module sert a contourner les controles de detection root bases sur **RootBeer**.

RootBeer est une bibliotheque Android souvent utilisee pour detecter si un appareil est roote. Elle peut verifier plusieurs indicateurs, comme :

- la presence du binaire `su` ;
- les chemins systeme associes au root ;
- les applications de gestion root ;
- certaines proprietes systeme suspectes ;
- des fichiers ou permissions indiquant un environnement modifie.

Le module Medusa a pour role d'intercepter ces controles et de modifier leur resultat pendant l'execution de l'application.

## 5. Execution du bypass sur UnCrackable Level 2

![Execution du bypass avec Medusa](images/5.png)

Le bypass est lance avec la commande :

```bash
medusa --not-interactive -p owasp.mstg.uncrackable2
```

La capture montre que Medusa recharge les modules puis affiche les devices disponibles. L'emulateur Android est selectionne avec l'index :

```text
3
```

Medusa affiche ensuite les proprietes du device :

```text
ro.product.manufacturer: Google
ro.product.name: sdk_gphone_x86
ro.build.version.all_codenames: REL
```

Ces informations confirment que Medusa est bien connecte a l'emulateur Android et qu'il peut appliquer le module `rootbeer_detection_bypass` sur l'application `owasp.mstg.uncrackable2`.

## Fonctionnement du bypass

Le bypass repose sur l'instrumentation dynamique avec Frida.

L'application peut appeler des fonctions RootBeer pour verifier si l'appareil est roote. Medusa charge alors un module qui intercepte ces appels et modifie les valeurs retour.

Au lieu de recevoir une reponse indiquant que l'appareil est roote, l'application recoit une reponse indiquant que l'environnement semble normal.

Le principe est donc le suivant :

| Etape | Description |
|---|---|
| 1 | L'application lance ses controles anti-root |
| 2 | RootBeer verifie plusieurs indicateurs systeme |
| 3 | Medusa intercepte les appels avec Frida |
| 4 | Les resultats sont modifies dynamiquement |
| 5 | L'application pense que le device n'est pas roote |

## Resultat attendu

Apres l'execution du module Medusa, l'application **UnCrackable Level 2** ne devrait plus bloquer l'utilisateur a cause de la detection root.

Le resultat attendu est :

- l'application reste ouverte ;
- la detection root est contournee ;
- l'analyse dynamique peut continuer ;
- Frida reste utilisable pendant l'execution ;
- Medusa permet de charger d'autres modules si necessaire.

## Resume des captures

| Capture | Role dans l'analyse |
|---|---|
| `images/medusa/5.png` | Installation de Medusa et de ses dependances |
| `images/medusa/2.png` | Lancement de Medusa et detection des devices |
| `images/medusa/3.png` | Identification du package avec `frida-ps -Uai` |
| `images/medusa/1.png` | Selection du module `rootbeer_detection_bypass` |
| `images/medusa/4.png` | Execution du bypass sur `owasp.mstg.uncrackable2` |

## Commandes utilisees

### Installation

```bash
git clone https://github.com/ch0pin/medusa
cd medusa
pip install -r requirements.txt
```

### Lancement de Medusa

```bash
py medusa.py
```

### Identification de l'application

```bash
frida-ps -Uai
```

### Selection du module dans Medusa

```text
use root_detection/rootbeer_detection_bypass
```

### Execution du bypass

```bash
medusa --not-interactive -p owasp.mstg.uncrackable2
```

## Conclusion

Ce test montre comment Medusa peut etre utilise pour contourner une protection de detection root sur une application Android de laboratoire.

Dans ce cas, l'application cible est **UnCrackable Level 2** et le module utilise est :

```text
root_detection/rootbeer_detection_bypass
```

Medusa s'appuie sur Frida pour intercepter les controles RootBeer et modifier leurs resultats a l'execution. Cela permet de poursuivre l'analyse dynamique meme lorsque l'application tente de bloquer son execution sur un appareil roote.

Ce type de manipulation est utile pour comprendre les limites des protections anti-root et evaluer la robustesse des mecanismes de securite mobile.
