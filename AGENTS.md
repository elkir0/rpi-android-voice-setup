# rpi-android-voice-setup

Application Android (Java, sans bibliothèque externe) et compagnon ADB en Bash qui guident le réglage d'un micro
USB, de Voice Match et de « Hey Google » sur Raspberry Pi 4 et 5. Les correctifs système (APEX, politique audio)
vivent dans les dépôts `rpi4-android-usb-wakeword-fix` et `rpi5-android-usb-wakeword-fix`.

Le README et la CI visent un dépôt public GitHub (`elkir0`), l'origine git d'ici est Forgejo : aucun nom de machine,
adresse, chemin personnel ni numéro de série dans les fichiers. Les exemples utilisent `IP:PORT`.

## Commandes

```sh
tests/test-companion.sh                                     # garde-fous du compagnon, avec un faux adb, sans appareil
./gradlew :app:assembleDebug :app:lintDebug --no-daemon     # Java 17 ; l'application n'a pas de tests unitaires
VERSION=0.1.0-test1 scripts/build-release.sh                # tests, build, puis APK + compagnon + ZIP dans dist/
```

`scripts/build-release.sh` efface `DIST_DIR` avant d'écrire : ne pas le pointer vers un dossier existant.

## Pièges

- Les empreintes SHA-256 des APEX et de la politique audio sont en double : `DeviceDiagnostics.java` et
  `tools/rpi-voice-setup` (`sha_state`, `policy_state`), plus `tests/fake-adb`. Elles viennent des dépôts de
  correctifs et changent ensemble.
- `tests/fake-adb` reconnaît les commandes ADB par leur texte et répond vide, sans erreur, à celles qu'il ne connaît
  pas. Modifier une commande dans le compagnon oblige à modifier le faux adb. Les tests cherchent aussi des messages
  français exacts dans la sortie.
- Le compagnon est distribué seul dans la release : hors `install`, il ne doit dépendre d'aucun fichier du dépôt.
- Les commandes du compagnon sont recopiées dans `VoiceMatchActivity.java`, `README.md` et `docs/`.
- La version est à changer à plusieurs endroits : `app/build.gradle` (`versionCode`, `versionName`), `VERSION` du
  script de release, `RELEASE-NOTES.md` et les noms de fichiers dans `docs/`.
- L'APK publiée est la variante debug, signée par la clé de développement de la machine qui compile : une APK
  compilée ailleurs ne s'installe pas par-dessus.

## Interdits

- Sur un appareil réel, toujours passer `--serial` : sans lui, le compagnon prend le seul appareil ADB connecté, qui
  peut être un téléphone. Seul `doctor` ne change rien.
- Ne pas affaiblir les garde-fous de `prepare-enrollment` : un seul processus isolé `u0_i*` du paquet Google contenant
  `gsa.hot`, confirmation `OUI`, puis PID revérifié. Pas de `pkill`, pas d'arrêt forcé de l'application Google, ne pas
  tuer `:interactor`. `--yes` saute la confirmation ; il sert aux tests.
- L'application ne flashe rien et n'écrit pas dans `/vendor` : l'installation passe par TWRP, qui garde le retour
  arrière possible. Ne jamais proposer un APEX d'un autre modèle ou d'une build dont l'empreinte est inconnue.
- Aucun audio enregistré ; ni audio ni compte Google dans le rapport partageable.
- La validation sur Pi 4 et Pi 5 réels n'est pas faite : ne pas présenter « Hey Google » comme acquis, ni la release
  comme stable, avant la séquence complète de `docs/VALIDATION-FR.md`.

## Où lire

- Parcours utilisateur et enrôlement : `docs/UTILISATION-FR.md`
- État des validations : `docs/VALIDATION-FR.md` ; suite prévue : `docs/ROADMAP.md`
