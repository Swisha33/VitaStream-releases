# VitaStream – Downloads

Fertige Versionen von **VitaStream** für die PlayStation Vita und für Android (Handy, Tablet, Android TV).
Der Quellcode liegt nicht hier – dieses Repository enthält nur die Downloads.

| Gerät | Datei | Installation |
|---|---|---|
| PS Vita | `VitaStream.vpk` | Mit VitaShell installieren (Taste X auf der Datei) |
| Android | `VitaStream.apk` | Datei öffnen und installieren (Installation aus unbekannten Quellen erlauben) |

Die neuesten Dateien findest du unter **[Releases](../../releases/latest)**.

## Updates

Beide Apps schauen beim Start hier nach einer neueren Version:

- **Android** lädt das Update und startet die Installation.
- **PS Vita** lädt die VPK nach `ux0:data/VitaStream/update/`; installiert wird sie danach mit VitaShell.
  Von Hand: *Einstellungen → Nach Updates suchen*.

Einstellungen, Profile und Verlauf bleiben bei Updates erhalten.

## Quellen und eigene Plugins

VitaStream bringt keine Filme oder Sendungen mit. Die Quellen sind Plugins (Lua-Dateien) für frei zugängliche Angebote,
zum Beispiel Mediatheken, Pluto TV, Internet Archive, eigene M3U-Listen oder ein eigener Jellyfin-Server.

Eigene Plugins fügst du in der App hinzu: *Einstellungen → Plugins*. Füge nur Plugins aus Quellen hinzu, denen du vertraust.
