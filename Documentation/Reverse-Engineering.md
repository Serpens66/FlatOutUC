# Reverse Engineering: Fouc.exe und Chloes Plugins

Stand 2026-11-19. Gesammelte Ergebnisse aus Ghidra/rizin, damit andere Chats darauf aufbauen können, ohne neu zu analysieren.
Adressen gelten für `Fouc.exe` mit 4242504 Bytes (GFWL- und Steam-Version sind byte-identisch).

## Dateien im Workspace (`reverse_engineering/`)

| Pfad | Inhalt |
|---|---|
| `decompiled/Fouc.exe_stunt_classes.c` | vtables und Methoden aller Klassen mit "Stunt" im Namen (`ScoreManagerStunt`, `PlayerScoreStunt`, `NETWORK::ReplicatedStunt*`, Ergebnis-Menüs, Stunt-Kamera) |
| `decompiled/FlatOutUCCustomMP_gcp.asi_hooks.c`, `..._joingame.c` | einzelne Hook-Ziele bzw. `ChloeNet_JoinGame`/`OpenIPEntry` |
| `ghidra_projects/fouc/` | Ghidra-Projekt `fouc` (Programm `Fouc.exe`, fertig analysiert, ~120 MB) |
| `ghidra_projects/chloe_custommp/` | Ghidra-Projekt `mp` (Programm `FlatOutUCCustomMP_gcp.asi`) |
| `ghidra_scripts/` | `DumpAll.java` (alle Funktionen decompilieren), `DecompAt.java` (Funktionen an Adressen anlegen und decompilieren), `DumpVtables.java` (vtables einer Klasse nach Namensfilter + Methoden) |

Skripte auf einem fertigen Projekt ausführen (ohne neue Analyse, dauert Sekunden statt ~30 min):

```
& "D:\CDesktopLink\Unterlagen\AI Agent Tools\Start\Ghidra-Headless.cmd" `
   "reverse_engineering\ghidra_projects\fouc" fouc -process Fouc.exe -noanalysis `
   -scriptPath "reverse_engineering\ghidra_scripts" -postScript DecompAt.java out.c 004693f0 0049b1e0
# vtables: -postScript DumpVtables.java out.c <Namensfilter> <max. Einträge>
# vollständiger temporärer Export bei Bedarf: -postScript DumpAll.java .work/Fouc.exe_all.c
# Chloes MP-Plugin: Projekt "reverse_engineering\ghidra_projects\chloe_custommp" mp -process FlatOutUCCustomMP_gcp.asi
```

Die früheren vollständigen Decompiles wurden bereinigt. Für einzelne Befunde genügt `DecompAt.java` mit der Funktionsadresse. `DumpAll.java` erzeugt bei Bedarf wieder einen vollständigen Export aus dem jeweiligen Projekt.
Die referenzierten Binärdateien haben folgende SHA-256-Werte.

| Binärdatei | SHA-256 |
|---|---|
| Steam `Fouc.exe` | `FAF3DFB0F6D408963A30B8059FEDE248BD63900F4E2AEEE7B54CEC6A9D9643E9` |
| Original `FlatOutUCCustomMP_gcp.asi` 1.83 | `B0DD7F224768032681FFB1733A58E8CE6C751A0F7ABDCED49FE69D323F829AEA` |

Der zentrale Starter setzt das passende Java nur für seinen Prozess. Ghidra-Projekte nicht gleichzeitig aus zwei Prozessen öffnen.
Strukturen und viele Adressen stehen außerdem in Chloes öffentlicher Bibliothek `source/nya-common-fouc/types/*.h` (GameFlow, Player, ScoreManager, LUA …).

## Wichtige Strukturen und Adressen (Fouc.exe)

- `GameFlow*` bei `0x9298FAC`: `+0x4A4` nGameState (2 = Rennen), `+0x4B0` PreRace.nMode (5 = GM_ONLINE_MULTIPLAYER), `+0x4CC` PreRace.nLevel, `+0x514` nGameRules (2 = GR_STUNT), `+0x518` nStuntType, `+0x520` nStuntStartPosition (Startpunkt des Stunts aus `Levels[].StartPosition`), `+0xAE8` PlayerInfo[32] (je 0x50 Bytes: Name wchar[16] bei +0, Typ bei +0x2C: 1 lokal, 2 remote, 3 Zuschauer, 4 AI, 5 simuliert), `+0x2820` PlayerHost.
- `PlayerHost`: `+0x14` Vektor `Player*` (begin/end), `+0x2098C` nLevelId. `Player`: `+0x294` pCar, `+0x2C4` Spieler-ID, `+0x2C8` Typ, `+0x2CC` nStartPosition.
- `ScoreManager*` bei `0x846514`: `+0x8/+0xC` Vektor der PlayerScore-Einträge, `+0x34` aktuelle Runde (Stunts).
- EndScene-Hookpunkt `0x677448` (vtable-Slot, wie `NyaFO2Hooks::PlaceD3DHooks`), Lua-Registrierung `0x46256C` (CALL lua_pushcfunction).
- `GameFlow::InitializeAI` `0x4693F0` (siehe unten), Rennaufbau-Sprungtabelle `0x468D30` (siehe [Multiplayer-AI.md](Multiplayer-AI.md)).
- Spieler anlegen: Ein Spieler bekommt beim Erstellen `nStartPosition = GameFlow+0x520` (`FUN_00469950`).

