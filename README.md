# LAB 19 — Exploitation SnakeYAML sur Android avec patch Smali

## 1. Objectif du lab

Ce lab a pour objectif d’analyser et d’exploiter une application Android vulnérable appelée **Snake.apk**.

L’application contient plusieurs protections, notamment la détection de root, la vérification d’un extra Intent nommé `SNAKE`, la lecture d’un fichier YAML depuis le stockage externe et l’utilisation de SnakeYAML pour instancier une classe Java.

Le but final est de contourner la détection root avec un patch Smali, créer un payload YAML, lancer l’application avec un Intent spécifique, puis récupérer le flag depuis les logs Android avec `logcat`.

---

## 2. Outils utilisés

Les outils utilisés dans ce lab sont :

- Android Debug Bridge : `adb`
- Jadx-GUI
- apktool
- uber-apk-signer
- VS Code
- Android Emulator
- PowerShell
- logcat

---

## 3. Structure du projet

```text
LAB_19_Snake/
│
├── README.md
├── Snake.apk
├── snake_smali/
├── snake_patched_unsigned.apk
├── snake_patched_unsigned-aligned-debugSigned.apk
└── Skull_Face.yml
```

---

## 4. Analyse statique avec Jadx-GUI

L’APK est d’abord ouvert avec **Jadx-GUI** afin d’analyser le code Java décompilé.

Dans le package principal, on identifie :

```text
com.pwnsec.snake
```

Les classes importantes sont :

```text
MainActivity
BigBoss
```

Dans `MainActivity`, on remarque que l’application charge une librairie native :

```java
System.loadLibrary("snake");
```

On remarque aussi plusieurs méthodes liées à la détection root :

```text
checkForDangerousBinaries()
checkForRootManagementApps()
checkForRootShell()
checkForWritableSystem()
isDeviceRooted()
```
<img width="752" height="423" alt="image" src="https://github.com/user-attachments/assets/12f98b4e-07a5-48ea-b348-32bbb88ef299" />


---

## 5. Détection root dans MainActivity

La méthode `isDeviceRooted()` appelle plusieurs fonctions de vérification :

```java
public static boolean isDeviceRooted(Context context) {
    return checkForDangerousBinaries()
        || checkForRootManagementApps(context)
        || checkForWritableSystem()
        || checkForRootShell();
}
```

Si une seule de ces fonctions retourne `true`, l’application considère que l’appareil est rooté.

Dans `onCreate()`, si le root est détecté, l’application se ferme :

```java
if (isDeviceRooted(getApplicationContext())) {
    Log.w("Rooted", "Root detected! Exiting application.");
    finish();
    System.exit(0);
}
```

Il faut donc patcher cette méthode pour qu’elle retourne toujours `false`.

<img width="757" height="426" alt="image" src="https://github.com/user-attachments/assets/aacdc3ba-a89d-4e97-a484-d12cf8c95eb5" />


---

## 6. Décompilation de l’APK avec apktool

L’APK est décompilé avec apktool afin d’accéder au code Smali.

Commande utilisée :

```powershell
java -jar "C:\Users\Simo\Downloads\apktool.jar" d Snake.apk -o snake_smali
```

Après l’exécution, apktool génère le dossier :

```text
snake_smali/
```

Ce dossier contient les fichiers Smali, le manifeste Android, les ressources et les librairies natives.

<img width="753" height="180" alt="image" src="https://github.com/user-attachments/assets/1ebc2722-d88d-439f-9240-3f4e2888d033" />


---

## 7. Code Smali original

Dans VS Code, on ouvre le dossier décompilé :

```text
snake_smali/
```

Ensuite, on recherche la méthode :

```text
isDeviceRooted
```

Le code Smali original contient plusieurs appels aux fonctions de détection root :

```smali
.method public static isDeviceRooted(Landroid/content/Context;)Z
    .locals 1

    invoke-static {}, Lcom/pwnsec/snake/MainActivity;->checkForDangerousBinaries()Z
    move-result v0

    if-nez v0, :cond_1

    invoke-static {p0}, Lcom/pwnsec/snake/MainActivity;->checkForRootManagementApps(Landroid/content/Context;)Z
    move-result p0

    if-nez p0, :cond_1

    invoke-static {}, Lcom/pwnsec/snake/MainActivity;->checkForWritableSystem()Z
    move-result p0

    if-nez p0, :cond_1

    invoke-static {}, Lcom/pwnsec/snake/MainActivity;->checkForRootShell()Z
    move-result p0
.end method
```
<img width="838" height="251" alt="image" src="https://github.com/user-attachments/assets/e233998e-5f03-4d12-8476-1094b080e5b8" />

---

## 8. Patch Smali de la détection root

Pour contourner la protection root, on remplace le contenu de la méthode `isDeviceRooted()` par un retour direct à `false`.

Code Smali patché :

```smali
.method public static isDeviceRooted(Landroid/content/Context;)Z
    .locals 1

    const/4 v0, 0x0
    return v0
.end method
```

La valeur `0x0` correspond à `false`.  
Après ce patch, l’application ne détecte plus l’émulateur comme un environnement rooté.

<img width="566" height="139" alt="image" src="https://github.com/user-attachments/assets/34f4834f-0de5-4fe3-81b1-44287be7780f" />

---

