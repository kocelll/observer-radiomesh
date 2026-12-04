# Observer RadioMesh

Aplikacja na Androida, która zamienia companion MeshCore w obserwatora sieci: pokazuje na mapie trasy odebranych pakietów, sąsiadów wybranego urządzenia (Połączenia), historię wiadomości i – opcjonalnie – wysyła dane do analizatorów przez MQTT.

👉 **Pliki do pobrania: zakładka [Releases](../../releases)** – najnowsze wydanie jest na górze, pliki w sekcji Assets.

- **Observer-RadioMesh-….apk** – zainstaluj na Androidzie 8 lub nowszym (zezwól na instalację z tego źródła). Nową wersję instaluj na starej – dane i ustawienia zostają.
- **Observer RadioMesh map.….zip** – to samo APK plus instrukcja, szybki start i licencje.

Potrzebujesz companion MeshCore ze zwykłym firmware (BLE). Oficjalna aplikacja MeshCore nadal służy do rozmów.

Aplikacja sama sprawdza, czy jest nowa wersja, i pobiera ją jednym przyciskiem.

**Instrukcja krok po kroku:**
https://radiomesh.pl/meshcore/observer-radiomesh-map-lab-szybki-start-krok-po-kroku/

Opis zmian jest przy każdym wydaniu.

Język aplikacji: polski, English lub Deutsch – Ustawienia i narzędzia → Wygląd i pomoc → Wygląd → „Język · Language · Sprache”.

## Jak powstaje

- Kod piszę z pomocą AI (Claude). Nie ukrywam tego.
- O tym, co wchodzi do wydania, decyduję sam. Pomysły biorą się ze zgłoszeń i z tego, czego mi brakuje przy obserwowaniu sieci.
- Każdą wersję przed wydaniem instaluję i sprawdzam na telefonie z prawdziwym radiem MeshCore (ESP32 i nRF).
- Przed każdym wydaniem przechodzą testy automatyczne: dekodowanie pakietów, MQTT, kopia zapasowa, mapa połączeń.
- Observer tylko słucha. Czyta pakiety, które odebrało Twoje radio, i niczego nie nadaje do sieci.
- Jak czegoś nie sprawdziłem na sprzęcie, piszę to w opisie wydania.
- To projekt hobbystyczny, nie oficjalna aplikacja MeshCore. Błędy zgłaszajcie w [Issues](../../issues).

## English

Android app that turns a MeshCore companion radio into a network observer: it shows the routes of received packets on a map, the neighbours of a selected device (Connections), message history and – optionally – sends data to analysers over MQTT.

👉 **Downloads: the [Releases](../../releases) tab** – the newest release is at the top, files are under Assets.

- **Observer-RadioMesh-….apk** – install on Android 8 or newer (allow installs from this source). Install a new version over the old one – your data and settings stay.
- **Observer RadioMesh map.….zip** – the same APK plus the guide, quick start and licences (English guide in the EN folder, German in DE).

You need a MeshCore companion with the standard firmware (BLE). The official MeshCore app is still used for chatting.

The app checks for new versions by itself and downloads them with one button.

Language: on first start the app asks for a language (Polish, English or German). You can change it later in Settings and tools → Appearance and help → Appearance.

### How it's made

- I write the code with help from AI (Claude). I don't hide it.
- I decide what goes into a release. Ideas come from your reports and from what I miss when watching the mesh.
- Every version is installed and checked on a phone with a real MeshCore radio (ESP32 and nRF) before release.
- Automated tests run before each release: packet decoding, MQTT, backup, connection map.
- Observer only listens. It reads packets your radio received and never transmits to the mesh.
- If something wasn't tested on hardware, the release notes say so.
- This is a hobby project, not an official MeshCore app. Please report bugs in [Issues](../../issues).

## O autorze / About the author

kocel💣 — [radiomesh.pl](https://radiomesh.pl)
