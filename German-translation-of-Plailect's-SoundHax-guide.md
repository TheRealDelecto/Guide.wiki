Vorwort: Die originale Anleitung wurde von [Plailect](https://github.com/Plailect) verfasst. Besucht auch [https://3ds.guide](https://3ds.guide/donations) und lasst ihm eine Spende da, falls das hier hilfreich für euch war! Denn ohne seine Grundarbeit gäbe es diese Übersetzung nicht.


**(ACHTUNG: WEDER DIE ERSTELLER DER SOFTWARE, WELCHE IN DIESER ANLEITUNG BENUTZT WIRD, NOCH DER ÜBERSETZER DER ANLEITUNG, ÜBERNIMMT HAFTUNG FÜR JEGLICHE SCHÄDEN, DIE BEI DIESER PROZEDUR ENTSTEHEN KÖNNEN. DIESE ANLEITUNG WURDE VON VIELEN ERFLOGREICH GENUTZT. TROTZDEM BENUTZT IHR DIESE ANLEITUNG AUF EIGENE GEFAHR!)**

(Anmerkung: Jeder Ordner und jede Datei, welche "so" geschrieben wurden, MÜSSEN IMMER ohne " benannt werden!)


Der Homebrew Launcher hat viele verschiedene Eintrittspunkte oder Methoden zum Starten.

SoundHax ist mit Versionen 9.0.0 bis 11.2.0 (in den Regionen EUR, JPN, KOR und USA) kompatibel.

**Was du brauchst:**
- Das [Homebrew Starter Kit](http://smealum.github.io/ninjhax2/starter.zip)
- Die neueste Version von [SoundHax](http://soundhax.com/) (für dein Gerät und deine Region)
- Die [otherapp payload](https://smealum.github.io/3ds/#otherapp) (für deine Firmware Version und deine Region)

**Anleitung:**

1.) Kopiere die Inhalte der "starter.zip" auf den Root deiner SD Karte (Root = Einfach auf der SD Karte, in *KEINEM*   Ordner)

2.) Kopiere die "SoundHax.m4a" auf den Root deiner SD Karte

3.) Kopiere die "otherapp payload" auf den Root deiner SD Karte und benenne sie zu "otherapp.bin" um

4.) Lege die SD Karte wieder in deinen 3DS ein

5.) Starte Nintendo 3DS Sound

6.) Klicke durch alle Vogeltips, danach schließe die App wie gewohnt und öffne sie erneut (Hinweis: Falls du Soundhax direkt starten würdest, würden diese Tips bei jedem Start von Nintendo 3DS Sound auftauchen.)

7.) Spiel die "SoundHax.m4a" ab

8.) Die Konsole sollte nun das Homebrew Menü laden (Hinweis: Verschieden Farben und Störungen in den Farben bei dem Start sind normal und schaden den Bildschirmen **NICHT**.)


Mit Decrypt9 (Homebrew Launcher) fortfahren.


Durch einen Fehler benötigt safehax momentan ein funktionierendes Steckmodul jeglicher Sorte (3DS Spiel, Flashcard, etc.) im Spieleslot um den Durchgang erfolgreich abschließen zu können. Als momentane provisorische Lösung können Benutzer, welche auf der Firmware Verion 9.2.0 oder niedriger sind und kein Steckmodul besitzen, die Datei Decrypt9WIP.3dsx in den Ordner "3ds" kopieren und ohne jeglichen Hax forfahren.


**Was du brauchst:**
- Die neueste Version von [Decrypt9WIP](https://github.com/d0k3/Decrypt9WIP/releases/latest/)
- Die neueste Verzweigung von [safehax+fasthax](https://gbatemp.net/attachments/safehax-fasthax-cb6a1bc-zip.73592/)

**Anleitung:**

1.) Erstelle einen Ordner genannt "files9" auf dem Root deiner SD Karte, falls dieser noch nicht existiert.

2.) Kopiert die Inhalte des "safehax+fasthax.zip" auf den Reoot der SD Karte und ersetzt dabei bereits existierende Dateien