## Stunts (Vanilla)

**InitializeAI (0x4693F0):** Bei `nGameRules` 11 (GR_TEST) und 8 (GR_BEAT_THE_BOMB) passiert nichts. Bei GR_STUNT (2) und Regel 10 bekommen die neuen PlayerInfo-Einträge Typ **5 (simuliert)** statt 4 (AI), mit AI-Namen. Bei Stunts setzt die Funktion zusätzlich PlayerInfo+0x20 = Index % 5 + 0x22.
Spieler-Objekte entstehen nur für Typ 1 (lokal), 2 (remote, braucht Vanilla-Netzwerk) und 4 (AI) (`FUN_004694f0`). **Simulierte Spieler haben kein Auto**, sie stehen nur in PlayerInfo und in der Wertung.

**ScoreManagerStunt** (vtable `0x6E3E4C`, 23 Methoden, Klasse `PlayerScoreStunt` vtable `0x6E3E0C`):
- [5] `FUN_00499a60` Init: legt PlayerScore-Einträge für alle Spieler-Objekte plus `FUN_00469730(GameFlow, 5)` simulierte Spieler an (zählt PlayerInfo-Einträge mit Typ 5). Versuche pro Spieler (`+0x3C` bzw. param_1[0xF]): 3, bei nStuntType 6: 6, bei 8/0xB/0xC: 5, bei 9: 2, bei 0xE: 4.
- [8] `FUN_00499cc0` Update pro Frame: Ablauf eines Versuchs, Wechsel zum nächsten Versuch. Ruft nach dem Versuch des lokalen Spielers vtable+0x58 auf.
- [22] `FUN_0049b1e0` (= vtable+0x58) **"alle simulierten Spieler würfeln"**: für jeden simulierten Eintrag `FUN_00497e80(score, runde)`. Diese Funktion holt mit `FUN_00412a50(nStuntType, runde, …)` (Mersenne-Twister + Stunt-Daten) eine Punktzahl und schreibt sie in den Rundendatensatz des Spielers.
- Rundendatensätze: Jeder `PlayerScoreStunt` hat pro Versuch einen Datensatz von **0x114 Bytes ab +0x38** (Datensatz r: `+0x38 + (r-1)*0x114`). Welches Feld die Punkte enthält, hängt von nStuntType ab (`FUN_00497e80`: meist Datensatz+4 als float, bei 3/9 Datensatz+0, bei 8 und 0xB mehrere Felder).
- [21] `FUN_0049b190` nächster Spieler am Zug (überspringt PlayerInfo-Typ 2), [19] `FUN_0049b140` "fertig?".
- Ergebnis-Anzeige: `IngameMenuTabSingleStuntResults` (vtable `0x6E786C`), `IngameMenuTabMultiplayerStuntResults` (`0x6E7894`), `IngameMenuTabArcadeStuntResults` (`0x6E78BC`).
- Online (Vanilla, nur über die Live-Netzwerkschicht): `NETWORK::ReplicatedStuntScore` / `ReplicatedStuntRound` / `ReplicatedStuntPlayerScore` (vtables `0x6E3DC4`, `0x6E3D80`, `0x6E3D6C`), Sonderwege in ScoreManagerStunt für PreRace.nMode 5 und 6. In Chloes Multiplayer nicht nutzbar (eigenes ENet-Netzwerk).

## Stunts in Chloes Multiplayer (Befund)

- `FlatOutUCCustomMP_gcp.asi` `0x628F94AA` (`mov [eax+0x2CC], edx` in `FUN_628f8890`, läuft jeden Frame im Rennen, wenn verbunden und mehr als 1 Spieler): `Player0.nStartPosition = (eigener Session-Slot % Anzahl Startpunkte der Strecke) + 1`. Damit startet jeder an einem eigenen Gridplatz. Bei Stunts falsch: Host Startpunkt 1 (Curling), Client 2 (High Jump).
  **Behoben in `ChloeSteamNet.asi`:** Die 6 Bytes werden zur Laufzeit durch `call` auf einen Stub ersetzt, der auf den Stunt-Leveln 47–58 den Startpunkt des Stunts schreibt, sonst Chloes Wert (Originalbytes werden vorher geprüft).
