# MacKnife – Downloads

This is the finished app. **[Download the latest version](https://github.com/VloxFive/MacKnife-Updates/releases/latest/download/MacKnife.dmg)** · [What is new](CHANGELOG.md) · [Deutsch](#deutsch)

MacKnife controls your Mac by text or voice from the menu bar. It was called Sidelight up to version 0.9. The app is in English; you can switch to German at the top of the settings.

**Requirements:** a Mac with Apple silicon (M1 or later) and macOS 26 or later.

> **Not checked by Apple.** MacKnife is signed with the developer's own certificate, not with one from Apple, and it is not notarized. macOS therefore blocks the first launch. MacKnife can read windows, click and type, so only install it if you trust the source. It is not meant for managed company Macs.

## Install

1. Download and open `MacKnife.dmg`, drag MacKnife onto “Applications” and start it there.
2. macOS blocks the first launch. If you trust the source: System Settings › Privacy & Security › at the very bottom “Open Anyway”.
3. Allow the permissions you want in the settings of MacKnife (see below).
4. Simple commands work right away. For everything else choose an AI under Settings › AI.

## Check the download

Every release from 1.2 on lists the SHA-256 checksum of `MacKnife.dmg` in its [release notes](https://github.com/VloxFive/MacKnife-Updates/releases/latest). Calculate it for your file in Terminal and compare:

```sh
shasum -a 256 ~/Downloads/MacKnife.dmg
```

If both match, your file is the one published here, complete and unchanged. It does **not** prove that the app is harmless or who made it, and since the checksum is on the same page as the file, someone with access to that page could replace both.

## Updates

- **Version 0.4.2 and older:** replace the app by hand once with the current one.
- **From version 0.5 on:** MacKnife looks for new versions about once a day, shows them and installs them when you click. You can turn the search off in the settings.

`appcast.xml` in the releases is the signed update info for the app. MacKnife rejects updates whose signature does not fit.

## Permissions

You decide about each one in System Settings › Privacy & Security and can take it back there.

| Permission | What for | Without it |
|---|---|---|
| Accessibility | Read windows, click, type, press the call button, Discord and Root | Opening apps and websites, timers, volume and questions to the AI still work |
| Microphone | Voice commands, wake word | Typing works |
| Screen Recording | Ask about a selected area (⌥S), screenshots when the AI cannot read a window | Everything else works |
| Automation | Control Notes, Messages, System Events and, in some cases, Finder | No notes, messages or Dark Mode |
| Contacts | Find the number for a name | Calls and messages work with a number or email address |
| Files and Folders | Move a file to the Trash when you ask for it | Everything else works |

macOS may also ask whether MacKnife can read your saved API key from the Keychain.

## AI providers

| Provider | State |
|---|---|
| Claude (Anthropic), your own API key | Tested in real use |
| Local AI (Qwen 3.5 9B), free, no key, 6.6 GB download | Tested in real use |
| ChatGPT, Gemini, Grok, DeepSeek, Perplexity, Muse, your own API key | Experimental: built from the documentation, not yet tested with a real key |

A chat subscription such as ChatGPT Plus normally does not include API access. The provider bills each request. Models from LM Studio or Ollama can also be chosen, but are untested.

## Privacy

- **Stays on your Mac:** speech recognition, simple commands, settings and the log. API keys are in the macOS Keychain. MacKnife has no account, no ads and no usage statistics.
- **AI requests** go to the provider you choose, and only when a request needs the AI. Depending on the task they include your request, the conversation so far, window texts, screenshots, selected areas and web searches. With Local AI they stay on your Mac.
- **DeepSeek** stores data in China. **Perplexity** passes requests on to the maker of the chosen model. With a free **Gemini** key, Google may use the content to improve its products outside the EEA, Switzerland and the UK.
- **Claude app and Claude Code:** only if you set up the plugin. The window texts and screenshots Claude asks for then go to Claude, even if Local AI is selected in MacKnife.
- **Other connections:** GitHub for the update check; huggingface.co and GitHub when you download the local AI; Apple for the speech model and, when you start it, the speed test. These servers see your IP address.
- **Log** (from 1.2 on): kind of action, app, result and duration, no commands, texts, names, numbers or web addresses. Entries are deleted after 30 days. You can show or delete it under Settings › Privacy.

MacKnife asks before risky actions it recognizes. It can be wrong about that, so keep an eye on it.

## Help

[Report a problem or idea](https://github.com/VloxFive/MacKnife-Updates/issues/new/choose) · [Report a security problem privately](SECURITY.md)

## Licenses

<!-- source -->
MacKnife: © 2026 VloxFive, [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html). [Source code](https://github.com/VloxFive/MacKnife)

<!-- /source -->
MacKnife contains [Sparkle](https://github.com/sparkle-project/Sparkle/blob/2.11.1/LICENSE) for updates (MIT-style license, with further components listed there). The local AI is downloaded only when you ask for it: [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/b13745/LICENSE) (MIT) and [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B) (Apache 2.0), in the [version converted by Unsloth](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF).

---

# Deutsch

Hier liegt die fertige App. **[Neueste Version laden](https://github.com/VloxFive/MacKnife-Updates/releases/latest/download/MacKnife.dmg)** · [Was ist neu](CHANGELOG.md)

MacKnife steuert deinen Mac per Text oder Sprache aus der Menüleiste. Bis Version 0.9 hieß es Sidelight. Die App ist auf Englisch. Auf Deutsch umstellen: Settings › Language / Sprache › App › Deutsch.

**Voraussetzung:** Mac mit Apple-Chip (M1 oder neuer) und macOS 26 oder neuer.

> **Nicht von Apple geprüft.** MacKnife ist mit einem eigenen Zertifikat des Entwicklers signiert, nicht mit einem von Apple, und nicht notarisiert. Deshalb blockiert macOS den ersten Start. MacKnife kann Fenster lesen, klicken und tippen. Installiere es also nur, wenn du der Quelle vertraust. Für verwaltete Firmen-Macs ist es nicht gedacht.

## Installieren

1. `MacKnife.dmg` laden und öffnen, MacKnife auf „Applications“ (Programme) ziehen und dort starten.
2. macOS blockiert den ersten Start. Wenn du der Quelle vertraust: Systemeinstellungen › Datenschutz & Sicherheit › ganz unten „Dennoch öffnen“.
3. In den Einstellungen von MacKnife die Berechtigungen erlauben, die du möchtest (siehe unten).
4. Einfache Befehle gehen sofort. Für alles andere unter Einstellungen › KI eine KI wählen.

## Download prüfen

Ab 1.2 steht in den [Versionsnotizen](https://github.com/VloxFive/MacKnife-Updates/releases/latest) jeder Version die SHA-256-Prüfsumme von `MacKnife.dmg`. Berechne sie im Terminal für deine Datei und vergleiche:

```sh
shasum -a 256 ~/Downloads/MacKnife.dmg
```

Stimmen beide überein, ist deine Datei die hier veröffentlichte, vollständig und unverändert. Das beweist **nicht**, dass die App harmlos ist oder von wem sie stammt. Und weil die Prüfsumme auf derselben Seite steht wie die Datei, könnte jemand mit Zugriff auf diese Seite beides austauschen.

## Updates

- **Version 0.4.2 und älter:** die App einmal von Hand durch die aktuelle ersetzen.
- **Ab Version 0.5:** MacKnife sucht etwa einmal am Tag nach neuen Versionen, zeigt sie an und installiert sie nach deinem Klick. Die Suche lässt sich in den Einstellungen abschalten.

`appcast.xml` in den Releases ist die signierte Update-Info für die App. Passt die Signatur eines Updates nicht, lehnt MacKnife es ab.

## Berechtigungen

Über jede entscheidest du in Systemeinstellungen › Datenschutz & Sicherheit und kannst sie dort wieder entziehen.

| Berechtigung | Wofür | Ohne sie |
|---|---|---|
| Bedienungshilfen | Fenster lesen, klicken, tippen, den Anrufen-Knopf drücken, Discord und Root | Apps und Webseiten öffnen, Timer, Lautstärke und Fragen an die KI gehen weiter |
| Mikrofon | Sprachbefehle, Aufwachwort | Tippen geht |
| Bildschirmaufnahme | Zu einem Ausschnitt fragen (⌥S), Screenshots, wenn die KI ein Fenster nicht lesen kann | Alles andere geht |
| Automation | Notizen, Nachrichten, System Events und in manchen Fällen den Finder steuern | Keine Notizen, keine Nachrichten, kein Dark Mode |
| Kontakte | Die Nummer zu einem Namen finden | Anrufe und Nachrichten gehen mit Nummer oder E-Mail-Adresse |
| Dateien & Ordner | Eine Datei in den Papierkorb legen, wenn du es verlangst | Alles andere geht |

Außerdem fragt macOS eventuell, ob MacKnife deinen gespeicherten API-Key aus dem Schlüsselbund lesen darf.

## KI-Anbieter

| Anbieter | Stand |
|---|---|
| Claude (Anthropic), eigener API-Key | Im echten Einsatz getestet |
| Lokale KI (Qwen 3.5 9B), kostenlos, ohne Key, 6,6 GB Download | Im echten Einsatz getestet |
| ChatGPT, Gemini, Grok, DeepSeek, Perplexity, Muse, eigener API-Key | Experimentell: nach der Dokumentation gebaut, noch nicht mit einem echten Key getestet |

Ein Chat-Abo wie ChatGPT Plus enthält normalerweise keinen API-Zugang. Der Anbieter rechnet jeden Auftrag ab. Modelle aus LM Studio oder Ollama lassen sich auch wählen, sind aber ungetestet.

## Datenschutz

- **Bleibt auf deinem Mac:** Spracherkennung, einfache Befehle, Einstellungen und das Protokoll. API-Keys liegen im Schlüsselbund von macOS. MacKnife hat kein Konto, keine Werbung und keine Nutzungsstatistik.
- **KI-Aufträge** gehen an den Anbieter, den du wählst, und nur, wenn ein Auftrag die KI braucht. Je nach Aufgabe enthalten sie deinen Auftrag, das bisherige Gespräch, Fenstertexte, Screenshots, Ausschnitte und Websuchen. Mit der lokalen KI bleiben sie auf deinem Mac.
- **DeepSeek** speichert Daten in China. **Perplexity** gibt Aufträge an den Hersteller des gewählten Modells weiter. Mit einem kostenlosen **Gemini**-Key darf Google die Inhalte außerhalb von EWR, Schweiz und Großbritannien zur Verbesserung seiner Produkte nutzen.
- **Claude-App und Claude Code:** nur, wenn du das Plugin einrichtest. Die Fenstertexte und Screenshots, die Claude anfordert, gehen dann an Claude, auch wenn in MacKnife die lokale KI gewählt ist.
- **Andere Verbindungen:** GitHub für die Suche nach Updates; huggingface.co und GitHub, wenn du die lokale KI lädst; Apple für das Sprachmodell und, wenn du ihn startest, den Speedtest. Diese Server sehen deine IP-Adresse.
- **Protokoll** (ab 1.2): Art der Aktion, App, Ergebnis und Dauer, keine Befehle, Texte, Namen, Nummern oder Webadressen. Einträge werden nach 30 Tagen gelöscht. Anzeigen und löschen kannst du es unter Einstellungen › Datenschutz.

Vor riskanten Aktionen, die es erkennt, fragt MacKnife nach. Dabei kann es sich irren, behalte es also im Auge.

## Hilfe

[Problem oder Idee melden](https://github.com/VloxFive/MacKnife-Updates/issues/new/choose) · [Sicherheitslücke vertraulich melden](SECURITY.md)

## Lizenzen

<!-- source -->
MacKnife: © 2026 VloxFive, [GNU General Public License, Version 3](https://www.gnu.org/licenses/gpl-3.0.html). [Quellcode](https://github.com/VloxFive/MacKnife)

<!-- /source -->
MacKnife enthält [Sparkle](https://github.com/sparkle-project/Sparkle/blob/2.11.1/LICENSE) für Updates (Lizenz nach Art der MIT-Lizenz, dort stehen auch weitere Bestandteile). Die lokale KI wird nur geladen, wenn du es willst: [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/b13745/LICENSE) (MIT) und [Qwen 3.5 9B](https://huggingface.co/Qwen/Qwen3.5-9B) (Apache 2.0), in der [von Unsloth umgewandelten Fassung](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF).