## 9. Recompilation de l’APK patché

Après modification du Smali, l’APK est recompilé avec apktool.

Commande utilisée :

```powershell
java -jar "C:\Users\Simo\Downloads\apktool.jar" b snake_smali -o snake_patched_unsigned.apk
```

Le fichier généré est :

```text
snake_patched_unsigned.apk
```

<img width="759" height="135" alt="image" src="https://github.com/user-attachments/assets/a85ed144-a126-43fd-855b-7c08c8d5f2e7" />


---

## 10. Signature et installation de l’APK patché

Après la recompilation, l’APK doit être signé avant installation.

Le fichier signé utilisé est :

```text
snake_patched_unsigned-aligned-debugSigned.apk
```

L’ancienne version de l’application est supprimée :

```powershell
adb uninstall com.pwnsec.snake
```

Puis la version patchée est installée :

```powershell
adb install snake_patched_unsigned-aligned-debugSigned.apk
```

Résultat attendu :

```text
Performing Streamed Install
Success
```

<img width="732" height="92" alt="image" src="https://github.com/user-attachments/assets/0fde2542-8693-48bd-98c0-655f7938d12f" />


---

## 11. Permission de lecture du stockage

L’application lit un fichier YAML depuis le stockage externe.  
Il faut donc lui accorder la permission de lecture :

```powershell
adb shell pm grant com.pwnsec.snake android.permission.READ_EXTERNAL_STORAGE
```

Cette permission permet à l’application d’accéder au fichier :

```text
/sdcard/snake/Skull_Face.yml
```

---

## 12. Analyse de la classe BigBoss

Dans Jadx-GUI, on analyse la classe suivante :

```text
com.pwnsec.snake.BigBoss
```

Cette classe charge aussi la librairie native :

```java
System.loadLibrary("snake");
```

Le constructeur reçoit une chaîne en paramètre :

```java
public BigBoss(String str)
```

Si la chaîne vaut exactement :

```text
Snaaaaaaaaaaaaaake
```

alors l’application appelle la fonction native :

```java
stringFromJNI(str)
```

Le résultat est ensuite converti depuis l’hexadécimal vers ASCII avec :

```java
hexToAscii()
```

Enfin, le résultat est affiché dans les logs Android avec :

```java
Log.d("BigBoss: ", hexToAscii(strStringFromJNI));
```

<img width="746" height="439" alt="image" src="https://github.com/user-attachments/assets/c450e02a-ed49-423d-96f6-7b9c1a955bbb" />


---

## 13. Création du payload YAML

On crée un fichier nommé :

```text
Skull_Face.yml
```

Contenu du fichier :

```yaml
!!com.pwnsec.snake.BigBoss ["Snaaaaaaaaaaaaaake"]
```

Ce payload demande à SnakeYAML d’instancier directement la classe Java `BigBoss`.

La chaîne `Snaaaaaaaaaaaaaake` est passée au constructeur de la classe.  
Cela déclenche ensuite l’appel à la fonction native `stringFromJNI()`.

---

## 14. Envoi du payload sur l’émulateur

Le dossier attendu par l’application est :

```text
/sdcard/snake/
```

Attention : le nom du dossier doit être en minuscule.

On crée le dossier :

```powershell
adb shell mkdir -p /sdcard/snake
```

Puis on envoie le fichier YAML :

```powershell
adb push Skull_Face.yml /sdcard/snake/Skull_Face.yml
```

On vérifie que le fichier existe :

```powershell
adb shell ls -l /sdcard/snake/
```

Résultat attendu :

```text
Skull_Face.yml
```


---

## 15. Lancement de l’application avec Intent

L’application attend un extra Intent nommé :

```text
SNAKE
```

avec la valeur :

```text
BigBoss
```

On lance donc l’application avec l’Intent suivant :

```powershell
adb shell am start -n com.pwnsec.snake/.MainActivity -e SNAKE BigBoss
```

Résultat attendu :

```text
Starting: Intent { cmp=com.pwnsec.snake/.MainActivity (has extras) }
```

**Image à ajouter : lancement de l’application avec l’Intent**

---

## 16. Lancement visuel de l’application

Après l’exécution de l’Intent, l’application démarre correctement.

L’écran affiche le message :

```text
Here's to you Boss 1932-1995
```

Cela confirme que l’application ne se ferme plus après la détection root.

<img width="348" height="669" alt="image" src="https://github.com/user-attachments/assets/0a359bdf-6f81-4420-a34e-7ca0ea086a40" />


---

## 17. Récupération du flag avec logcat

Le flag n’est pas affiché directement dans l’interface graphique.

Il est affiché dans les logs Android avec le tag :

```text
BigBoss
```

ou avec le contenu :

```text
PWNSEC
```

Commande utilisée avec PowerShell :

```powershell
adb logcat | Select-String -Pattern "PWNSEC"
```

Autre commande possible :

```powershell
adb logcat | Select-String -Pattern "BigBoss"
```


---

## Conclusion

Ce lab montre comment analyser une application Android protégée, patcher une détection root en Smali et exploiter une désérialisation SnakeYAML.

En combinant Jadx-GUI, apktool, Smali, ADB et logcat, il est possible de comprendre la logique interne de l’application, déclencher l’exécution de la classe `BigBoss` et récupérer le flag généré par la fonction native.
