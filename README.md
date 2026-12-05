# Weißlicht

Weißer Vollbildschirm mit maximaler Helligkeit. Langer Druck beendet die App.

## APK bauen mit Android Studio
1. ZIP entpacken, in Android Studio "Open" und den Ordner `Weisslicht` wählen.
2. Gradle-Sync abwarten (lädt SDK und Plugins; fehlendes SDK 35 installieren lassen).
3. Handy mit aktiviertem USB-Debugging anschließen und auf "Run" klicken,
   oder über Build > Build APK(s) eine APK erzeugen.

## Ohne Installation: GitHub Actions
1. Neues GitHub-Repository anlegen, den *Inhalt* des Ordners hochladen
   (inklusive des versteckten Ordners `.github`).
2. Reiter "Actions" > "APK bauen" abwarten.
3. Artefakt `weisslicht-apk` herunterladen, entpacken, APK aufs Handy kopieren
   und installieren (Installation aus unbekannten Quellen erlauben).
