# Quantum-Releases

Installeurs publics Quantum. Page officielle : https://quantum-optimus.lovable.app/download

## Releases

- **Quantum Desktop v1.0.2** (`v1.0.2`, 2026-12-13) — version allégée Linux uniquement
  (AppImage et .deb, ~130 Mo) : Quantum Code inclus, aucune IA préinstallée,
  les modèles open source s'installent un par un depuis la page Modèles de l'app.
- **Quantum Desktop v1.0.1** (`v1.0.1`) — version complète Windows (.msi, .zip),
  macOS (Apple Silicon et Intel) et Linux (AppImage, .deb), ~1,44 à 1,83 Go,
  harness DeepSeek complet embarqué. Windows et macOS restent en 1.0.1
  en attendant une 1.0.2 pour ces plateformes.
- **Quantum Search Android 0.3.0 build 93, release signée**
  (`quantum-search-android-0.3.0-93-release`, 2026-12-17) — premier APK
  release signé avec la clé privée du projet, code minifié, non débogable.
  ⚠️ Nouvelle signature : exporter la sauvegarde QSYNC1, désinstaller
  l'ancienne version, installer celle-ci, puis restaurer la sauvegarde.
- **Quantum Search Android 0.3.0 build 68** (`quantum-search-android-0.3.0-68`) —
  ancien APK debug, remplacé par le build 93 release ci-dessus.
- **Quantum Navigateur Partagé v1.0.0** (`navigateur-partage-1.0.0`) —
  clients ordinateur (Windows, macOS, Linux) du navigateur local partagé.

Les empreintes SHA-256 de chaque release sont dans son fichier `SHA256SUMS.txt`
(l'APK Android publie la sienne dans ses notes de release).

## Avertissement — applications non signées

Les installeurs ne sont pas signés numériquement : Windows SmartScreen et
macOS Gatekeeper peuvent afficher un avertissement au premier lancement.
Vérifiez l'empreinte SHA-256 avant d'installer.
