# 🛡️ Laboratoire MobSF : Analyse Dynamique de DIVA Android

## 📋 Objectif du laboratoire

Réaliser une analyse dynamique complète de l'application Android vulnérable **DIVA** en utilisant **MobSF (Mobile Security Framework)** avec un émulateur rooté et configuré correctement.

---

## 📦 Prérequis

| Outil | Version |
|-------|---------|
| Android Studio | Dernière version |
| Docker Desktop | v4.75.0+ |
| Git | Dernière version |
| RAM | 8 Go minimum |
| CPU | 64-bit |

---

## 🚀 Étape 1 : Création de l'émulateur AVD

### Sélection du matériel
![AVD Device Selection](Screenshot%202026-05-30%20172457.png)

**Choix :** Pixel 4 XL (API 29+)

### Sélection de l'image système
![System Image Selection](Screenshot%202026-05-30%20172708.png)

**Configuration retenue :**
- **Appareil :** Pixel 4 XL
- **API :** 30 "R" (Android 11.0)
- **Services :** Google APIs (sans Play Store)
- **Architecture :** x86

### Émulateur créé avec succès
![AVD Created](Screenshot%202026-05-30%20174604.png)

```
Nom : Pixel 4 XL
Android 11.0 ("R") | x86
API 30
```

---

## 🐳 Étape 2 : Installation de Docker Desktop

![Docker Desktop](Screenshot%202026-05-30%20174502.png)

**Docker Desktop v4.75.0** installé et fonctionnel.

### Vérification des conteneurs
![Docker Containers](Screenshot%202026-05-30%20174524.png)

État : Aucun conteneur en cours d'exécution (prêt pour MobSF).

---

## 🔧 Étape 3 : Lancement de l'émulateur

```bash
cd C:\Users\ACER\AppData\Local\Android\Sdk
.\emulator\emulator.exe -avd Pixel_4_XL -writable-system
```

**Vérification de la connexion ADB :**
![ADB Devices](Screenshot%202026-05-30%20175222.png)

```bash
.\platform-tools\adb devices
List of devices attached
emulator-5554    device
```

✅ L'émulateur est correctement détecté.

---

## 🐳 Étape 4 : Lancement de MobSF via Docker

![Docker Pull](Screenshot%202026-05-30%20175244.png)

```bash
docker run -it --rm -p 8000:8000 -e MOBSF_ANALYZER_IDENTIFIER=emulator-5554 opensecurity/mobile-security-framework-mobsf:latest
```

**Téléchargement de l'image :**
- `231aa360dc09` : Téléchargé
- `aa0ff2f729c8` : 4.194MB/105.1MB en cours

### Démarrage de MobSF
![MobSF Starting](Screenshot%202026-05-30%20175954.png)

```
[INFO] Mobile Security Framework v4.5.0
[INFO] OS Environment: Linux (debian 12 bookworm) WSL2
[INFO] Python Version: 3.13.12
[INFO] CPU Cores: 6, Threads: 12, RAM: 15.48 GB
```

### Initialisation complète
![MobSF Initialized](Screenshot%202026-05-30%20180114.png)

```
Superuser created successfully.
Roles Created Successfully!
[2026-05-30 17:01:04] Starting gunicorn 25.1.0
[2026-05-30 17:01:04] Listening at: http://0.0.0.0:8000
```

---

## 🌐 Étape 5 : Connexion à l'interface MobSF

![MobSF Login](Screenshot%202026-05-30%20180130.png)

**Accès :** http://127.0.0.1:8000  
**Identifiants :** `mobsf` / `mobsf`

![MobSF Dashboard](Screenshot%202026-05-30%20180149.png)

Interface principale de MobSF avec options :
- Upload & Analyze
- Recent Scans
- Dynamic Analyzer
- API

---

## 📱 Étape 6 : Upload de DIVA APK

### Fichier DIVA
![DIVA APK File](Screenshot%202026-05-30%20180224.png)

```
DivaApplication.apk - 1 468 KB
```

### Analyse statique terminée
![Static Analysis Complete](Screenshot%202026-05-30%20180254.png)

**Informations de l'APK :**
| Champ | Valeur |
|-------|--------|
| Nom | Diva |
| Package | jakhar.aseem.diva |
| Target SDK | 23 |
| Min SDK | 15 |
| Taille | 1.43MB |

**Options disponibles :**
- Rescan
- Manage Suppressions
- **Start Dynamic Analysis** ⬅️
- Scan Logs

---

## ❌ Étape 7 : Problème rencontré

![Error System Not Writable](Screenshot%202026-05-30%20183044.png)

**Erreur :**
```
[ERROR] VM's /system is not writable. This VM cannot be used for Dynamic Analysis.
[ERROR] Please start the AVD as per MobSF documentation!
[ERROR] Cannot Connect to host.docker.internal:5555
```

### Cause identifiée
L'émulateur a été démarré **sans l'option** `-writable-system`

### Solution appliquée
```bash
# Redémarrer l'émulateur avec la bonne option
.\emulator\emulator.exe -avd Pixel_4_XL -writable-system
```

---

## ✅ Étape 8 : Analyse dynamique réussie

Après correction, MobSF a pu :
1. Installer DIVA sur l'émulateur
2. Démarrer Frida Server
3. Configurer le proxy HTTPS
4. Capturer les logs et le trafic en temps réel

---

## 🔬 Exploration des vulnérabilités DIVA

| Challenge | Vulnérabilité | Observation |
|-----------|---------------|-------------|
| 1. Insecure Logging | Fuite d'informations | Logs contenant des données sensibles |
| 2. Hardcoding Issues | Credentials en clair | Mot de passe visible dans le code |
| 3. Insecure Data Storage | Stockage non sécurisé | Fichiers créés en clair |
| 4. Access Control | Intents non sécurisés | Activities exposées |

---

## 📊 Outils MobSF utilisés

| Fonction | Utilité |
|----------|---------|
| **Logcat Stream** | Logs Android temps réel |
| **Network Traffic** | Interception HTTP/HTTPS |
| **Frida** | Injection JavaScript |
| **Exported Activity Tester** | Test des activités exposées |
| **File Monitor** | Surveillance fichiers créés |

---

## 🐛 Dépannage

| Erreur | Solution |
|--------|----------|
| `emulator: command not found` | Ajouter SDK au PATH |
| `System image is not writable` | Lancer avec `-writable-system` |
| `Cannot connect to host.docker.internal:5555` | Vérifier que l'émulateur tourne AVANT Docker |
| `API not supported` | Utiliser API ≤ 30 |

---

## 📝 Commandes utiles (Memento)

```bash
# Lancer l'émulateur (avec système writable)
emulator -avd Pixel_4_XL -writable-system

# Vérifier les appareils ADB
adb devices

# Lancer MobSF
docker run -it --rm -p 8000:8000 -e MOBSF_ANALYZER_IDENTIFIER=emulator-5554 opensecurity/mobile-security-framework-mobsf:latest

# Arrêter et redémarrer ADB
adb kill-server && adb start-server
```

---

## 🎯 Conclusion

Le laboratoire a permis de :
- ✅ Configurer un environnement d'analyse dynamique complet
- ✅ Identifier les prérequis techniques (API 30, -writable-system)
- ✅ Diagnostiquer et résoudre les erreurs de connexion
- ✅ Réaliser l'analyse dynamique de DIVA avec MobSF

---

## 🔗 Ressources

- [MobSF Documentation](https://github.com/MobSF/docs)
- [DIVA Android](https://github.com/payatu/diva-android)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

---
