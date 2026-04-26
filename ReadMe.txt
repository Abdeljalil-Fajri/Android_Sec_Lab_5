Rapport de Laboratoire : Reverse Engineering de Code Natif (JNI)
Ce rapport documente l'analyse de l'application UnCrackable-Level2.apk, dont la logique de validation est dissimulée dans une bibliothèque native compiled (.so).

1. Installation et Reconnaissance Dynamique
L'application est d'abord installée sur un émulateur pour observer son comportement de base.

PowerShell
# Installation de l'APK via ADB
adb install UnCrackable-Level2.apk

# Lancement manuel sur l'émulateur
# Observation : Un champ de saisie et un bouton "VERIFY" sont présents. 
# Toute saisie erronée renvoie le message "That's not it. Try again."
2. Analyse Statique Java (JADX GUI)
L'utilisation de JADX GUI permet de localiser le point de jonction entre le code Java et la logique native.

Observations dans MainActivity.java :

Un bloc static charge la bibliothèque nommée "foo" : System.loadLibrary("foo");.

La méthode de vérification appelle this.m.a(string).

Observations dans CodeCheck.java :

La classe contient la déclaration suivante : public native boolean bar(String str);.

Le mot-clé native confirme que la fonction est implémentée en C/C++ au sein du fichier libfoo.so.

3. Extraction de la Bibliothèque Native
Pour analyser le code compilé, il est nécessaire d'extraire le fichier binaire de l'archive APK.

PowerShell
# Extraction de l'APK (format ZIP)
Rename-Item -Path ".\UnCrackable-Level2.apk" -NewName "UnCrackable-Level2.zip"
Expand-Archive -Path ".\UnCrackable-Level2.zip" -DestinationPath ".\Extracted_APK"

# Localisation du binaire pour l'architecture de l'émulateur (x86_64)
cd .\Extracted_APK\lib\x86_64\
# Fichier identifié : libfoo.so
4. Analyse du Binaire (Ghidra)
Le fichier libfoo.so est importé dans Ghidra pour une décompilation du code machine vers le C.

Recherche du symbole JNI :
Dans le "Symbol Tree", la fonction exportée est identifiée sous le nom suivant (nomenclature JNI standard) :
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar

Analyse de la logique décompilée :
L'analyse du code C généré montre le processus suivant :

Une variable locale est initialisée avec une chaîne de caractères via strcpy.

La fonction de comparaison de chaînes strncmp est appelée.

La valeur comparée à l'entrée utilisateur est clairement visible en clair dans le code.

Données extraites :

Fonction de comparaison : strncmp(input_user, "Thanks for all the fish", 0x17)

Secret identifié : Thanks for all the fish

5. Validation du Secret
Le secret est saisi dans l'interface de l'application sur l'émulateur.

Action : Saisie de "Thanks for all the fish" puis clic sur "VERIFY".

Résultat : Affichage d'une boîte de dialogue "Success!" avec le message "This is the correct secret.".

6. Conclusion et Remédiation
L'analyse démontre que l'utilisation du JNI n'est qu'une forme d'obfuscation et non une mesure de sécurité robuste.

Vulnérabilités relevées :

Secrets en clair : Le secret n'est pas chiffré ni masqué au sein du binaire, ce qui rend l'analyse de chaînes (strings) ou la décompilation native très efficace.

Absence d'anti-tampering : L'application ne vérifie pas si l'environnement est rooté ou si un débogueur est attaché lors de l'exécution du code natif.