3.) Kopiert "Decrypt9WIP.bin" aus der "Decrypt9WIP.zip" auf den Root der SD Karte und benennt "Decrypt9.WIP" um zu "arm9.bin"

4.) Legt die SD Karte wieder in den 3DS ein

5.) Öffne den Homebrew Launcher wie oben beschrieben

6.) Starte safehax

7.) Falls der Hack erfolgreich war wirst du in Decrypt9 starten


_Weiter zum 2.1.0 ctrtransfer._


Falls du bei dem Downgrade mit einem Nintendo 2DS oder New 3DS das WLan ausgeschaltet hattest, kannst du diese wieder aktivieren, indem du den Akku für ein paar Sekunden aus dem Gerät nimmst, bevor du das Gerät wieder startest.

Es kann sein, dass dein Gerät nach dem ctrtransfer installierte Spiele nicht anzeigt. Dies liegt daran, dass die Tickets, bei dem Transfer gelöscht werden. Deswegen solltest du eine Sicherheitskopie deiner Tickets machen! Diese werden am Ende der Anleitung wiederhergestellt.

Momentan ist eine funktionierende Internetverbindung vorrausgesetzt, damit man nach dem 2.1.0 ctrtransfer fortfahren kann.

Formatiere niemals einen 2DS während du auf einer Firmware bist, welche niedriger als Firmware 6.0.0 ist, um einen Brick zu verhindern! Du MUSST zuerst eine NAND Sicherheitskopie wiederherstellen oder via ctrtransfer zurück zur standartmäßigen New 3DS Firmware kommen! Dies gilt auch für jeden New 3DS.


**Übersicht der Schritte:**