- Chloes Collection-Plugin `CareerTimeTrial::OnTick` (`source/FlatOutUCChloeCollection/careertimetrial.h`, läuft in `HookLoop` im EndScene) setzt bei `bIsTimeTrial` jeden Frame `GetPlayer(0)->nStartPosition = 1`. `bIsTimeTrial` wird von `ChloeCollection_SetIsTimeTrial(1)` (Zeitfahren im Einzelrennen) gesetzt und von `ChloeCollection_ReinitHooks` → `CareerTimeTrial::ApplyPatches(false)` zurückgesetzt (vor jedem Einzelrennen in `singleracemenu.bed`, im Haupt-/Einzelspielermenü nach einem Zeitfahren, in der Karriere). Die frühere Annahme "nie zurückgesetzt" war falsch. `ChloeSteamNet.asi` schreibt trotzdem nach dem Original-EndScene noch einmal den Stunt-Startpunkt, und die MP-Lobby ruft beim Betreten `ChloeCollection_SetCareerTimeTrial(0)` auf (setzt auch `bIsCareerTimeTrial` zurück, das in `handlingmode.h` das MP-Handling überschreiben würde).
- Im MP-Stunt gibt es pro PC **nur einen Spieler**, keine Mitspieler-Puppen (die sind bei Chloe AI-Slots, die es bei Stunts nicht gibt) und laut Test auch keine Mitspieler in der Wertung. Vermutung: keine PlayerInfo-Einträge mit Typ 5. Diagnose im Log seit 19.11.2026: "PlayerInfo[i] type … name …" und "ScoreManager entries …" beim Rennstart eines Stunts.
- Chloes `InitializeAI`-Hook (`0x628DC060`) setzt nur PreRace.nClass und springt ins Original.

## Konzept: zeitgleiche Stunts mit gemeinsamer Wertung (Schritte 1–3 umgesetzt am 19.11.2026, ungetestet)

Ziel des Nutzers: alle machen ihren Versuch gleichzeitig, danach sehen alle die Punkte aller, dann beginnt der nächste Versuch. Keine AI, Geister der Mitspieler wären nett, aber unwichtig.
Ansatz auf dem Vanilla-Einzelspieler-Stunt (simulierte Gegner) statt auf dem Vanilla-Online-Stunt (nacheinander, Live-Netzwerk):

1. **Einträge für Mitspieler:** Vor `ScoreManagerStunt` [5] (Init, vtable-Slot `0x6E3E60`) für jeden Mitspieler einen PlayerInfo-Eintrag mit Typ 5 und dessen Namen anlegen (Reihenfolge z. B. nach SteamID der Steam-Lobby-Mitglieder, auf allen PCs gleich). AI COUNT 0.
2. **Echte statt gewürfelte Punkte:** vtable-Eintrag [22] (`0x6E3EA4`, "alle simulierten würfeln") durch eigene Funktion ersetzen: für jeden Mitspieler den empfangenen 0x114-Byte-Rundendatensatz einsetzen statt `FUN_00497e80`.
3. **Eigenen Versuch senden:** Wenn [22] aufgerufen wird, ist der lokale Versuch fertig. Den Rundendatensatz des lokalen Spielers über Steam (`ChloeSteamNet`, neuer Nachrichtentyp) an alle schicken.
4. **Gemeinsam weiter:** Den Übergang zum nächsten Versuch in [8] (`FUN_0048bc10`-Aufruf nach Flag `+0x2459`) so lange blockieren, bis die Datensätze aller Mitspieler für diese Runde da sind. Fehlende Datensätze nachtragen, sobald sie eintreffen.
5. Offen: genaue Bedeutung der Felder je nStuntType (Gesamtpunkte, Sortierung), Verhalten der Ergebnis-Anzeige bei nachträglich eingetragenen Werten, Abbruch/Verlassen eines Spielers (Timeout), Geister (Positionen der Mitspieler-Autos) zunächst nicht.

### Umsetzung in `ChloeSteamNet.asi` (19.11.2026)

