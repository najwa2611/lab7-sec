# 🛡️ Laboratoire MobSF : Analyse Dynamique de DIVA Android

## 📋 Objectif du laboratoire

Comprendre et réaliser une analyse dynamique (runtime) d'une application Android vulnérable (**DIVA**) avec **MobSF (Mobile Security Framework)**.

---

## 📦 Prérequis

| Outil | Version minimale |
|-------|------------------|
| Android Studio | Dernière version |
| Docker Desktop | Dernière version |
| Git | Dernière version |
| RAM | 8 Go minimum |
| CPU | 64-bit |

---

## 🚀 Étapes d'installation

### 1. Création de l'émulateur AVD (sans Play Store)

```bash
# Ouvrir Android Studio → AVD Manager → Create Virtual Device
# Choisir : Pixel 4 XL
# Image système : API 30 - Android 11.0 (Google APIs) 
# ⚠️ NE PAS choisir "Google Play"
# Nom : Pixel_4_XL_API_30
```

### 2. Cloner MobSF

```bash
git clone https://github.com/MobSF/Mobile-Security-Framework-MobSF.git
cd Mobile-Security-Framework-MobSF
```

### 3. Configurer les variables d'environnement (Windows)

```powershell
# Ajouter au PATH (Permanent)
C:\Users\VOTRE_NOM\AppData\Local\Android\Sdk\emulator
C:\Users\VOTRE_NOM\AppData\Local\Android\Sdk\platform-tools
C:\Users\VOTRE_NOM\AppData\Local\Android\Sdk\tools
```

### 4. Démarrer l'émulateur (avec système writable)

```bash
emulator -avd Pixel_4_XL_API_30 -writable-system
```

**Vérification :**
```bash
adb devices
# Doit afficher : emulator-5554   device
```

### 5. Lancer MobSF via Docker

```bash
docker run -it --rm -p 8000:8000 -e MOBSF_ANALYZER_IDENTIFIER=emulator-5554 opensecurity/mobile-security-framework-mobsf:latest
```

### 6. Accéder à l'interface MobSF

- **URL** : http://127.0.0.1:8000
- **Identifiants** : `mobsf` / `mobsf`

---

## 📱 Téléchargement de DIVA (Application de test)

- **Lien** : https://github.com/payatu/diva-android/releases
- **Fichier** : `diva-beta.apk`

---

## 🔬 Analyse Dynamique

### Upload et analyse statique
1. Cliquer sur **Upload & Analyze**
2. Sélectionner `diva-beta.apk`
3. Attendre la fin de l'analyse statique

### Lancer l'analyse dynamique
1. Cliquer sur **Start Dynamic Analyzer**
2. MobSF va :
   - Installer DIVA sur l'émulateur
   - Démarrer Frida Server
   - Configurer le proxy HTTPS

### Explorer les challenges DIVA

| Challenge | Vulnérabilité à observer |
|-----------|--------------------------|
| 1. Insecure Logging | Logs contenant des infos sensibles |
| 2. Hardcoding Issues | Credentials en clair dans le code |
| 3. Insecure Data Storage | Fichiers créés en clair |
| 4. Input Validation | Injection possible |
| 5. Access Control | Intents non sécurisés |
| 6. Hardcoding 2 | Mot de passe en dur |

### Interface MobSF - Outils disponibles

| Onglet | Utilité |
|--------|---------|
| **Logcat Stream** | Logs Android en temps réel |
| **Network Traffic** | Trafic HTTP/HTTPS intercepté |
| **Frida** | Injection JavaScript pour hooker |
| **Exported Activity Tester** | Test des activités exposées |
| **File Monitor** | Surveillance des fichiers créés |
| **TLS/SSL Security Tester** | Test des certificats SSL |

---

## 🐛 Dépannage rapide

| Erreur | Solution |
|--------|----------|
| `emulator: command not found` | Ajouter SDK au PATH |
| `System image is not writable` | Lancer avec `-writable-system` |
| `Cannot connect to host.docker.internal:5555` | Utiliser `emulator-5554` comme identifiant |
| `API not supported` | Utiliser API 30 maximum |
| `Port 5555 already in use` | `adb kill-server` puis redémarrer |

---

## 📊 Commandes utiles (Memento)

```bash
# Lancer l'émulateur
emulator -avd NOM_AVD -writable-system

# Lister les AVD
emulator -list-avds

# Vérifier les appareils ADB
adb devices

# Redémarrer ADB
adb kill-server && adb start-server

# Activer TCP mode sur l'émulateur
adb -s emulator-5554 tcpip 5555

# Se connecter en TCP
adb connect 127.0.0.1:5555

# Forcer MobSF avec IP spécifique
docker run -it --rm -p 8000:8000 -e MOBSF_ANALYZER_IDENTIFIER=IP:5555 opensecurity/mobile-security-framework-mobsf:latest
```

---

## 🏁 Génération du rapport

1. Dans **Dynamic Analyzer** → **Generate Report**
2. Format : PDF / JSON
3. Inclut :
   - Logs capturés
   - Trafic réseau
   - Fichiers créés
   - Intents interceptés

---

## 🔗 Ressources officielles

- [MobSF Documentation](https://github.com/MobSF/docs)
- [DIVA Android](https://github.com/payatu/diva-android)
- [OWASP MASTG](https://owasp.org/www-project-mobile-security-testing-guide/)

---