In diesem Teil werden wir die [CTRNAND](https://www.3dbrew.org/wiki/Flash_Filesystem#CTR_partition) Partition deiner Konsoloe auf die Firmware 2.1.0 flashen um einen Fehler in jener Firmware auszunutzen. Durch diesen Fehler können wir die OTP extrahieren, welche einzigartig für jede Konsole ist! Diese OTP Datei wird benötigt um arm9loaderhax zu installieren und darf unter keinen Umständen mit anderen Konsolen geteilt werden!

Dies wird durch die Installation eines vorgefertigen ctrtransfer Image, welches 2.1.0 enthält, ermöglicht. Dabei werden konsolenspezifische Dateien (wie z.B. moveable.sed und SecureInfo_A) kopiert. Danach werden die Titles repariert.

OTP ist eine **Grundvoraussetzung** um arm9loaderhax zu benutzen.


**Was du brauchst:**
- Dein Gerät muss in Decrypt9 booten können
- Das 2.1.0 ctrtransfer image für dein Gerät und deine Region (Falls dein Gerät aus keiner dieser Regionen kommt, wähl   einfach irgendeine; Scrollt auf der verlinkten Seite auf den Hyperlink, der euerem System entspricht. Diese befinden sich dort [hier!](http://prntscr.com/dsfjpt))

-  +    [New 3DS or Old 3DS or 2DS 2.1.0 - EUR - ctrtransfer](torrents/2.1.0-4E_ctrtransfer_o3ds.torrent) - <code class="highlighterrouge"><a href="magnet:?xt=urn:btih:89acc9c1b488b8b38251de0ddf07975d6bd354a1&dn=2.1.0-4E%5Fctrtransfer%5Fo3ds.zip&tr=udp%3A%2F%2Ftracker.coppersurfer.tk%3A6969%2Fannounce&tr=udp%3A%2F%2Ftracker.opentrackr.org%3A1337%2Fannounce&tr=http%3A%2F%2Ftracker.opentrackr.org%3A1337%2Fannounce&tr=udp%3A%2F%2Fzer0day.ch%3A1337%2Fannounce&tr=udp%3A%2F%2Ftracker.leechers-paradise.org%3A6969%2Fannounce&tr=http%3A%2F%2Fexplodie.org%3A6969%2Fannounce&tr=udp%3A%2F%2Fexplodie.org%3A6969%2Fannounce&tr=udp%3A%2F%2F9.rarbg.com%3A2710%2Fannounce&tr=udp%3A%2F%2Fp4p.arenabg.com%3A1337%2Fannounce&tr=http%3A%2F%2Fp4p.arenabg.com%3A1337%2Fannounce&tr=udp%3A%2F%2Ftracker.aletorrenty.pl%3A2710%2Fannounce&tr=http%3A%2F%2Ftracker.aletorrenty.pl%3A2710%2Fannounce&tr=http%3A%2F%2Ftracker1.wasabii.com.tw%3A6969%2Fannounce&tr=http%3A%2F%2Ftracker.baravik.org%3A6970%2Fannounce&tr=http%3A%2F%2Ftracker.tfile.me%2Fannounce&tr=udp%3A%2F%2Ftorrent.gresille.org%3A80%2Fannounce&tr=http%3A%2F%2Ftorrent.gresille.org%2Fannounce&tr=udp%3A%2F%2Ftracker.yoshi210.com%3A6969%2Fannounce&tr=udp%3A%2F%2Ftracker.tiny-vps.com%3A6969%2Fannounce&tr=udp%3A%2F%2Ftracker.filetracker.pl%3A8089%2Fannounce"><i class="fa fa-magnet" aria-hidden="true"></i></a></code>     

   [New 3DS oder Old 3DS oder 2DS 2.1.0 - JPN - ctrtransfer](https://3ds.guide/2.1.0-ctrtransfere)

   [New 3DS oder Old 3DS oder 2DS 2.1.0 - USA - ctrtransfer](https://3ds.guide/2.1.0-ctrtransfere)


**Anleitung:**

**_Sektion 1 - Vorbereitung:_**

Du solltest für diese Schritte in Decrypt9 sein.

1.) Drücke im Hauptmenü den "Select"-Knopf um die SD Karte auszuwerfen, dann verbinde die SD Karte mit deinem Computer

2.) Kopiere die "2.1.0.bin" und .bin.sha vom ctrtransfer.zip in den "files9" Ordner auf deiner SD Karte

3.) Lege deine SD Karte wieder in deinen 3DS ein

4.) Drücke den "B"-Knopf um zum Hauptmenü von Decrypt9 zurückzukehren.


**_Sektion 2 - ctrtransfer:_**

1.) Navigiere zu "SysNAND Options", dann zu "CTRNAND Transfer", dann zu "Auto CTRNAND Transfer"

2.) Wähle das 2.1.0 ctrtransfer Image mit dem "A"-Knopf aus, wenn du dazu aufgefordert wirst

3.) Falls du noch keine NAND Sicherheitskopie gemacht hast, **sichere SysNAND zu "NANDmin.bin" ab, wenn du danach gefragt wirst**

4.) Der Transfervorgang findet nun automatisch statt. Dies kann einige Zeit in Anspruch nehmen

5.) Sobald der Transfer abgeschlossen ist, drücke den "B"-Knopf um zurückzukehren

6.) Drücke den "Select"-Knopf um die SD Karte auszuwerfen

7.) Lösche das 2.1.0 ctrtransfer Image .bin und .bin.sha Dateien aus dem "files9" Ordner auf deiner SD Karte

8.) Bereinige die Home Menu extdata, indem du zu dem folgenden Ordner auf deiner SD Karte navigierst:

    /Nintendo 3DS/(32 Zeichen ID)/(32 Zeichen ID)/extdata/00000000/
    Falls EUR Region, lösche "00000098"
    Falls JPN Region, lösche "00000082"
    Falls USA Region, lösche "0000008f"
    Falls KOR Region, lösche "000000A9"

9.) Lege die SD Karte wieder in deinen 3DS ein

10.) Drücke den "Start"-Knopf um dein Gerät neuzustarten