- vtable-Slots von `ScoreManagerStunt` werden beim Laden ersetzt (vorher geprüft: `0x6E3E60` = `0x499A60`, `0x6E3EA4` = `0x49B1E0`):
  - Init-Hook: Auf Stunt-Leveln in Chloes MP (Sockets offen, Steam-Lobby vorhanden) bekommen PlayerInfo[1..n] Typ 5, den Steam-Namen und +0x20 wie bei InitializeAI. n = übrige Lobby-Mitglieder, nach SteamID sortiert (max. 7). Weitere PlayerInfo-Einträge mit Typ 2/4/5 werden gelöscht (keine AI im MP-Stunt). Danach Original.
  - Hook für [22]: Der eigene Rundendatensatz (0x114 Bytes) geht an alle (Steam-Nachrichtentyp `T` = 0x54, Feld "Quellport" = Level, "Zielport" = Runde). Die Einträge der Mitspieler bekommen deren empfangenen Datensatz. Fehlt er noch, wird er im EndScene-Tick nachgetragen, sobald er da ist. Weitere simulierte Einträge (AI) würfeln wie im Original. In der letzten Runde wird `+0xCA8` (fertig) gesetzt wie im Original.
  - Beim Verlassen des Rennens werden alle Stunt-Daten verworfen.
- Log: "stunt: … other players added", "score entries …, simulated …, attempts …", "own record of round … sent", "record of … received", "filled in late".
- Noch nicht umgesetzt: Warten auf alle vor dem nächsten Versuch (Schritt 4). `+0xCA8` bedeutet "alle Versuche erledigt", nicht "dieser Versuch". Der Start des nächsten Versuchs muss noch gefunden werden (ScoreManagerStunt [8], Flag `+0x2459`, `+0x916`/`FUN_0049fc30`).
- Offene Risiken: Stunt-Typen 8 und 0xB schreiben bei simulierten Spielern zusätzlich globale Felder im ScoreManager (`+0x23BC + Runde*0xC`), die nicht übertragen werden. Ob die Gesamtwertung/Sortierung nachgetragene Werte übernimmt, ist ungetestet.

### Test 19.11.2026 und Korrekturen

- Log: Mitspieler-Einträge wurden angelegt (PlayerInfo[1] Typ 5 mit Steam-Namen, 2 Wertungseinträge, 3 Versuche), alle Rundendatensätze in beide Richtungen übertragen und eingetragen. Trotzdem sah jeder nur die eigenen Punkte, und der Startpunkt war weiter falsch.
- Startpunkt: Der Patch von Chloes MP-Plugin wurde übersprungen ("unexpected code"), weil die Adresse mit der ImageBase aus dem geladenen Header umgerechnet wurde. Das Plugin wird verschoben geladen und Windows trägt die tatsächliche Basis ein. Jetzt mit der Basis der Datei (`0x62840000`).
- Anzeige: Zwischen den Versuchen zeigt das Spiel `IngameMenuTabSingleStuntResults` (zeichnet nur die Versuche des lokalen Spielers, [3] `FUN_004b71c0`). `IngameMenuTabMultiplayerStuntResults` ([3] `FUN_004b7cc0`) listet alle Wertungseinträge mit PlayerInfo-Namen. Alle übrigen Methoden der beiden Klassen sind gleich. Im MP-Stunt ruft der Slot `0x6E7878` (Single [3]) jetzt die Multiplayer-Variante auf.
- Erneuter Test steht aus.

### Robustheit und Endwertung (19.11.2026, ungetestet)

- Schritt 4 (Warten auf alle vor jedem Versuch) entfällt auf Wunsch des Nutzers: Jeder spielt im eigenen Tempo, nur die Endwertung muss stimmen.
- Eigene Rundendatensätze und der Name werden während des Stunts alle 2 s erneut gesendet (`StuntTick`). `PrepareStuntPlayers` verwirft beim Start alle empfangenen Datensätze.
- `ScoreManagerStunt` [9] (`FUN_0049aee0`, Slot `0x6E3E70`) baut die Endwertung (Werte je Spieler in GameFlow+0xA68, `FUN_0048b890` sortiert). Der Hook trägt vorher nachgelieferte Datensätze ein und merkt sich, wie viele noch fehlen (offene Einträge plus nicht gespielte eigene Versuche). Wer als Letzter fertig ist, hat alle Datensätze und damit eine vollständige Endwertung.
- Gesamtpunkte je Eintrag berechnet das Spiel je nach `nStuntType` (GameFlow+0x518) unterschiedlich (`FUN_004b4c80`: Summe, Maximum oder Minimum der Versuche über `FUN_004960b0`/`FUN_00496100`/`FUN_00496370`/`FUN_00496a70`/`FUN_00497770`, Register-Aufrufkonventionen). Deshalb überträgt das Turnier keine Punktzahlen, sondern die Reihenfolge der Ergebnisliste des vollständigsten PCs.
- Rangfeld der Einträge: `PlayerScore+8` (Platz, in der MP-Ergebnistafel als Zahl ausgegeben).

### Stunt-Pose und Kamera

