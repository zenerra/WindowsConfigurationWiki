# WindowsConfigurationWiki



## 2\. Feladat: Alapbeállítások

### 2.a Automatikus frissítés kikapcsolása

  * **GUI:** `Win + R` -\> `services.msc` -\> **Windows Update** -\> Leállítás és Letiltva.
  * **GUI 2:** `gpedit.msc` -\> Számítógép konfig -\> Felügyeleti sablonok -\> Windows összetevők -\> Windows Update -\> Automatikus frissítések konfigurálása -\> **Letiltva**.

### 2.b - 2.e Vegyes beállítások

1.  **Guest Additions:** VirtualBox menü -\> Eszközök -\> Integrációs szolgáltatások... -\> Telepítés -\> Újraindítás.
2.  **Jelszó (2.c):** `Ctrl+Alt+Del` -\> Jelszó módosítása -\> Új: `87654321`.
3.  **Visszaállítási pont (2.d):** `Win+R` -\> `sysdm.cpl` -\> Rendszervédelem fül -\> Konfigurálás (Bekapcsolás) -\> Létrehozás (Név: `Start`).
4.  **Környezeti változó (2.e):** `sysdm.cpl` -\> Speciális fül -\> Környezeti változók -\> **Rendszerváltozók** -\> Új.
      * Név: `ma`
      * [cite_start]Érték: `A mai dátum: 2023. 05.06` [cite: 25]

### 2.f Aliasok (Perzisztens)

**Fájl létrehozása:** `C:\scripts\alias.doskey`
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

## [cite_start]3. Feladat: 200 GB-os lemez (Parancssorból\!) [cite: 37]

Nyiss egy **Rendszergazdai CMD**-t, és futtasd sorban:

```cmd
diskpart
list disk
select disk 1
convert gpt

REM --- X meghajtó (backup_1) ---
create partition primary size=102400
format fs=ntfs label="backup_1" quick
assign letter=X

REM --- Y meghajtó (backup_2) ---
create partition primary
format fs=ntfs label="backup_2" quick
assign letter=Y

REM --- Zsugorítás és T meghajtó (BitLockernek) ---
shrink desired=100
create partition primary
format fs=ntfs label="Titkos" quick
assign letter=T
exit
```

**BitLocker (3.c):**
A parancssorból kilépve, a T: meghajtóra kattints jobb gombbal a Fájlkezelőben -\> **BitLocker bekapcsolása** -\> Jelszó: `12345678` -\> Helyreállítási kulcs mentése fájlba (a `MINTA_ZH` mappába).

-----

## 4-7. Feladatok: Felhasználók, Registry, Logok

Ezeket Rendszergazdai CMD-be írd, és a parancsokat mentsd a txt-be is\!

**4. [cite_start]Kepler felhasználó[cite: 43]:**

```cmd
net user Kepler /add
net localgroup "Távoli asztal felhasználói" Kepler /add
REM (Angol Windows esetén: "Remote Desktop Users")
```

**5. [cite_start]Dátum formátum (Registry)[cite: 44]:**

```cmd
reg add "HKCU\Control Panel\International" /v sShortDate /t REG_SZ /d "yyyy.MM.dd." /f
```

**6. [cite_start]Nyomtatási várólista[cite: 45]:**

```cmd
cd %USERPROFILE%\Desktop\MINTA_ZH
sc query Spooler > print.txt
```

**7. [cite_start]Eseménynapló (4634)[cite: 46]:**

  * Jelentés: *Kijelentkezés.*
  * Parancs a mentéshez:

<!-- end list -->

```cmd
wevtutil qe Security /q:"*[System[(EventID=4634)]]" /c:1 /f:text > 4634.txt
```

-----

## 8-9. [cite_start]Feladat: Ütemezett feladat scripttel [cite: 47, 48]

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

### Ütemezés bekapcsolása (`sch_enable.cmd`)

```cmd
schtasks /create /tn "PaintFeladat" /tr "%USERPROFILE%\Desktop\MINTA_ZH\paint_run.cmd" /sc minute /mo 1
```

*(Ezt futtasd le Rendszergazdaként\!)*

### [cite_start]Ütemezés kikapcsolása (`sch_disable.cmd`) [cite: 50]

```cmd
schtasks /change /tn "PaintFeladat" /disable
```

-----

## [cite_start]10. Feladat: MAC cím [cite: 51]

```cmd
getmac /v /fo list > "%USERPROFILE%\Desktop\MINTA_ZH\mac.txt"
```

-----

## [cite_start]11. Feladat: Dinamikus lemezek (Raid) [cite: 53, 54]

**Feladat:** A 3 db 100 GB-os lemezen (Disk 2, 3, 4) kell speciális köteteket létrehozni **parancssorból**.

Nyiss `diskpart`-ot:

**1. Lemezek átalakítása dinamikussá:**

```cmd
select disk 2
convert dynamic
select disk 3
convert dynamic
select disk 4
convert dynamic
```

**2. Csíkozott kötet (S:) - 3x100 MB = 300 MB:**
*(Mindhárom lemezt használja)*

```cmd
create volume stripe disk=2,3,4 size=100
assign letter=S
format fs=ntfs label="Csikozott" quick
```

**3. Tükrözött kötet (M:) - 2x100 MB = 100 MB:**
*(Két lemezt használ, adatbiztonság)*

```cmd
create volume mirror disk=2,3 size=100
assign letter=M
format fs=ntfs label="Tukrozott" quick
```

**4. Átnyúló kötet (A:) - 3x100 MB = 300 MB:**
*(Olyan kötet, ami "átfolyik" a következő lemezre)*

```cmd
create volume simple disk=2 size=100
extend disk=3 size=100
extend disk=4 size=100
assign letter=A
format fs=ntfs label="Atnyulo" quick
```