Der erste Start mit 2.1.0 kann bei manchen Geräten einige Zeit länger in Anspruch nehmen als üblich.
Bildschirmverfärbungen und Anzeigefehler können bei manchen Geräten auf 2.1.0 auftreten. Diese verschwinden sobald die Sicherheitskopie wieder auf das System gespielt wird.
Setze einen New 3DS auf 2.1.0 NIEMALS in den Schlafmodus. Dies WIRD zu einem IRREPERABELEM Brick führen! Dies passiert nur, wenn du das Gerät zuklappst, während es angeschaltet ist. Dies passiert NICHT, falls das Gerät abgeschaltet ist. Du solltest den Prozess ohne Verzögerung beenden um die Gefahr eines kaputten Gerätes zu vermeiden!

_Mit der arm9loaderhax-Installation fortfahren._


In dem letzten Schritt der Anleitung wird arm9loaderhax installiert und Luma3DS so aufgesetzt, damit es wenige Millisekunden im Hochfahren gestartet wird. Dies wird durch Benutzung des SafeA9LHInstaller von [AuroraWright](https://github.com/AuroraWright/) erledigt.

Dies wird [AuroraWright's Fork](https://github.com/AuroraWright/arm9loaderhax) des arm9loaderhax installieren.
Wir werden auch die Möglichkeit ausetzen, payloads mit dem arm9loaderhax zu starten. Dies gibt uns die Möglichkeit unser SysNAND aus Situationen wiederherzustellen, welche normalerweise zu einem Brick führen würden, indem wir eine Sicherheitskopie wieder einspielen.

**Du kannst kein OTP einer anderen Konsole benutzen. Falls du dies tust ist ein Brick GARANTIERT!**

**_Übersicht der Schritte_**

In dieser Sektion werden wir den Prozess durchlaufen, wofür wir die vorherigen Schritte durchgeführt haben: Wir werden nun arm9loaderhax installieren.

Dies ist fast die beste Art eines Geräteexploit weil es permanent im NAND installierbar ist und ausgeführt wird, bevor der Großteil des Betriebssystem laden kann. Dies erlaubt dem Hack nicht nur auf ALLEN Versionen zu funktionieren, wenn der Hack erstmal installiert wurde, sondern auch das Gerät vor Situationen zu schützen, welche das Gerät sonst bricken könnte.

Die Datei "arm9loaderhax.bin" ist die Datei, welche vom eigentlichen arm9loaderhax gestartet wird, sobald das NAND fertig geladen wurde. Diese Datei kann jederzeit ersetzt werden, jedoch erlaubt uns Luma3DS den Start von verschiedenen arm9 payloads, welche durch das Halten von bestimmten Knöpfen beim Start 
des Geräts geladen werden.

In diesem Fall benutzen wird AuroraWright's Luma3DS um eine gepatchte SysNAND direkt zu starten, was uns ermöglicht jede Art von EmuNAND zu umgehen. Dies erleichtert die Benutzung eines gehackten 3DS erheblich und spart viel Speicherplatz auf der SD Karte.

Sobald arm9loaderhax installiert ist und Luma3DS mit den richtigen Einstellungen konfiguriert ist, stellen wir die vorherige Sicherheitskopie wieder her.

_Während des Prozesses werden auch folgende Programme installiert:_
- FBI (installiert Spiele und Anwendungen, welche im .CIA Dateityp sind)
- Luma3DS Updater (Macht das Updaten der Custom Firmware einfach)
- Hourglass9 (Multifunktionsprogramm, welches NAND und Steckmodulfunktionen verändern kann)

**Was du brauchst:** (Die ersten drei Dateien findet ihr bei dem Link genau [hier](http://prntscr.com/dsfl0d)!)
- [aeskeydb.bin](https://3ds.guide/installing-arm9loaderhax)
- [fbi-2.4.2-injectable.zip](https://3ds.guide/installing-arm9loaderhax)
- [data_input_v3.zip](https://3ds.guide/installing-arm9loaderhax)
- Eine vorherige Version von [SafeA9LHInstaller](https://github.com/AuroraWright/SafeA9LHInstaller/releases/tag/v2.0.3) (die .7z Datei)
- Die neueste Version von [arm9loaderhax](https://github.com/AuroraWright/arm9loaderhax/releases/latest) (die .7z Datei)
- Die neueste Version von [Luma3DS](https://github.com/AuroraWright/Luma3DS/releases/latest) (die .7z Datei)
- Die neueste Version von [hblauncher_loader](https://github.com/yellows8/hblauncher_loader/releases/latest)
- Die neueste Version von [Hourglass9](https://github.com/d0k3/Hourglass9/releases/latest)
- Die neueste Version von [Luma3DS Updater](https://github.com/Hamcha/lumaupdate/releases/latest)
- Die neueste Version von [DspDump](https://github.com/Cruel/DspDump/releases/latest)
- Die neueste Version von [FBI](https://github.com/Steveice10/FBI/releases/)
- Die neueste Version von [GodMode9](https://github.com/d0k3/GodMode9/releases/latest)
- Das [Homebrew Starter Kit](http://smealum.github.io/ninjhax2/starter.zip)

**Anleitung:**
**_Sektion 1 - Vorbereitung_**

Stelle sicher, dass du eine SD Karte benutzt, die nicht beschädigt ist.
Falls du eine beschädigte SD Karte benutzt, ohne sie zu reparieren, kannst du bricken!
Falls du vermutest, dass deine SD Karte beschädigt sein kann, überprüfe deine SD Karte mit einem der folgenden Programme: H2testw (Windows), F3 (Linux) oder F3X (Mac)

1.) Falls er existiert, lege eine Sicherheitskopie des "files9" Ordner auf deinem PC oder auf einem Cloudspeicher an.

2.) Erstelle einen "cias" Ordner auf dem Root deiner SD Karte falls dieser noch nicht existiert

3.) Lösche den "a9lh" Ordner vom Root deiner SD Karte falls dieser existiert

4.) Lösche den "3ds" Ordner vom Root deiner SD Karte falls dieser existiert

5.) Kopiere den Inhalt der "starter.zip" auf den Root deiner SD Karte (Dies enthält einen neuen 3ds Ornder, welcher den letzten ersetzt)

6.) Kopiere den Inhalt der "SafeA9LHInstaller.7z" auf den Root deiner SD Karte

7.) Kopiere den Inhalt des "a9lh" Ornder aus "data_input.zip" af den Root deiner SD Karte

8.) Kopiere den Inhalt der "arm9loaderhax.7z" in den "a9lh" Ordner auf deiner SD Karte

9.) Kopiere "hblauncher_loader.cia" aus der "hblauncher_loader.zip" in den "cias" Ordner auf deiner SD Karte

10.) Kopiere "lumaupdater.cia" aus der Luma3DSUpdater.zip in den "cias" Ornder auf deiner SD Karte

11.) Kopiere "FBI.cia" aus der FBI.zip in den "cias" Ordner auf deiner SD Karte

12.) Kopiere "arm9loaderhax.bin" aus dem "Luma3DS.7z" auf den Root deiner SD Karte. Überschreibe dabei bereits existierende Dateien

13.) Erstelle den Ordner "luma" auf dem Root deiner SD Karte

14.) Erstelle den Ornder "payloads" im "luma" Ornder auf deiner SD Karte

15.) Kopiere "Hourglass9.bin" aus der "Hourglass9.zip" in den "luma -> payloads" Ornder auf deiner SD Karte und benenne "Hourglass9.bin" zu "start_Hourglass9.bin" um

16.) Kopiere "Godmode9.bin" aus der "GodMode9.zip" in den "luma -> payloads" Ordner auf deiner SD Karte und benenne "GodMode9.bin" zu "up_GodMode9.bin" um

17.) Kopiere "aeskeydb.bin" in den "files9" Ordner auf deiner SD Karte