- Die auf High Jump geprüfte Steam-`Fouc.exe` hält die Fahrzeugposition in der Matrix ab `Car+0x1C0` und die Drehung als Quaternion ab `Car+0x280`. Nach dem Abschuss liegen elf Körperteile in der über `Car+0x3570` referenzierten Liste, je `0x180` Bytes groß. Position und Quaternion stehen darin bei `+0x30` und `+0xC0`. Der Replay-Schreiber `0x44E830` liest dieselben Werte. Die Prüfroutine liest sie nur bei aktivem Ragdoll (`Car+0x3590`).
- Der Replay-Leser `0x44F150` schreibt Posen, Geschwindigkeiten und Update-Flags in echte Physikkörper. `0x579F00` registriert diese Körper beim Aktivieren. Für ein Zuschauerabbild müssen die Renderobjekte separat erzeugt und aktualisiert werden. Die Aufzeichnung liefert die dafür benötigten Posen.
- `StuntCameraTracker` (`0x50B9F0`) verwendet Spieler und Transform aus dem Kameramanager bei `+0x54` und `+0x58`. Der frühere Kamera-Prototyp am Hauptszenen-Aufruf `0x48AC00` wurde entfernt. Die Ghosts sind Teil der normalen Spieleransicht während des eigenen Versuchs.

### Stunt-Ghosts im nativen Renderer

- Die Steam-Vorschau lädt für jeden Ghost separate Karosserie- und Rad-Meshes, auch bei gleichem Modell und Skin. Sie prüft die BGM- und die fünf Skin-Texturpfade im virtuellen Dateisystem und lädt die Meshes bei `0x5802D0`. Wie beim regulären Fahrzeug ordnet der Renderer die vier `tire_*`-Meshes den `placeholder_tire_*`-Positionen der Karosserie zu. Der Farbdurchlauf 8 des Render-Dispatchers `0x5AF910` nutzt die Shader-Parameter des lokalen Fahrzeuglacks. Die Farb-, Schadens- und Glanztextur kommen aus dem Skin des Mitspielers und werden mit den Ladeflags des regulären Fahrzeugladers über `0x5A6F00` gebunden. Die Lackmaterialien erkennen wie der Fahrzeuglader sowohl `skin1.tga` als auch `body.tga`. Der Renderer gibt die BGM-Ressourcen mit dem nativen Standalone-Destruktor `0x4895B0` frei. Skinspezifische Normalmaps sowie Lenkwinkel und Raddrehung des Mitspielers bleiben offen.
- Die separat geladenen Materialien behalten die Farb-Shader und verwenden die Rastertransparenz des nativen Distanz-Effekts (`0x43FB68`). Die Deckkraft für Autos und Fahrer beträgt bis 1,8 m Abstand 0,55 und steigt bis 5 m weich auf 0,70. Die Schattenmeshes bleiben aus dem Farbpass heraus. Bei einem kurzzeitig belegten Steam-Lock hält der Renderer die letzte gültige Darstellung bis zu 100 ms, bis er den Zustand aktualisieren kann. Der Empfänger verwirft Posen nach 300 ms ohne Aktualisierung.
- Der Texturcache registriert nachgeladene Texturen im laufenden Stunt zunächst mit Ladezustand 0 und ohne Direct3D-Textur. Das betraf gerade die Fahrzeugmodelle, die der lokale Spieler nicht fuhr. Der Ghost-Renderer lädt diese Texturen über den nativen Upload bei `0x6278A0` und prüft die GPU-Textur im Feld `DevTexture+0x4C` vor dem Zeichnen des Lacks. Der Spiel-Cache verwaltet die Texturen weiterhin.
- Der Steam-Host veröffentlicht eine Ereigniskennung beim nativen Stuntstart. Das 64-Byte-Paket für die Anfahrt enthält Event, Versuch, Fahrzeug, Skin, Sequenz, Zeit, Pose und lineare Geschwindigkeit. Nach dem Abschuss sendet dieselbe Nachrichtenart ein 364-Byte-Paket mit Fahrerwahl, Skin und elf Gelenkposen. Der Empfänger akzeptiert nur aktuelle Teilnehmer und prüft Größe, Version, Reihenfolge und plausible Gelenkposen. Er interpoliert innerhalb der jeweiligen Phase. Ghosts sind während eigener Steam-Stuntversuche standardmäßig aktiv. Beide PCs brauchen denselben Stand für die Fahrzeuganzeige in beide Richtungen.
- Chloes Renn-KI sammelt im Physik-Hook `0x628F9A40` Position (`Car+0x1F0`), Quaternion (`+0x280`), lineare (`+0x290`) und Winkelgeschwindigkeit (`+0x2A0`). Die empfangende Seite verwendet bei der Positionskorrektur in `0x628F5F40` unter anderem Geschwindigkeit und Alter der Stichprobe. Der Stunt-Ghost übernimmt die lineare Vorhersage für bis zu 80 ms jenseits der neuesten Fahrzeugpose und gleicht eintreffende Korrekturen über 100 ms aus. Der Darstellungspfad hat eine eigene kurze Sperre für die Bewegungsdaten und liest seine monotone Uhr erst unter dieser Sperre. Mesh- und Texturarbeit läuft außerhalb der Netzwerksperre.
- Die Anfahrt sendet Posen im Abstand von mindestens 25 ms, den Flug alle 50 ms. Der Empfänger hält bis zu zwölf Posen. Seine Wiedergabezeit steigt stetig und korrigiert ihre Geschwindigkeit begrenzt in Richtung eines 100-ms-Puffers. Gebündelte oder verspätete Pakete setzen die Wiedergabezeit nicht zurück. Der Übergang zur Fahrerfigur beginnt mit dem ersten gültigen Fahrerframe.
- Die Fahrerfigur lädt das zur Fahrerwahl gehörende Rig über `0x598E20` und das Spielmodell sowie den Skin über `0x57A620`. Pro Gelenk wird die inverse Bindematrix aus dem Rig mit der empfangenen Weltpose verknüpft. Der skinnbare Farbdurchlauf am Aufruf `0x4F4BE1` bekommt ausschließlich Mesh, Material und Knochenmatrizen. Damit bleibt die Figur von der lokalen Physik und Stuntwertung getrennt. Das Spiel gibt die Grafikressourcen beim Verlassen des Stunts über `0x5795E0` frei.
- Nach dem Abschuss dient das erste Gelenk als Referenz der Fahrerpose. Die Fahrzeugmatrix im Paket ist für die Figur unerheblich. Nach einem Reset der nativen Physik sendet das Spiel die letzte gültige Pose in größeren Abständen weiter, bis die Ergebnisliste des Spielers erscheint. Der Hook am Zeichenaufruf der Stunt-Ergebnisliste beendet diese Phase.
- Für die Bowling-Prüfung liefert der Stunt-ScoreManager die native Pin-Instanz mit ID `0xFE` aus seiner Objekttabelle bei `+0x1EF8`. Ihre World-Matrix beginnt bei `+0x30`, ihre Translation liegt bei `+0x60`. Die Prüfung vergleicht Translation, Ausrichtung und den lokalen Stunt-Datensatz über die Überlappung hinweg.
- Chloes Zeitfahr-Ghosts bauen auf den regulären KI-Fahrzeugen auf und ersetzen deren Steuerung. Die native Ghost-Umschaltung `0x479EB0` setzt das Flag `0x80000` am Physikkörper. `0x5C47A0` nimmt Ghost-Paare aus der normalen Kollisionsauflösung heraus, ruft bei erkannter Überlappung aber weiterhin die Kontaktfunktionen beider Körper auf. Ein regulär angemeldeter zusätzlicher Fahrer braucht außerdem eine gesonderte Behandlung im Stunt-ScoreManager. Ein vollständiges Fahrzeug als reine Renderinstanz wäre eine Alternative zu den separat geladenen Meshes, sobald seine Initialisierung ohne Physik- und Wertungsregistrierung nachgewiesen ist.

