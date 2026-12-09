# Git & Bash Cheat Sheet

Persönliche Befehlsreferenz für das Arbeiten mit Git, GitHub und der Bash-Konsole.

---

## Git-Befehle

### `git clone <url>`
* **Erklärung:** Lädt ein bestehendes Remote-Repository von GitHub einmalig als vollständige lokale Kopie (inklusive Historie) auf den eigenen PC herunter.
* **Beispiel:**
  ```bash
  git clone [https://github.com/KD260271/wobbly-soapbox.git](https://github.com/KD260271/wobbly-soapbox.git)
  ```

### `git status`
* **Erklärung:** Zeigt den aktuellen Zustand des Arbeitsverzeichnisses und der Staging Area an (welche Dateien neu/untracked, geändert, gestagt oder bereits mit GitHub synchronisiert sind).
* **Beispiel:**
  ```bash
  git status
  ```

### `git add <datei>` / `git add .`
* **Erklärung:** Fügt neue oder geänderte Dateien zur Staging Area hinzu und merkt sie damit für den nächsten Commit vor. Mit `.` werden alle Änderungen im aktuellen Ordner vorgemerkt.
* **Beispiel:**
  ```bash
  git add README.md
  git add .
  ```

### `git commit -m "<nachricht>"`
* **Erklärung:** Speichert alle aktuell in der Staging Area vorgemerkten Änderungen dauerhaft als neuen Versionsstand (Snapshot) im lokalen Repository – versehen mit einer beschreibenden Commit-Nachricht.
* **Beispiel:**
  ```bash
  git commit -m "Update project overview README and add Git/Bash cheat sheet"
  ```

### `git log`
* **Erklärung:** Listet die bisherige Commit-Historie des Repositories chronologisch auf (mit Commit-Hash, Autor, Datum und Commit-Nachricht). Mit `--oneline` wird jeder Commit kompakt in einer Zeile dargestellt.
* **Beispiel:**
  ```bash
  git log
  git log --oneline
  ```

### `git push`
* **Erklärung:** Überträgt die lokal erstellten Commits auf das verknüpfte Remote-Repository auf GitHub, sodass der Online-Stand aktualisiert wird.
* **Beispiel:**
  ```bash
  git push
  ```

### `git pull`
* **Erklärung:** Holt neue Änderungen und Commits vom Remote-Repository auf GitHub ab und führt sie mit dem lokalen Branch zusammen.
* **Beispiel:**
  ```bash
  git pull
  git pull --rebase origin main
  ```

---

## Häufige Bash-Befehle

### `pwd` *(print working directory)*
* **Erklärung:** Gibt den vollständigen Pfad des Ordners aus, in dem man sich gerade befindet.
* **Beispiel:**
  ```bash
  pwd
  ```

### `cd <pfad>` *(change directory)*
* **Erklärung:** Wechselt in ein anderes Verzeichnis. `cd ..` springt eine Ordnerebene nach oben, `cd ~` führt ins eigene Benutzerverzeichnis.
* **Beispiel:**
  ```bash
  cd ~/projects/wobbly-soapbox
  cd ..
  ```

### `ls` / `ll` *(list)*
* **Erklärung:** Listet Dateien und Unterordner im aktuellen Verzeichnis auf. `ls -la` zeigt zusätzlich versteckte Dateien (wie `.git`) und Details an; `ll` ist in vielen Bash-Umgebungen ein praktischer Alias für eine detaillierte Listenansicht (`ls -l`).
* **Beispiel:**
  ```bash
  ls
  ls -la
  ll
  ```

### `mkdir <ordnername>` *(make directory)*
* **Erklärung:** Erstellt einen neuen Ordner im aktuellen Verzeichnis. Mit `-p` werden fehlende übergeordnete Ordner gleich mit angelegt und es erscheint kein Fehler, falls der Ordner schon existiert.
* **Beispiel:**
  ```bash
  mkdir misc-docs
  mkdir -p pitch-deck/img
  ```

### `touch <dateiname>`
* **Erklärung:** Erstellt eine neue, leere Datei oder aktualisiert den Zeitstempel einer bereits bestehenden Datei.
* **Beispiel:**
  ```bash
  touch pitch-deck/pitch-deck.md
  ```

### `cat <dateiname>` *(concatenate)*
* **Erklärung:** Gibt den gesamten Inhalt einer Textdatei direkt im Terminal aus.
* **Beispiel:**
  ```bash
  cat README.md
  ```

### `cp <quelle> <ziel>` *(copy)*
* **Erklärung:** Kopiert eine Datei (oder mit `-r` einen gesamten Ordner) an einen neuen Ort oder unter einem neuen Namen.
* **Beispiel:**
  ```bash
  cp README.md README-backup.md
  ```

### `mv <quelle> <ziel>` *(move)*
* **Erklärung:** Verschiebt eine Datei bzw. einen Ordner oder benennt sie/ihn um.
* **Beispiel:**
  ```bash
  mv README-backup.md misc-docs/README-backup.md
  ```

### `rm <dateiname>` *(remove)*
* **Erklärung:** Löscht eine Datei endgültig (ohne Papierkorb). Mit `-r` lassen sich auch Ordner inklusive Inhalt löschen.
* **Beispiel:**
  ```bash
  rm misc-docs/README-backup.md
  ```

### `clear`
* **Erklärung:** Räumt das Terminalfenster optisch auf, indem die bisherigen Ausgaben nach oben gescrollt werden (Alternativ: `Strg + L`).
* **Beispiel:**
  ```bash
  clear
  ```