18.) Kopiere "DspDump.3dsx" in den "3ds" Ornder auf deiner SD Karte

19.) Kopiere den Inhalt von "fbi-2.4.2-injectable.zip" in den "files9" Ordner auf deiner SD Karte

20.) Bereinige die Home Menu extdata, indem du zu dem folgenden Ordner auf deiner SD Karte navigierst:

    /Nintendo 3DS/(32 Zeichen ID)/(32 Zeichen ID)/extdata/00000000/
    Falls EUR Region, lösche "00000098"
    Falls JPN Region, lösche "00000082"
    Falls USA Region, lösche "0000008f"
    Falls KOR Region, lösche "000000A9"


**_Sektion 2 - arm9loaderhax installieren_**

1.) Lege die SD Karte in deinen 3DS ein

2.) Installiere arm9loaderhax wie folgt:
	- Du solltest auf 2.1.0 sein
	- Öffne auf dem Gerät den Webbrowser und gehe auf folgende Internetseite: http://dukesrg.github.io/2xrsa.html?arm11.bin
	- Drücke den "Select"-Knopf um eine komplette Installation durchzuführen
	- Der Installationsclient wird nun arm9loaderhax auf deinem Gerät installieren (dies passiert sehr schnell)
	- Schalte deine Konsole ab, halte den Powerknopf gedrückt falls nötig
	- Kopiere deine konsolenspezifische "OTP.bin" aus dem "a9lh" Ordner von deiner SD Karte auf deinen PC und/oder eine Cloudstorage
	- Lege deine SD Karte wieder in deinen 3DS ein