## Derby (ScoreManagerDerby)

- Zeitlimit `ScoreManager+0x38` (ms, -1 = keins). `FUN_00490c10` und `FUN_00490b60` setzen es nur bei `PreRace.Mode` 5 auf `Laps * 60000`, sonst -1 bzw. bei Frag (`nDerbyType` 3) 300000. `FUN_0048efc0` ignoriert Ereignisse nach Ablauf. `FUN_0048f860` prüft das Ende und ruft dabei `FUN_0048ef30` auf.
- `ScoreManager+0x3C`: verbleibende Autos (nur bei `nDerbyType` 2 = Wrecking gepflegt). `nDerbyType` GameFlow+0x51C: 0 keiner, 1 LMS (Survivor), 2 Wrecking, 3 Frag.
- Rennzeit: `PlayerHost.nRaceTime` (+0x2099C, ms; PlayerHost = GameFlow+0x2820 bzw. `0x715E68`).

## Copyright-Bildschirm (Chloe)

`FlatOutUCChloeCollection_gcp.asi` (`skippablecopyright.h`): `0x55B97C` = `0xEB` (immer `copyright.tga`), `JMP` an `0x55BA6F` auf eine Schleife, die bis Enter/A/Start den Ladebildschirm zeichnet (Original an dieser Stelle: `call 0x41FF10`, Bytes `E8 9C 44 EC FF`). `ChloeSteamNet.asi` stellt das Original wieder her, sobald Chloes `JMP` dort steht (Thread, da Chloes Plugin nach `ChloeSteamNet.asi` geladen wird).

### Test 2 (19.11.2026) und Korrekturen

