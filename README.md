# My Day Widget – Downloads

Fertige Installer für das My-Day-Desktop-Widget. Der Code liegt im Repo `my-day-widget`;
dieses Repo enthält nur die Releases, aus denen sich die installierten Apps aktualisieren.

**Neueste Version:** [Releases → Latest](../../releases/latest)

| System | Datei |
|---|---|
| Windows | `MyDay-Setup-<version>.exe`: Installation nur für deinen Benutzer, ohne Admin-Rechte, aktualisiert sich danach selbst |
| Windows ohne Installation | `MyDay-Portable-<version>.exe`: einfach ablegen und starten, meldet neue Versionen im Widget |
| Mac mit Apple-Chip (M1–M4) | `MyDay-<version>-arm64.dmg` |
| Mac mit Intel-Prozessor | `MyDay-<version>-x64.dmg` |

## Mac

1. `.dmg` öffnen, „My Day“ in *Programme* ziehen.
2. Die App ist nicht von Apple signiert. Einmal im Terminal:
   ```bash
   xattr -cr "/Applications/My Day.app"
   ```
3. Starten. Das Widget liegt auf dem Schreibtisch, die Bedienung läuft über das Symbol in der Menüleiste.

Neue Versionen zeigt das Widget als „Update verfügbar“ an. *Laden* öffnet den Download; danach Schritte 1 und 2 wiederholen.

## Windows

Installer starten. SmartScreen warnt, weil die App nicht signiert ist: *Weitere Informationen → Trotzdem ausführen*.
Updates lädt die App selbst und installiert sie beim nächsten Neustart des Widgets.

## Releases erstellen

Nicht von Hand: Der Workflow *Desktop builds* im Code-Repo erstellt hier automatisch eine Release,
sobald dort die Version in `desktop/package.json` erhöht wird.