**_Sektion 3 - Luma3DS konfigurieren_**

1.) Halte den "Select"-Knopf vor und während dem Start des 3DS gedrückt, um das Luma3DS Menü zu erreichen
	- Stelle sicher, dass du den Knopf schon vor dem Start des Gerätes gedrückt hälst

2.) Benutze den "A"-Knopf und das Steuerkreuz um folgende Optionen einzuschalten:
	- "Autoboot SysNAND"
	- "use SysNAND FIRM if booting with R"
	- "Show NAND or user string in System Settings"

3.) Falls du einen New 3DS benutzt solltest du auch folgendes einschalten:
	- "New 3DS CPU" auf "Clock+L2(x)"
	- Dies wird die Bildwiederholungsrate bei vielen Spielen verbessern, kann aber zu Instabilität bei anderen führen
	- Falls manche Spiele nicht korrekt funktionieren kannst du diese Option wieder deaktivieren

4.) Drücke den "Start"-Knopf um die Einstellungen zu speichern und das Gerät neuzustarten.
	- Falls du einen schwarzen Bildschirm erhalten solltest, fahre mit der nächsten Sektion fort
	- Falls du die Fehlermeldung "Failed to mount CTRNAND" bekomme solltest, fahre mit der nächsten Sektion fort

**_Sektion 4 - Das System wiederherstellen_**

1.) Öffne Hourglass9 aus dem arm9loaderhax indem du den "Start"-Knopf beim hochfahren des Gerätes gedrückt hälst

2.) Navigiere zu "SysNAND Backup/Restore"

3.) Stelle "NANDmin.bin" wieder her.

4.) Drücken den "Start"-Knopf um das Gerät neuzustarten

5.) Falls deine Sicherheitskopie von einer Version zwischen 3.0.0 und 4.5.0 war, wird deine Konsole nicht starten bis du die benötigte Firmware manuell downloadest.
	- Lade diese [Datei](http://nus.cdn.c.shop.nintendowifi.net/ccs/download/0004013800000002/00000056) herunter und benenne sie zu "firmware.bin" um
	- Lade diese [Datei](http://nus.cdn.c.shop.nintendowifi.net/ccs/download/0004013800000002/cetk) herunter
	- Kopiere "firmware.bin" und "cetk" in den "luma" Ordner auf deiner SD Karte
	- Lösche diese beiden Dateien, nachdem du deinen 3DS aktualisiert hast

6.) Aktualisiere deinen 3DS. Dafür gehst du zu Systemeinstellungen -> Allgemeine Einstellungen -> Scrolle zu Menü 5 (nach ganz rechts) -> Drücke "System-Update"
	- Aktualisierungen während du A9LH + Luma (genau was du hast) sind sicher.
	- Die Warnung, dass du deinen New 3DS nie von 2.1.0 aus updaten sollst greift nicht mehr nachdem du dein NAND wiederhergestellt hast
	- Falls du hierbei eine Fehlermeldung bekommst, stelle deine DNS-Einstellungen auf "DNS Automatisch beziehen" ein

**_Sektion 5 - FBI einfügen_**

1.) Öffne Hourglass 9 vom arm9loaderhax, indem du den "Start"-Knopf beim Start des Gerätes gedrückt hälst