- Stunt im MP funktioniert: richtiger Startpunkt, beide Spieler mit Punkten in der Ergebnistafel.
- Namen: PlayerInfo[0] (lokal) trägt den Profilnamen, die Mitspieler-Einträge trugen den Steam-Namen. Jetzt schickt jeder PC beim Stunt-Start und mit jedem Rundendatensatz seinen Profilnamen (PlayerInfo[0], Nachrichtentyp `N` = 0x4E, wchar[16]). Der EndScene-Tick ersetzt damit den Steam-Namen im Eintrag des Mitspielers. Bekannte Namen bleiben für die Sitzung gespeichert.
- Absturz beim Beenden (Alt+F4, "Runtime error" des Spiels, abgestürzter Thread springt in Heap-Speicher, Ausnahme 0xC000001D): ZOOMs `xlive.dll` ruft beim Beenden `SteamAPI_Shutdown`, während Chloes ENet-Thread über `ChloeSteamNet.asi` weiter `SteamNetworkingMessages` benutzt. `ChloeSteamNet.asi` hängt sich jetzt in den Import `steam_api.dll!SteamAPI_Shutdown` von `xlive.dll` und macht danach keine Steam-Aufrufe mehr (auch nicht nach `DLL_PROCESS_DETACH`). Ungetestet.

## AI-Fahrer (Profile) und Auswahl im Multiplayer

