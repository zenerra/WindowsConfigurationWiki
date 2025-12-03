Íme az átdolgozott leírás a kéréseidnek megfelelően: kivettem a 3-as és 11-es feladatokat, eltávolítottam a sorszámozást, és a 4634-es eseménynapló feladatot a grafikus felületre (GUI) írtam át.

# WindowsConfigurationWiki

**Mappa neve:** Saját név mappája (pl. `MINTA_ZH`)
**Parancsok mentése:** `oprendszerek_vizsga_cmd.txt`
**Képernyőképek:** `oprendszerek_vizsga_kepek.docx`

-----

## Alapbeállítások

### Automatikus frissítés kikapcsolása

  * **GUI:** `Win + R` -\> `services.msc` -\> **Windows Update** -\> Leállítás és Letiltva.
  * **GUI 2:** `gpedit.msc` -\> Számítógép konfig -\> Felügyeleti sablonok -\> Windows összetevők -\> Windows Update -\> Automatikus frissítések konfigurálása -\> **Letiltva**.

### Vegyes beállítások

  * [cite_start]**Guest Additions:** VirtualBox menü -\> Eszközök -\> Integrációs szolgáltatások... -\> Telepítés -\> Újraindítás[cite: 20].
  * [cite_start]**Jelszó:** `Ctrl+Alt+Del` -\> Jelszó módosítása -\> Új: `87654321`[cite: 22].
  * [cite_start]**Visszaállítási pont:** `Win+R` -\> `sysdm.cpl` -\> Rendszervédelem fül -\> Konfigurálás (Bekapcsolás) -\> Létrehozás (Név: `Start`)[cite: 23].
  * **Környezeti változó:** `sysdm.cpl` -\> Speciális fül -\> Környezeti változók -\> **Rendszerváltozók** -\> Új.
      * [cite_start]Név: `ma` [cite: 24]
      * [cite_start]Érték: `A mai dátum: 2023. 05.06` [cite: 25]

### Aliasok (Perzisztens)

[cite_start]**Fájl létrehozása:** `C:\scripts\alias.doskey` [cite: 26]
**Tartalom:**

```text
restart=shutdown /r /t 0
users=lusrmgr.msc
kv=SystemPropertiesAdvanced.exe
save=doskey /history >> c:\scripts\history.txt
```

**Aktiválás (Registry):**

  * `regedit` -\> `HKEY_CURRENT_USER\Software\Microsoft\Command Processor`
  * Új Karakterlánc (String): `AutoRun`
  * Értéke: `doskey /macrofile=c:\scripts\alias.doskey`

-----

## Felhasználók, Registry, Logok

Ezeket Rendszergazdai CMD-be írd, és a parancsokat mentsd a txt-be is\!

**Kepler felhasználó:**

```cmd
net user Kepler /add
net localgroup "Távoli asztal felhasználói" Kepler /add
REM (Angol Windows esetén: "Remote Desktop Users")
```

[cite_start][cite: 43]

**Dátum formátum (Registry):**

```cmd
reg add "HKCU\Control Panel\International" /v sShortDate /t REG_SZ /d "yyyy.MM.dd." /f
```

[cite_start][cite: 44]

**Nyomtatási várólista:**

```cmd
cd %USERPROFILE%\Desktop\MINTA_ZH
sc query Spooler > print.txt
```

[cite_start][cite: 45]

**Eseménynapló (4634) mentése (GUI módszer):**

  * [cite_start]**Jelentés:** Kijelentkezés[cite: 46].
  * **Mentés lépései:**
    1.  Start menü -\> gépeld be: `Eseménynapló` (vagy `eventvwr`).
    2.  Bal oldalon: **Windows-naplók** -\> **Biztonság**.
    3.  Jobb oldali sáv: **Aktuális napló szűrése...** -\> Az ID mezőbe írd be: `4634` -\> OK.
    4.  A listából jelölj ki **egyetlen sort**.
    5.  Jobb oldali sáv (vagy jobb klikk): **Másolás** -\> **Részletek másolása szövegként**.
    6.  Illeszd be a `4634.txt` fájlba a `MINTA_ZH` mappában.

-----

## Ütemezett feladat scripttel

### A script fájl (`paint_run.cmd`)

Helye: `Asztal > MINTA_ZH`
Tartalma (a képeid alapján):

```cmd
@echo off
chcp 1250 > NUL
cls

REM Ne felejtsük el a kódolást ANSI-ra állítani

:start
REM Dátum változók
set ev=%date:~0,4%
set ho=%date:~5,2%
set nap=%date:~8,2%

REM Idő változók (szóköz kezelése)
set ido_temp=%time: =0%
set ora=%ido_temp:~0,2%
set perc=%ido_temp:~3,2%
set masodperc=%ido_temp:~6,2%

REM Fejléc összeállítása: 2023_05_06-15_02_25
set fejlec=%ev%_%ho%_%nap%-%ora%_%perc%_%masodperc%
set log="%userprofile%\Desktop\MINTA_ZH\log.txt"

REM Paint futtatása
start mspaint
timeout 10 > NUL
taskkill /IM mspaint.exe /F > NUL

REM Logolás
echo. >> %log%
echo %fejlec% >> %log%
echo ---------------------------- >> %log%
echo Futottam! >> %log%
echo ---------------------------- >> %log%

goto KILEP

:KILEP
```

[cite_start][cite: 47, 48, 49]

### Ütemezés bekapcsolása (`sch_enable.cmd`)

```cmd
schtasks /create /tn "PaintFeladat" /tr "%USERPROFILE%\Desktop\MINTA_ZH\paint_run.cmd" /sc minute /mo 1
```

[cite_start]*(Ezt futtasd le Rendszergazdaként\!)* [cite: 47]

### Ütemezés kikapcsolása (`sch_disable.cmd`)

```cmd
schtasks /change /tn "PaintFeladat" /disable
```

[cite_start][cite: 50]

-----

## MAC cím

```cmd
getmac /v /fo list > "%USERPROFILE%\Desktop\MINTA_ZH\mac.txt"
```

[cite_start][cite: 51]
