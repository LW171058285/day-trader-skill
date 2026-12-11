# To-do: Day-Trader-Skills auf dem Rechner einrichten

Am schnellsten geht es so: Öffne auf dem Rechner Claude Code in einem beliebigen
Ordner und füge diesen Satz ein:

> Lies https://github.com/lw171058285/day-trader-skill/blob/claude/festive-pascal-imm7lq/TODO-Rechner.md und arbeite die Schritte 1–6 ab. Frag mich, bevor du etwas installierst.

Du kannst die Schritte aber auch selbst abhaken:

## 1. Voraussetzungen prüfen
- [ ] Python 3.8 oder neuer: `python3 --version` (Windows: `py --version`)
  - Fehlt Python? Mac: `brew install python` · Windows: von python.org installieren
- [ ] Claude Code ist installiert: `claude --version`
- [ ] git ist installiert: `git --version`

## 2. Skills installieren (eine der beiden Varianten)
**A, als Plugin** (in Claude Code eintippen):
```
/plugin marketplace add lw171058285/day-trader-skill
/plugin install day-trader-skill@day-trader-skill
```
Dann heißen die Befehle `/day-trader-skill:trader-scanner` usw.

**B, als einfache Ordner** (kurze Befehle wie `/trader-scanner`):
```bash
git clone https://github.com/lw171058285/day-trader-skill.git
mkdir -p ~/.claude/skills
cp -r day-trader-skill/trader-* ~/.claude/skills/
```

- [ ] Claude Code neu starten und prüfen, ob `/trader-` die 11 Skills vorschlägt

## 3. Arbeitsordner und Konfiguration anlegen
Die Skills legen ihre Dateien im Unterordner `trader/` des Ordners ab, in dem du
Claude Code startest. Nimm also immer denselben Ordner, z. B. `~/trading`.
- [ ] `mkdir -p ~/trading/trader`
- [ ] Die Regeln (Budget, max. Verlust pro Trade, Tageslimit) richtest du am
      besten mit `/trader-budget` und dem Satz „set my rules“ ein. Der Skill
      fragt jeden Wert einzeln ab und schreibt `trader/config.json`.
- [ ] Für die SEC-Daten (`/trader-news`, `/trader-analyst`) braucht
      `trader/config.json` deinen Namen und deine E-Mail:
      `"sec_user_agent": "Vorname Nachname deine@email.de"`

## 4. Optional: PDF-Leser für den Pelosi-Tracker
- [ ] Mac: `brew install poppler` · Windows: `winget install poppler` (oder ohne, dann liest der Skill weniger automatisch)

## 5. Optional: Paper-Trading mit Alpaca
- [ ] Kostenloses Paper-Konto bei Alpaca anlegen
- [ ] `/trader-broker` aufrufen und „connect Alpaca“ sagen. Der Skill führt
      durch die Einrichtung in Claude Desktop. Die API-Keys gehören in
      Umgebungsvariablen und **niemals in den Chat**.
- [ ] Die Order-Tools auf „Needs approval“ stellen

## 6. Testlauf
- [ ] `/trader-alerts`: „is the market open?“
- [ ] `/trader-scanner`: „pre-market scan“
- [ ] `/trader-news`: „any news on TSLA?“

Wenn alle drei Antworten liefern, ist alles eingerichtet.