2.) Navigiere zu "SysNAND Backup/Restore", wähle dann die Option "Health&Safety Dump" um Hilfe und Sicherheitshinweise in die Datei hs.app zu dumpen (Du     kannst das Steuerkreuz benutze, um den Namen zu wechseln)

3.) Drücke den "B"-Knopf und wähle dann die Option "Health&Safety Inject"

4.) Wähle die FBI injectable.app für *deine* Region

5.) Drücke den "A"-Knopf und bestätige die Einführung

6.) Drücke den "Start"-Knopf um das Gerät neuzustarten


**_Sektion 6 - Setup abschließen_**

1.) Öffne Hilfe und Sicherheitshinweise (was jetzt FBI ist)

2.) Wähle "SD"

3.) Wähle "cias"

4.) Navigiere zu "FBI.cia" und drücke den "A"-Knopf um dies zu installieren

5.) Navigiere zu "hblauncher_loader.cia" und drücke den "A"-Knopf um dies zu installieren

6.) Navigiere zu "lumaupdater.cia" und drücke den "A"-Knopf um dies zu installieren

7.) Kehre zu "SD" zurück indem du den "B"-Knopf drückst

8.) Navigiere zu "arm9loaderhax.bin", drücke dann den "A"-Knopf und wähle die Option "Copy"

9.) Kehre zum FBI Hauptmenü mit dem "B"-Knopf zurück

10.) Wähle "CTR NAND"

11.) Wähle "current directory"

12.) Wähle die "Paste" Option, drücke den "A"-Knopf um dies zu bestätigen

13.) Verlasse FBI mit dem "Home"-Knopf

14.) Starte den Homebrew Launcher vom Home Menü aus

15.) Wähle "DSP Dump"

16.) Drücke den "Start"-Knopf when du aufgefordert wirst, das Programm zu verlassen

17.) Starte das Gerät neu und halte dabei den "Start"-Knopf gedrückt um Hourglass9 zu starten

18.) Gehe zu "SysNAND Backup/Restore", wähle dann "Health&Safety Inject"

19.) Wähle hs.app (die originale Datei, welche kein FBI enthält), drücke dann den "A"-Knopf und bestätige die Einfügung

20.) Drücke den "Select"-Knopf im Hauptmenü um die SD Karte auszuwerfen

21.) Drücke den "Start"-Knopf um dein Gerät ohne SD Karte neuzustarten
	- Das Gerät einmalig ohne SD Karte zu starten erlaubt es dir die CTRNAND basierte Luma Installation zu konfigurieren

22.) Benutze den "A"-Knopf und das Steuerkreuz um folgende Einstellung einzuschalten
	- “Show NAND or user string in System Settings”

23.) Falls du einen New 3DS benutzt solltest du auch folgendes einschalten:
	- "New 3DS CPU" auf "Clock+L2(x)"
	- Dies wird die Bildwiederholungsrate bei vielen Spielen verbessern, kann aber zu Instabilität bei anderen führen
	- Falls manche Spiele nicht korrekt funktionieren kannst du diese Option wieder deaktivieren

24.) Lege die SD Karte wieder ein und drück den "Start"-Knopf um die Optionen zu speichern und das Gerät neuzustarten!