- **Vanilla:** `FUN_004698B0` legt einen AI-Spieler an. Profil = `(PlayerInfo-Index − Anzahl lokaler Spieler) mod 11 + 1` (Chloe ersetzt die 11 bei `0x4698CA` durch `NumAIProfiles` aus `Config/AIConfig.toml`). Danach `call 0x4091C0` bei `0x46991D` (AIPlayer-Konstruktor: `ecx` = Index+1, Stack: Speicher, Profil-ID, Klasse; `ebp` = PlayerInfo-Index; Profil landet im AIPlayer als `nAIId`). Die Namen vergibt `InitializeAI` mit demselben Index (Chloe: `GetAIName`, Call bei `0x469459`, Namen aus `AIConfig.toml`). Mit 3 AI fahren deshalb immer Jack Benton, Katie Jackson, Sofia Martinez.
- **Profil-Inhalt** (`game.db` `FlatOut2.Profiles.Profile[]`, z. B. `root/Data/Profile/AI1_JackBenton/Class[n]`): pro Klasse `CarNum`, `Skin`, `CharacterType`/`CharacterSkinId`, Aggressionswerte, Handicap/Catch-up, Lenk- und Bremsverhalten. Die Profil-Ordner tragen FO2-Namen (AI2_SueO'Neill …), die Anzeigenamen kommen aus `AIConfig.toml`.
- **AI CLASS** (Lobby) = `PreRace.nClass`: Bei DERBY/RACE/STREET fährt jeder Fahrer das Auto seines Profils für diese Klasse (Chloe verschiebt nur den Skin, `0x628EE5A0`). SAME AS HOST gibt allen das Auto des Hosts.
- **Umsetzung (`ChloeSteamNet.asi`, 19.11.2026):** Der Call bei `0x46991D` geht auf einen Stub. In Chloes MP bekommt der j-te echte AI-Platz (PlayerInfo-Index − lokale Spieler − übrige Steam-Lobby-Mitglieder) das j-te gewählte Profil und den Namen aus `AIConfig.toml` (in `PlayerInfo[index]`). Sonst und im Einzelspieler unverändert. Auswahl in `Savegame/ChloeCustom_AIDrivers.txt` (12 Zahlen, 0 = leer). Der Host schickt die kompakte Liste jede Sekunde und bei Änderung an alle (Steam-Nachricht `D` = 0x44). Clients verwenden die Liste des Hosts. Lua: `ChloeSteam_SetAIDriver(slot, profil)`, `ChloeSteam_GetAIDriver(slot)`, `ChloeSteam_GetAIDriverCount()`, `ChloeSteam_GetAIDriverText()`.
- **Lobby-Menü** (`make_mp_scripts.py` → `chloemultiplayer_lobby_changeoptions.bed`): Die Optionsliste scrollt nicht (Zeilen ab y=126, Beschreibung bei y=384). Statt 12 Zeilen gibt es deshalb "AI SLOT" (1–12) und "AI DRIVER" (NONE/Fahrer des Platzes), die Beschreibungszeile zeigt die ganze Liste. AI COUNT ist im Steam-Paket ausgeblendet, `ChloeNet_Host_SetNumAI` bekommt die Anzahl der belegten Plätze. Zeilenhöhe 17 + 1 statt 18 + 2. Im GFWL-Paket bleiben die neuen Zeilen versteckt.
- Annahme (im Log prüfen: "AI slot i (real AI j): profile a -> b"): Chloe belegt die ersten AI-Plätze mit den Mitspielern, danach kommen die echten AI.

## Runden, Zieleinlauf und Schaden in Chloes Multiplayer (19.11.2026)

- Rundeneinstellung: Byte `0x62D5D0DC` in `FlatOutUCCustomMP_gcp.asi` (Byte 1 = Wetter, Byte 3 = Nitro-Regeneration), gesetzt von `ChloeNet_Host_SetLapCount` (Lua-Funktion `0x62930B00`), gelesen von `ChloeNet_GetLapCount` (`0x6292F620`). `FUN_628f8890` schreibt sie vor dem Rennen als `Laps` in GameFlow.PreRace (zusammen mit Rules, Level, Class, Weather, DamageMultiplier usw.).
- Zieleinlauf bei Chloe: `FUN_628e52e0(state)`: bei Rennen `Rundeneinstellung <= state+4`. `state+4` ist der Rundenzähler des Spielers, den `FUN_628e3ef0` aus dem ScoreManager-Eintrag (`0x846514`, Einträge `+8/+0xC`, Eintrag `+4` = Spielerindex, `+0x38` bHasFinished, `+0x39` zweites Ende-Flag, `+0x44` Runden) übernimmt. Eigener Zustand: `0x62D59EA4`, Mitspieler: `0x62D59FC0 + i*0x188` (+0x84).
- `FUN_628e54c0`: zählt Spieler, die noch fahren (Car `+0x1CC8` = nIsSkinCharred ist 0 und Score-Eintrag nicht beendet). Car `+0x7AB8` = Schaden, wird mit dem Zustand übertragen. `DamageMultiplier` 0 → kein Schaden.
- Die AI des Spiels fährt nach dem Zieleinlauf immer weiter (auch im Einzelspieler). Weder Chloe noch das Spiel halten sie an.
- `ChloeSteamNet.asi` (`RaceTick`, EndScene): protokolliert pro Rennen im MP die Rundeneinstellung (PreRace, ScoreManager `+4`, Chloes Byte), je Spieler Runden/Ende-Flags, `Player.nCurrentLap` (+0x3E8) mit Split (+0x3E4), das Flag "kein Schaden" (Car `+0x7AE8`) und Schaden (Änderung ≥ 0,05, mit Hinweis "finished").
- Versuch 19.11.2026: Der Host bremste beendete AI-Autos bis zum Stillstand ab. Die AI setzt sich dann ständig auf die Strecke zurück, deshalb wieder entfernt: Die AI fährt nach dem Ziel weiter wie im Original.
- Test 19.11.2026, Level 39, 1 Runde: Alle Werte = 1 (PreRace, ScoreManager, Chloe). Die AI war nach 1 Runde fertig (Score-Runden 1, finished 1). Bei beiden Menschen blieb der Score-Rundenzähler bis zum Abbruch (78 s nach dem Start, AI-Rundenzeit ~53–60 s) auf 0. Ursache des "2 Runden" noch offen, `Player.nCurrentLap` wird jetzt mitprotokolliert.
- **Schaden an der AI durch den Client** (Test 19.11.2026): Vom Client gerammte AI bekam keinen Schaden (weder im Host- noch im Client-Log), vom Host gerammte schon. Der Client selbst bekam seinen Schaden. Grund: Die AI läuft auf dem Host, wo das Client-Auto nur eine Kopie ist (die Kollision dort erzeugt keinen Schaden). Auf dem Client sind die AI-Autos Kopien, deren Schaden vom Host kommt.
  - Schaden aus Kollisionen schreibt `FUN_00426d20` in `Fouc.exe` (Car `+0x7AB8` += Stoß × Faktoren, wenn Car `+0x7AE8` = 0, begrenzt auf `[0x6DA518]`, alter Wert in `[esp+0x28]`). Vanilla-Netz-Update des Schadens: `FUN_0043b2c0` (Byte × Faktor).
  - Umsetzung in `ChloeSteamNet.asi`: Hook bei `0x428041` (`lea edx,[esi+0x192C]`, nach dem Schreiben). Auf dem Client wird jede Zunahme bei echten AI-Autos (PlayerInfo-Index ≥ lokale Spieler + Mitspieler, auf allen PCs gleich) gesammelt und je Frame als Nachricht `G` (0x47, srcPort = Spielerindex, float) an den Host geschickt. Der Host addiert sie auf das AI-Auto (Log "damage … sent to the host" bzw. "damage … from a client"). Ungetestet, offen ist, ob der Client für die AI-Kopien überhaupt Schaden berechnet (sonst bleibt das Log leer).
- Offen: "2 Runden statt 1" (siehe oben).
