# Git Stats Collector - Documentazione Completa

[English](README.md) · **Italiano**

Sistema completo per analizzare e visualizzare statistiche Git, disponibile in due versioni: **singolo repository** e **multi-repository**.

![Report singolo repository](docs/images/single-repo-report-it.png)

*Report di un singolo repository. Generato da un repository sintetico (autori fittizi). I grafici sono disponibili in italiano e in inglese (vedi [Lingua dei grafici](#lingua-dei-grafici)).*

![Report multi-repository](docs/images/multi-repo-report-it.png)

*Report multi-repository, stessi dati sintetici suddivisi in tre progetti.*

## Indice

- [📦 Installazione](#-installazione) · [🚀 Guida Rapida](#-guida-rapida)
- [Componenti](#componenti)
- [📊 Versione Singolo Repository](#-versione-singolo-repository) · [🌐 Repository Remoti](#-repository-remoti-analizzare-un-url-git)
- [🗂️ Versione Multi-Repository](#-versione-multi-repository) · [Esempi Pratici Multi-Repository](#esempi-pratici-multi-repository)
- [🔄 Confronto tra le Due Versioni](#-confronto-tra-le-due-versioni)
- [📋 Casi d'Uso Combinati](#-casi-duso-combinati) · [🎨 Interpretazione dei Grafici](#-interpretazione-dei-grafici)
- [🚨 Troubleshooting](#-troubleshooting) · [💡 Tips & Best Practices](#-tips--best-practices)
- [🔧 Personalizzazione](#-personalizzazione) · [📈 Metriche Calcolate](#-metriche-calcolate) · [🎯 Interpretazione dei Dati](#-interpretazione-dei-dati)
- [❓ FAQ](#-faq) · [🚀 Comandi Semplificati (gitstats/gitstats-multi)](#-comandi-semplificati-gitstats--gitstats-multi)
- [🧩 Estensione VS Code](#-estensione-vs-code)

---

## 📦 Installazione

Ci sono tre modi di usare il progetto, indipendenti tra loro: scegli quello che ti serve.

- **Estensione VS Code.** Scarica `git-activity-reports-<versione>.vsix` dalla
  [pagina Release](https://github.com/minnogit/git-activity-reports/releases) e installalo da VS Code (Estensioni → menu "…" → "Install from
  VSIX...") oppure con `code --install-extension git-activity-reports-<versione>.vsix`. Gli script
  sono già dentro il `.vsix`: non servono né il `.deb` né un clone. Servono comunque i
  [requisiti](#2-requisiti) (Git, Bash con GNU `date`, Python 3 con `pandas` e `matplotlib`).
  Uso: [Estensione VS Code](#-estensione-vs-code).
- **Riga di comando su Debian/Ubuntu.** Scarica `git-activity-reports_<versione>_all.deb` dalla stessa
  [pagina Release](https://github.com/minnogit/git-activity-reports/releases) e installalo con `sudo apt install ./git-activity-reports_<versione>_all.deb`:
  mette gli script in `/usr/local/bin`, con i comandi `gitstats`/`gitstats-multi`, e installa le
  dipendenze Python. Poi vai direttamente alla [Guida Rapida](#-guida-rapida).
- **Riga di comando da un clone** (altre distribuzioni, macOS, o per modificare gli script): segui i
  passi qui sotto.

L'estensione non è pubblicata sul Marketplace di VS Code: non funziona su Windows nativo, quindi si
distribuisce solo dalla pagina Release. Un `.vsix` installato a mano non si aggiorna da solo.

### 1. Scarica il progetto

```bash
git clone https://github.com/minnogit/git-activity-reports.git ~/git-activity-reports
cd ~/git-activity-reports
chmod +x *.sh *.py
```

### 2. Requisiti

**Script Bash:**

- Bash 4.0+
- Git installato e configurato
- Accesso ai repository da analizzare
- `date` command con supporto `-d` (GNU coreutils)

**Script Python** (una delle tre opzioni):

```bash
sudo apt update
sudo apt install python3 python3-pip python3-pandas python3-matplotlib git
```

```bash
pip install pandas matplotlib numpy
```

```bash
python3 -m venv git-activity-env
source git-activity-env/bin/activate
pip install pandas matplotlib
```

### 3. Rendi gli script richiamabili da qualsiasi cartella (consigliato)

Gli script vanno eseguiti **nella cartella del repository che vuoi analizzare** (es. `cd ~/progetti/backend`),
non nella cartella dove li hai scaricati al passo 1 — per questo è comodo aggiungerli al `PATH` invece
di scrivere ogni volta il percorso completo:

```bash
echo 'export PATH="$HOME/git-activity-reports:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Da qui in avanti, da qualsiasi cartella:

```bash
cd ~/progetti/backend
git_stats_collector.sh 2025-11-01 2025-11-30 json | python3 plot_git.py
```

**Senza questo passaggio**, dovrai invocare gli script con il loro percorso completo, es.
`~/git-activity-reports/git_stats_collector.sh ...` (oppure `cd ~/git-activity-reports` e usare `./`,
ma solo se stai analizzando quella stessa cartella).

> ⚠️ **Se hai già installato una versione precedente in `/usr/local/bin`** (a mano o via
> pacchetto `.deb`), quelle sono **copie**: il `PATH` le trova prima del repository, quindi
> continuerai a eseguire il codice vecchio anche dopo un `git pull`. Verifica con
> `command -v plot_git.py` e aggiorna tutti i file insieme — collector e plotter devono
> essere della stessa versione, perché il JSON è un contratto tra loro:
>
> ```bash
> cd ~/git-activity-reports
> sudo install -m 755 git_stats_collector.sh git_multiproject_stats_collector.sh \
>   plot_git.py plot_multiproject.py /usr/local/bin/
> sudo install -m 755 gitstat.sh /usr/local/bin/gitstats
> sudo install -m 755 gitstat-multi.sh /usr/local/bin/gitstats-multi
> ```

### 4. (Opzionale) Comandi ancora più brevi: `gitstats` / `gitstats-multi`

Un ulteriore passo, descritto in [🚀 Comandi Semplificati](#-comandi-semplificati-gitstats--gitstats-multi)
più sotto, installa `gitstats`/`gitstats-multi`: un solo comando al posto della pipe collector + plot
(`gitstats 2025-11-01 2025-11-30` invece di `git_stats_collector.sh 2025-11-01 2025-11-30 json | python3 plot_git.py`).
Sono i comandi usati negli esempi della Guida Rapida qui sotto.

---

## 🚀 Guida Rapida

### Quale comando uso?

| Voglio... | Comando |
| --- | --- |
| Il dettaglio **giorno per giorno** di UN repository, su poche settimane/un mese (sono già dentro la sua cartella) | `git_stats_collector.sh` |
| Il **totale aggregato** di uno o più repository su un periodo lungo (mesi/trimestri) | `git_multiproject_stats_collector.sh` |
| **Confrontare più repository** tra loro (portfolio, team, microservizi) | `git_multiproject_stats_collector.sh` |
| Analizzare un repository che **non ho ancora clonato in locale** (solo l'URL) | entrambi accettano un URL Git — vedi [Repository Remoti](#-repository-remoti-analizzare-un-url-git) |

> Il grafico giornaliero di `git_stats_collector.sh` perde leggibilità su periodi lunghi (una barra per
> giorno) — dettagli e alternative nella sezione [Versione Singolo Repository](#-versione-singolo-repository).

### I comandi che userai più spesso

I comandi qui sotto (`gitstats`, `gitstats-multi`) sono i wrapper installati con il passo 4 di
[📦 Installazione](#-installazione) — se non li hai ancora installati, o hai fatto solo il passo 3
(script nel `PATH`), usa la variante "senza wrapper" più sotto.

**Con `gitstats`/`gitstats-multi` installati:**

```bash
# 1. Report giornaliero di un repository (eseguito dentro la sua cartella), con grafico
cd ~/progetti/backend
gitstats 2025-11-01 2025-11-30
# -> genera git_stats.png

# 2. Stesso report, filtrato per un autore (nome oppure email)
gitstats 2025-11-01 2025-11-30 "Mario Rossi"
gitstats 2025-11-01 2025-11-30 mario.rossi@example.com

# 3. Confronto tra più repository (locali e/o remoti), con grafico
gitstats-multi 2025-11-01 2025-11-30 ~/progetti/repoA ~/progetti/repoB
# -> genera git_activity_multi_project_report_<inizio>_<fine>.png (es. ..._2025-11-01_2025-11-30.png)

# 4. Stesso confronto, leggendo l'elenco progetti da file invece che da riga di comando
gitstats-multi --file project_list.txt 2025-11-01 2025-11-30

# 5. Solo il lavoro di una persona su tutti i progetti (nome oppure email)
gitstats-multi --author mario.rossi@example.com --file project_list.txt 2025-11-01 2025-11-30
```

**Senza wrapper** (solo script nel `PATH`, passo 3 di Installazione — fa la stessa cosa "a mano",
utile anche per il formato `text` o per salvare il JSON intermedio, non esposti dai wrapper):

```bash
cd ~/progetti/backend
git_stats_collector.sh 2025-11-01 2025-11-30 json | python3 plot_git.py
git_multiproject_stats_collector.sh 2025-11-01 2025-11-30 ~/progetti/repoA ~/progetti/repoB \
  | python3 plot_multiproject.py
```

### Parametri in breve

| | `git_stats_collector.sh` | `git_multiproject_stats_collector.sh` |
| --- | --- | --- |
| Sintassi | `[opzioni] <INIZIO> <FINE> [formato] [autore]` | `[opzioni] <INIZIO> <FINE> [percorsi...]` |
| Dove va eseguito | Dentro la cartella del repo (oppure con `--repo`) | Da qualsiasi cartella |
| `INIZIO` / `FINE` | `YYYY-MM-DD`, obbligatorie | `YYYY-MM-DD`, obbligatorie (anche via `--start`/`--end`) |
| 3° argomento posizionale | `text` (default) o `json` | — (percorso/URL repository) |
| 4° argomento posizionale | nome o email dell'autore (opzionale, filtra) | — |
| Filtro per autore | 4° argomento posizionale | `--author <nome\|email>` |
| Elenco repository | non applicabile (un solo repo per esecuzione) | percorsi/URL in coda al comando, oppure `--file lista.txt` |
| Aggiornamento da remoto | solo con `--fetch` | solo con `--fetch` |
| Repository via URL | `--repo <url>` | passa l'URL come percorso (posizionale o riga di `--file`) |
| Formato output | `text` o `json` su stdout | sempre `json` su stdout |
| Grafico (in pipe) | `python3 plot_git.py` → report a 4-6 pannelli | `python3 plot_multiproject.py` → report a 6 pannelli |

Dettagli completi di ogni opzione più sotto: [Versione Singolo Repository](#-versione-singolo-repository), [Versione Multi-Repository](#-versione-multi-repository).

---

## Componenti

### Versione Singolo Repository

- **`git_stats_collector.sh`** - Analizza un repository alla volta con dettaglio giornaliero
- **`plot_git.py`** - Genera un report a 4 pannelli base (giorni attivi, commit nel tempo, churn nel tempo, tabella riepilogo) più due opzionali

### Versione Multi-Repository

- **`git_multiproject_stats_collector.sh`** - Analizza più repository contemporaneamente
- **`plot_multiproject.py`** - Genera un report a 6 pannelli comparativi tra progetti (giorni attivi, commit e churn per progetto/autore, distribuzione commit e churn, tabella riepilogo)

Il raggruppamento degli autori tramite `git-activity-aliases.json` è gestito dai **collector**
(non dai plotter), perché va applicato ai dati grezzi prima di ogni aggregazione.

---

## 📊 Versione Singolo Repository

### Panoramica

Analizza un singolo repository Git con dettaglio **giornaliero**, ideale per:

- Report personali di attività
- Analisi sprint su un progetto specifico
- Monitoraggio giornaliero del team su un repository

**⚠️ Limite del grafico su intervalli lunghi:** `plot_git.py` disegna una barra per ogni giorno del
periodo. Su un intervallo di poche settimane il grafico è leggibile; su diversi mesi (es. un semestre)
le barre diventano troppo strette/numerose e il grafico perde di leggibilità. Per periodi lunghi:

- restringi l'intervallo a poche settimane/un mese per volta, oppure
- usa `git_multiproject_stats_collector.sh` (aggregato, non giornaliero — vedi sezione dedicata più sotto)
  se ti interessa solo il totale del periodo e non il dettaglio giorno per giorno, oppure
- dividi il periodo lungo in più chiamate (una per settimana/mese) e genera un grafico per ciascuna,
  come nell'esempio ["Analisi Mensile Multi-Livello"](#analisi-mensile-multi-livello).

### Sintassi

```bash
./git_stats_collector.sh <DATA_INIZIO> <DATA_FINE> [formato] [autore]
```

**Nota:** I collector (`git_stats_collector.sh` e `git_multiproject_stats_collector.sh`) supportano il raggruppamento degli autori attraverso un file opzionale `git-activity-aliases.json`. Questo file permette di raggruppare diversi nomi di autori Git sotto un unico nome comune, utile quando lo stesso sviluppatore ha contribuito con nomi diversi. Esempio:

```json
{
  "Mario Rossi": "Mario R.",
  "Rossi M.": "Mario R.",
  "mario.rossi@example.com": "Mario R.",
  "Giulia Verdi": "Giulia V."
}
```

Il file di configurazione può essere posizionato in diverse posizioni e verrà cercato in questo ordine:

1. Nella directory corrente (`./git-activity-aliases.json`)
2. Nella directory di configurazione XDG specifica per l'applicazione (`~/.config/git-activity-reports/git-activity-aliases.json`)
3. Nella directory di configurazione XDG generica (`~/.config/git-activity-git-activity-aliases.json`)
4. **Accanto agli script** (`<cartella-degli-script>/git-activity-aliases.json`) — utile perché il
   collector si esegue *dentro il repository da analizzare*, dove `.` è un'altra cartella: un file
   messo accanto agli script vale così per tutti i repository
5. Nella directory di sistema (`/etc/git-activity-reports/git-activity-aliases.json`)

Se nessun file di configurazione esiste, lo script continuerà a funzionare normalmente senza raggruppare gli autori.

**Identità per email e `.mailmap`.** Una chiave che contiene `@` è un'**email** (confronto senza distinguere maiuscole) e ha la precedenza su un alias per nome. Serve quando la stessa persona compare con nomi diversi ma la stessa email, o con più email. Non c'è un'unione automatica «stessa email = stessa persona»: email condivise, indirizzi `noreply` e bot unirebbero persone diverse, quindi l'unione è sempre esplicita. Nome ed email dei commit sono letti con `%aN`/`%aE`, che rispettano un eventuale `.mailmap` del repository: se ne hai uno, git lo applica già prima degli alias.

## 🌐 Repository Remoti (analizzare un URL Git)

Sia `git_stats_collector.sh` (via `--repo <url>`) sia `git_multiproject_stats_collector.sh` (come
percorso posizionale o riga di `--file`) accettano, al posto di un path locale, un URL Git qualsiasi
(`https://...`, `git://...`, `ssh://...` o la forma scp `git@host:org/repo.git`).

**Come funziona:**

1. Al primo utilizzo, il repository viene **clonato** in una cartella visibile (non nascosta) sotto
   `$GIT_ACTIVITY_REPOS_DIR` (default: `~/repos`), usando come nome cartella l'ultimo segmento dell'URL
   (senza `.git`).
2. Alle esecuzioni successive, se la cartella corrisponde già a quell'URL (stesso `remote origin`), viene
   **riusata** senza clonare di nuovo — l'aggiornamento (`git fetch`) resta opt-in con `--fetch`, come per
   i repository locali.
3. Poiché la cartella è visibile e normale (non un bare clone nascosto), può coincidere con un repository
   su cui stai già lavorando: se ci clonavi già a mano quel progetto in `~/repos/nome-progetto`, lo script
   lo riconosce e lo riusa (a patto che l'`origin` combaci con l'URL richiesto).

**Esempi:**

```bash
# Singolo repository remoto
./git_stats_collector.sh --repo https://github.com/org/repo.git 2025-11-01 2025-11-30 json | python3 plot_git.py

# Multi-repository: mix di URL e path locali
./git_multiproject_stats_collector.sh 2025-11-01 2025-11-30 \
  https://github.com/org/backend.git ~/progetti/frontend git@github.com:org/mobile.git \
  | python3 plot_multiproject.py

# Cartella di clonazione personalizzata
GIT_ACTIVITY_REPOS_DIR=/data/git-mirrors ./git_multiproject_stats_collector.sh --file progetti.txt 2025-11-01 2025-11-30
```

**Collisioni di nome cartella:** se due URL diversi produrrebbero lo stesso nome di cartella (es. due
repository chiamati entrambi `backend` su host diversi), lo script si **ferma con un errore** invece di
sovrascrivere/confondere i due repository. Per risolvere, assegna un nome di cartella dedicato a uno dei
due URL tramite un file di mapping opzionale (obbligatorio solo in caso di collisione):

`~/.config/git-activity-reports/git-activity-repos-map.json`

```json
{
  "https://github.com/org-a/backend.git": "backend-org-a",
  "https://gitlab.com/org-b/backend.git": "backend-org-b"
}
```

Le chiavi devono combaciare esattamente con l'URL passato sulla riga di comando/nel file `--file`.

### Parametri

| Posizione | Parametro     | Obbligatorio | Descrizione                     | Default |
| --------- | ------------- | ------------ | ------------------------------- | ------- |
| 1         | `DATA_INIZIO` | ✓            | Data inizio (YYYY-MM-DD)        | -       |
| 2         | `DATA_FINE`   | ✓            | Data fine (YYYY-MM-DD)          | -       |
| 3         | `formato`     | ✗            | Formato output: `text` o `json` | `text`  |
| 4         | `autore`      | ✗            | Filtra per autore, **match esatto**: nome oppure email (se contiene `@`; con l'email include le identità unite dagli alias). Con un filtro l'ownership non viene calcolata | tutti   |

### Opzioni Disponibili

| Opzione      | Argomento     | Descrizione                                                                                                                     |
| ------------ | ------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `--fetch`    | -             | Abilita l'aggiornamento del repository con git fetch                                                                            |
| `--repo`     | `<path\|url>` | Analizza questo repository invece della cartella corrente (vedi [Repository Remoti](#-repository-remoti-analizzare-un-url-git)) |
| `--no-ownership` | -         | Salta il calcolo dell'ownership (git blame per file, solo formato `json`) — vedi [Interpretazione dei Grafici](#-interpretazione-dei-grafici) |
| `-h, --help` | -             | Mostra l'help                                                                                                                   |

### Esempi - Singolo Repository

#### 1. Report testuale per tutti gli autori (modalità totale)

```bash
cd ~/progetti/backend
./git_stats_collector.sh 2025-11-01 2025-11-30
```

**Output:**

```txt
Generazione report dal 2025-11-01 al 2025-11-30...

## Report: TOTALE
---------------------------------------------------------------------------------------
Giorno     Data            Commit     Righe Tot.       Aggiunte         Rimosse
---------------------------------------------------------------------------------------
Lun        2025-11-04          3            450            280            170
Mar        2025-11-05          5            892            650            242
Mer        2025-11-06          2            156            100             56
---------------------------------------------------------------------------------------
TOTALE:                       10           1498           1030            468
```

#### 2. Report testuale per autore specifico

```bash
./git_stats_collector.sh 2025-11-01 2025-11-30 text "Mario Rossi"
```

#### 3. JSON per visualizzazione grafica (tutti gli autori)

```bash
./git_stats_collector.sh 2025-11-01 2025-11-30 json | python3 plot_git.py
```

**Genera:** `git_stats.png` con grafico stacked bar giornaliero

#### 4. JSON per singolo autore

```bash
./git_stats_collector.sh 2025-11-01 2025-11-30 json "Laura Bianchi"
```

**Output JSON:**

```json
[
  {
    "author": "Laura Bianchi",
    "total_commits": 15,
    "daily_data": [
      {"day": "Monday", "date": "2025-11-04", "commits": 3, "lines": 450, "added": 280, "deleted": 170},
      {"day": "Tuesday", "date": "2025-11-05", "commits": 5, "lines": 892, "added": 650, "deleted": 242}
    ]
  }
]
```

#### 5. Salvataggio dati per analisi successive

```bash
# Genera e salva JSON
./git_stats_collector.sh 2025-11-01 2025-11-30 json > novembre.json

# Visualizza in seguito
cat novembre.json | python3 plot_git.py

# Oppure ispeziona i dati
cat novembre.json | jq '.[] | {author, total_commits}'
```

#### 6. Con aggiornamento esplicito del repository

```bash
# Esegue git fetch prima dell'analisi
./git_stats_collector.sh --fetch 2025-11-01 2025-11-30 json | python3 plot_git.py

# Con formato testuale
./git_stats_collector.sh --fetch 2025-11-01 2025-11-30 text "Mario Rossi"
```

---

## 🗂️ Versione Multi-Repository

### Panoramica

Analizza più repository contemporaneamente con statistiche **per progetto e autore** (con dettaglio
giornaliero), ideale per:

- Confronto attività tra progetti diversi
- Report di team distribuiti su più repository
- Analisi portfolio completo

**Note importanti:**

- I merge commits sono esclusi dalle statistiche
- **Nessun file è escluso dal churn** (node_modules, lock file, codice generato compresi) — vedi
  [Perché non escludiamo codice generato/vendorizzato](#perché-non-escludiamo-codice-generatovendorizzato-e-prima-lo-facevamo)
- Le righe totali sono calcolate come: aggiunte + eliminate

### Sintassi Completa

```bash
./git_multiproject_stats_collector.sh [OPZIONI] <DATA_INIZIO> <DATA_FINE> [percorsi...]
```

### Opzioni Disponibili

| Opzione      | Argomento | Descrizione                                            |
| ------------ | --------- | ------------------------------------------------------ |
| `--file`     | `<file>`  | Legge i percorsi dei repository da file (uno per riga) |
| `--start`    | `<data>`  | Data di inizio periodo (formato: YYYY-MM-DD)           |
| `--end`      | `<data>`  | Data di fine periodo (formato: YYYY-MM-DD)             |
| `--fetch`    | -         | Abilita l'aggiornamento dei repository con git fetch   |
| `--author`   | `<nome\|email>` | Solo il lavoro di una persona, match esatto: nome visualizzato oppure email (se contiene `@`; con l'email include le identità unite dagli alias) |
| `-h, --help` | -         | Mostra l'help                                          |

**Nota:** ogni percorso (posizionale o riga di `--file`) può essere anche un URL Git, non solo un path
locale — vedi [Repository Remoti](#-repository-remoti-analizzare-un-url-git).

---

## Esempi Pratici Multi-Repository

### 1. Analisi di repository specifici

```bash
./git_multiproject_stats_collector.sh 2025-11-01 2025-11-30 ~/progetti/repoA ~/progetti/repoB
```

**Risultato:** Analizza `repoA` e `repoB` per tutto novembre 2025.

---

### 2. Repository da file di configurazione

**Crea il file `progetti.txt`:**

```txt
~/progetti/backend
~/progetti/frontend
/var/www/api-service
# Questo è un commento - verrà ignorato
~/workspace/mobile-app
```

**Esegui lo script:**

```bash
./git_multiproject_stats_collector.sh --file progetti.txt 2025-11-01 2025-11-30
```

---

### 3. Date come opzioni (ordine flessibile)

```bash
# Date specificate con flag
./git_multiproject_stats_collector.sh --start 2025-11-01 --end 2025-11-30 ~/repo1 ~/repo2

# Mixando file e date con flag
./git_multiproject_stats_collector.sh --file progetti.txt --start 2025-11-01 --end 2025-11-30
```

---

### 4. Pipeline completa con visualizzazione

```bash
# Genera JSON e crea grafici
./git_multiproject_stats_collector.sh 2025-11-01 2025-11-30 ~/repo1 ~/repo2 | python3 plot_multiproject.py
```

### 5. Con aggiornamento esplicito dei repository

```bash
# Esegue git fetch prima dell'analisi
./git_multiproject_stats_collector.sh --fetch --file progetti.txt 2025-11-01 2025-11-30

# Oppure con repository specifici
./git_multiproject_stats_collector.sh --fetch 2025-11-01 2025-11-30 ~/repo1 ~/repo2
```

**Output:** File `git_activity_multi_project_report_<inizio>_<fine>.png` con 6 pannelli.

---

### 5. Salvataggio intermedio dei dati

```bash
# Salva JSON per analisi successive
./git_multiproject_stats_collector.sh --file progetti.txt 2025-11-01 2025-11-30 > dati_novembre.json

# Usa i dati salvati
cat dati_novembre.json | python3 plot_multiproject.py
```

---

## 🔄 Confronto tra le Due Versioni

| Caratteristica       | Singolo Repository               | Multi-Repository                     |
| -------------------- | -------------------------------- | ------------------------------------ |
| **Granularità**      | Giornaliera                      | Aggregata per progetto               |
| **Scope**            | Un repository alla volta         | Multipli contemporaneamente          |
| **Formato output**   | text/json                        | json (solo)                          |
| **Filtro autore**    | Sì, via parametro                | No (mostra tutti)                    |
| **Grafici generati** | 1 (stacked bar)                  | 3 (bar, donut, ranking)              |
| **Uso tipico**       | Sprint review, analisi personale | Portfolio review, confronto progetti |
| **Esecuzione**       | Nella cartella del repo          | Da qualsiasi posizione               |

### Quando Usare Quale Versione?

**Usa Singolo Repository se:**

- Vuoi vedere l'attività **giorno per giorno**
- Ti interessa un **progetto specifico**
- Vuoi report testuali leggibili
- Necessiti filtrare per autore specifico

**Usa Multi-Repository se:**

- Devi confrontare **più progetti**
- Ti interessa la **distribuzione del lavoro** tra repository
- Vuoi una **visione d'insieme** del team
- Lavori su un ecosistema di microservizi

---

## 📋 Casi d'Uso Combinati

### Sprint Retrospective Completa

```bash
# 1. Overview generale su tutti i progetti del team
./git_multiproject_stats_collector.sh --file team-repos.txt 2025-11-15 2025-11-30 \
  | python3 plot_multiproject.py
  
# 2. Dettaglio giornaliero sul progetto principale
cd ~/progetti/backend
./git_stats_collector.sh 2025-11-15 2025-11-30 json | python3 plot_git.py

# 3. Report testuale per uno sviluppatore specifico
./git_stats_collector.sh 2025-11-15 2025-11-30 text "Mario Rossi"
```

### Analisi Mensile Multi-Livello

```bash
# Novembre: vista generale
./git_multiproject_stats_collector.sh 2025-11-01 2025-11-30 \
  ~/backend ~/frontend ~/mobile > novembre_overview.json

# Dettaglio settimanale su frontend
cd ~/frontend
./git_stats_collector.sh 2025-11-01 2025-07 json > week1.json
./git_stats_collector.sh 2025-11-08 2025-11-14 json > week2.json
./git_stats_collector.sh 2025-11-15 2025-11-21 json > week3.json
./git_stats_collector.sh 2025-11-22 2025-11-30 json > week4.json

# Visualizza settimana per settimana
for week in week*.json; do
  echo "Analisi $week"
  cat $week | python3 plot_git.py
  mv git_stats.png "${week%.json}_chart.png"
done
```

### Confronto Performance Q3 vs Q4

```bash
# Q3: Multi-repo
./git_multiproject_stats_collector.sh --file all-repos.txt 2025-07-01 2025-09-30 \
  | python3 plot_multiproject.py
mv git_activity_multi_project_report_*.png q3_portfolio.png

# Q4: Multi-repo
./git_multiproject_stats_collector.sh --file all-repos.txt 2025-10-01 2025-12-31 \
  | python3 plot_multiproject.py
mv git_activity_multi_project_report_*.png q4_portfolio.png

# Dettaglio Q4 su progetto strategico
cd ~/progetti/strategic-project
./git_stats_collector.sh 2025-10-01 2025-12-31 json | python3 plot_git.py
mv git_stats.png q4_strategic_daily.png
```

---

## 🎨 Interpretazione dei Grafici

Entrambi i report affiancano le stesse metriche di attività invece di un punteggio
unico, più una tabella con i valori esatti (vedi [Metriche Calcolate](#-metriche-calcolate)
sul perché). Il report singolo repository ha una base di 4 pannelli più due opzionali;
quello multi-repository ne ha sempre 6.

### Lingua dei grafici

Le scritte nei grafici (titoli, assi, tabella, legenda) sono disponibili in **inglese** e in
**italiano**. I plotter scelgono la lingua in quest'ordine:

1. l'opzione `--lang en` / `--lang it` di `plot_git.py` / `plot_multiproject.py`;
2. la variabile d'ambiente `GIT_ACTIVITY_LANG` (`en` o `it`);
3. il locale di sistema (`LC_ALL`, `LC_MESSAGES`, `LANG`): un valore che inizia con `it` dà l'italiano;
4. altrimenti l'inglese.

```bash
./git_stats_collector.sh 2025-11-01 2025-11-30 json | python3 plot_git.py --lang en
GIT_ACTIVITY_LANG=it gitstats 2025-11-01 2025-11-30
```

I messaggi stampati sul terminale restano in italiano. L'estensione VS Code passa la lingua
dell'interfaccia di VS Code.

### Report Singolo Repository (`git_stats.png`)

I pannelli sono ordinati per quanto sono attendibili, non per quanto sono
impressionanti — churn è per ultimo, non per primo (vedi
[Metriche Calcolate](#-metriche-calcolate) sul perché). Il report **non valuta le
persone**: nessun punteggio, nessun totale per autore, autori in ordine alfabetico. Per
vedere il lavoro di una persona si filtra per autore al collector.

| Pannello | Cosa mostra |
|---|---|
| 1. Presenza per autore | Piena larghezza, in cima: matrice autori (in ordine alfabetico) × periodi, ogni cella è il numero di giorni attivi (più scuro = più giorni). Dice **chi** ha lavorato **quando**, non quanto. Numeri dentro le celle con periodi settimanali o mensili; oltre 30 autori si mostrano i più attivi, con una nota |
| 2. Commit nel tempo, per autore | Barre impilate (autori in ordine alfabetico). Frequenza di consegna, indipendente dalla dimensione |
| 3. Churn nel tempo, per autore | Barre impilate + linea di trend (media mobile). Volume di cambiamento, **senza esclusioni**. Affiancato al pannello 2 per il confronto diretto |
| 4. Riepilogo del periodo | Una riga di totali del repository (commit, churn, file, giorni attivi, autori): nessun totale per persona |

In fondo al report, sopra la legenda, un riquadro ricorda cosa i grafici **non** misurano:
la qualità e la difficoltà del lavoro, il lavoro che non passa da commit git (per esempio
attivare servizi a un cliente o migrare database), le assenze e le ferie.

**Granularità adattiva:** l'asse temporale si adatta automaticamente al periodo, perché
una barra al giorno diventa illeggibile su intervalli lunghi:

| Periodo richiesto | Granularità |
|---|---|
| ≤ 45 giorni | giornaliera |
| 46–250 giorni | settimanale |
| > 250 giorni | mensile |

**Insights tipici:** picchi prima dei rilasci, periodi di inattività, distribuzione del
carico. Confrontare i pannelli 2 e 3 è spesso più informativo di ciascuno preso da solo:
molti commit con poco churn indica iterazione a piccoli passi, il contrario indica
cambiamenti grossi e rari (o, dato che il churn non esclude nulla, anche solo un file
generato/vendorizzato molto voluminoso — controlla sempre cosa c'è dietro un picco).

**5. Quando avvengono i commit (giorno × ora)** — pannello aggiuntivo, presente solo se
il JSON ha il campo `punch_card` (assente nei JSON prodotti da versioni precedenti del
collector: il pannello viene saltato, non lasciato vuoto). È una griglia giorno della
settimana × ora del giorno, colorata per numero di commit — **descrittivo, non
valutativo**: dice *quando* succede l'attività, non *quanto* si è lavorato. I timestamp
dei commit non sono un proxy affidabile delle ore lavorate, quindi non proviamo a
stimarle; per questo non è una quarta metrica nell'ordine di attendibilità sopra, è
un'informazione di natura diversa. L'ora è quella locale registrata nel commit (il fuso
dell'autore, nessuna conversione a un fuso comune).

**6. Righe possedute per autore (ownership)** — pannello aggiuntivo, presente solo se il
JSON ha la chiave `ownership` (assente nei JSON prodotti con `--no-ownership` o da
versioni precedenti del collector: il pannello viene saltato, non lasciato vuoto). A
differenza di tutti gli altri pannelli, che sono serie temporali sull'attività nel
periodo richiesto, questo è una **fotografia**: quante righe del repository, secondo
`git blame`, sono state scritte per ultimo da ciascun autore all'ULTIMO COMMIT ≤ data
fine (non l'HEAD corrente, per riproducibilità). Può quindi mostrare autori mai attivi
nel periodo del report, se hanno ancora codice presente che nessuno ha più toccato.
Nessuna esclusione di file generati/vendorizzati (stessa scelta fatta per il churn — vedi
[Metriche Calcolate](#-metriche-calcolate)): coerente con il comportamento di default di
git-fame, che lascia l'esclusione come opzione manuale (`--excl`) e non la applica in
automatico. Il calcolo richiede un `git blame` per file (un'operazione per file è
inevitabile) e può essere costoso su repository molto grandi — `--no-ownership` lo salta.

### Report Multi-Repository

Stesso principio dell'ordine di attendibilità. In cima due matrici nel tempo (presenza
per autore e attività per progetto); sotto, **una riga per metrica**: la riga dei commit e
quella del churn. Dentro ciascuna riga, barre e ciambella raccontano la stessa cosa a due
livelli di dettaglio — dove si concentra l'attività, e la quota sul totale. Come nel
report singolo, nessun punteggio né totale per persona.

| Pannello | Cosa mostra |
|---|---|
| 1. Presenza per autore, tutti i progetti | Matrice autori (ordine alfabetico) × periodi: giorni attivi su tutti i progetti, più scuro = più giorni |
| 2. Attività per progetto nel tempo | Matrice progetti × periodi: giorni con attività nel progetto, su tutti gli autori. Dove va il lavoro e come si sposta. Righe per attività decrescente (sono progetti, non persone); oltre 20 progetti si mostrano i più attivi, con una nota |
| 3. Commit per progetto e autore | Barre impilate. Più affidabile del churn (vedi sotto) |
| 4. Distribuzione dei commit | Quota per progetto (ciambella; barra 100% se i progetti sono < 3) |
| 5. Churn per progetto e autore | Barre impilate, **senza esclusioni**. Sotto il commit, non accanto: è la metrica meno indicativa |
| 6. Distribuzione del churn | Stesso trattamento del pannello 4, per il churn |
| 7. Riepilogo per progetto | Tabella per progetto con churn, commit, giorni attivi, file, numero di autori |

Le due matrici si saltano se il JSON non ha le date o il dettaglio giornaliero (formato
precedente dei collector). Un riquadro in fondo ricorda cosa i grafici non misurano (vedi
il report singolo).

Un progetto può avere churn alto e pochi giorni attivi (pochi commit molto grossi, o un
client generato molto voluminoso) o il contrario (attività distribuita su molti giorni): è
la differenza che un punteggio unico nasconderebbe. Per leggere le due metriche **sullo
stesso progetto** usa la tabella di riepilogo, non il confronto a occhio fra i pannelli
3 e 5: ogni pannello ordina i progetti per il proprio totale, quindi la stessa posizione
sull'asse X può corrispondere a progetti diversi nei due grafici (ed è esattamente quello
che accade quando un progetto ha pochi commit ma churn enorme — il caso che più
interesserebbe confrontare). Un confronto onesto richiederebbe un pannello dedicato,
per esempio il churn per commit di ciascun progetto: non è ancora presente nel report.

**Colori:** ogni autore ha un colore fisso, coerente tra tutti i pannelli e assegnato in
ordine di palette, non per rango. Oltre 8 autori la coda viene accorpata in "Altro" ("Other" nei grafici in inglese)
invece di generare tinte nuove (indistinguibili per chi ha deficit di visione dei colori).
La palette è verificata per separazione CVD e contrasto. L'ordine di visualizzazione degli
autori (legenda, impilamento delle barre, righe delle matrici) è alfabetico; i colori seguono
invece il rango per churn, perché serve a decidere chi finisce in "Altro".

---

## 📊 Output Format Details

Il JSON è un **contratto** tra lo script bash e quello Python: se aggiorni un collector
devi aggiornare anche il plotter corrispondente (e viceversa). I plotter accettano anche
il formato precedente, per poter rielaborare file JSON salvati in passato.

### JSON Singolo Repository

```json
{
  "metadata": {
    "start_date": "2025-11-01",
    "end_date": "2025-11-30",
    "project": "backend",
    "date_basis": "author"
  },
  "data": [
    {
      "author": "Mario Rossi",
      "total_commits": 24,
      "daily_data": [
        {
          "day": "Monday",
          "date": "2025-11-04",
          "commits": 3,
          "lines": 450,
          "added": 280,
          "deleted": 170,
          "files": 6
        }
      ],
      "punch_card": [
        { "weekday": 0, "hour": 10, "commits": 2 }
      ]
    }
  ],
  "ownership": {
    "ref_commit": "abcdef0123...",
    "ref_date": "2025-11-30",
    "total_lines": 48213,
    "by_author": [
      { "author": "Mario Rossi", "lines": 30112, "pct": 62.45 }
    ]
  }
}
```

Sono elencati **solo i giorni/celle con attività**: il plotter ricostruisce i giorni vuoti
dal range in `metadata`, quindi il tempo non viene compresso nel grafico.

`punch_card`: distribuzione dei commit per giorno della settimana (`weekday`, 0=lunedì..
6=domenica, convenzione Python `date.weekday()`) e ora (`hour`, 0-23, ora locale
registrata nel commit — nessuna conversione a un fuso comune), aggregata su tutto il
periodo richiesto. Assente nei JSON prodotti da versioni precedenti del collector; in
quel caso il pannello corrispondente nel grafico viene saltato, non lasciato vuoto.

`ownership` (assente con `--no-ownership`, o se non esiste alcun commit ≤ data fine):
righe possedute per autore secondo `git blame` all'ULTIMO COMMIT ≤ data fine — una
fotografia, non un'aggregazione sul periodo, quindi può includere autori mai attivi nel
periodo richiesto. `ref_commit`/`ref_date` identificano il commit di riferimento;
`total_lines` è il totale righe dell'albero a quel commit; `by_author` è ordinato per
`lines` decrescente. Nessuna esclusione di file generati/vendorizzati.

### JSON Multi-Repository

```json
{
  "metadata": {
    "start_date": "2025-11-01",
    "end_date": "2025-11-30",
    "date_basis": "author"
  },
  "data": [
    {
      "project": "backend",
      "author": "Mario Rossi",
      "commits": 24,
      "added": 3000,
      "deleted": 450,
      "lines": 3450,
      "files": 37,
      "active_days": 12,
      "daily_data": [
        { "date": "2025-11-04", "commits": 3, "added": 280, "deleted": 170, "files": 6 }
      ]
    }
  ]
}
```

**Campi:**

| Campo | Significato |
|---|---|
| `project` | Nome del repository (nome della cartella) |
| `author` | Nome autore Git, con alias già applicati |
| `commits` | Commit esclusi i merge |
| `added` / `deleted` | Righe aggiunte / rimosse |
| `lines` | `added + deleted` (retrocompatibilità) |
| `files` | File **distinti** toccati nel periodo |
| `active_days` | Giorni distinti con almeno 1 commit |
| `daily_data` | Dettaglio giornaliero, con `files` distinti **per giorno** |
| `date_basis` | `"author"`: i giorni sono attribuiti per author-date |

`daily_data` è necessario, non decorativo: alimenta le matrici di presenza (autori e
progetti nel tempo) del report multi-repository. Senza (formato precedente dei collector)
quei pannelli vengono saltati.

---

## Formato File dei Percorsi

Il file specificato con `--file` deve seguire queste regole:

```txt
# Percorsi assoluti
/home/utente/progetti/repo1
/var/www/progetto2

# Percorsi con tilde (espansa automaticamente)
~/workspace/backend
~/progetti/frontend

# Linee vuote e commenti sono ignorati
# TODO: aggiungere nuovo-progetto

# ⚠️ Supporto per percorsi con spazi
/home/utente/My Projects/repo name
```

**Nota:** i dati raccolti da questi percorsi vengono elaborati da `plot_multiproject.py`, che calcola
churn, commit e giorni attivi (vedi
[Metriche Calcolate](#-metriche-calcolate)).

Il file `git-activity-aliases.json` permette di raggruppare diversi nomi di autori Git sotto un unico nome comune, utile quando lo stesso sviluppatore ha contribuito con nomi diversi. È letto dai **collector**, che applicano gli alias prima di aggregare. Esempio:

```json
{
  "Mario Rossi": "Mario R.",
  "Rossi M.": "Mario R.",
  "mario.rossi@example.com": "Mario R.",
  "Giulia Verdi": "Giulia V."
}
```

Il file di configurazione può essere posizionato in diverse posizioni e verrà cercato in questo ordine:

1. Nella directory corrente (`./git-activity-aliases.json`)
2. Nella directory di configurazione XDG specifica per l'applicazione (`~/.config/git-activity-reports/git-activity-aliases.json`)
3. Nella directory di configurazione XDG generica (`~/.config/git-activity-git-activity-aliases.json`)
4. **Accanto agli script** (`<cartella-degli-script>/git-activity-aliases.json`) — utile perché il
   collector si esegue *dentro il repository da analizzare*, dove `.` è un'altra cartella: un file
   messo accanto agli script vale così per tutti i repository
5. Nella directory di sistema (`/etc/git-activity-reports/git-activity-aliases.json`)

Se nessun file di configurazione esiste, lo script continuerà a funzionare normalmente senza raggruppare gli autori.

**Identità per email e `.mailmap`.** Una chiave che contiene `@` è un'**email** (confronto senza distinguere maiuscole) e ha la precedenza su un alias per nome. Serve quando la stessa persona compare con nomi diversi ma la stessa email, o con più email. Non c'è un'unione automatica «stessa email = stessa persona»: email condivise, indirizzi `noreply` e bot unirebbero persone diverse, quindi l'unione è sempre esplicita. Nome ed email dei commit sono letti con `%aN`/`%aE`, che rispettano un eventuale `.mailmap` del repository: se ne hai uno, git lo applica già prima degli alias.

---

## Output JSON e visualizzazioni

Il formato JSON completo di entrambi i collector, con la descrizione di tutti i campi, è
documentato in [Output Format Details](#-output-format-details).
La composizione dei pannelli di ciascun report è descritta in
[Interpretazione dei Grafici](#-interpretazione-dei-grafici).

---

## Casi d'Uso Comuni

### Sprint Review

```bash
# Analisi dello sprint appena concluso (ultimi 14 giorni)
./git_multiproject_stats_collector.sh --start 2025-11-15 --end 2025-11-30 \
  ~/team/backend ~/team/frontend ~/team/mobile | python3 plot_multiproject.py
```

### Report Mensile

```bash
# Tutto il team, tutti i progetti, ultimo mese
./git_multiproject_stats_collector.sh --file team-repos.txt 2025-11-01 2025-11-30 \
  > report_novembre.json

python3 plot_multiproject.py < report_novembre.json
```

### Confronto Trimestrale

```bash
# Q3 vs Q4
./git_multiproject_stats_collector.sh 2025-07-01 2025-09-30 ~/repo1 ~/repo2 > q3.json
./git_multiproject_stats_collector.sh 2025-10-01 2025-12-31 ~/repo1 ~/repo2 > q4.json

# Analizza separatamente
python3 plot_multiproject.py < q3.json  # genera git_activity_multi_project_report_*.png
mv git_activity_multi_project_report_*.png q3_report.png

python3 plot_multiproject.py < q4.json
mv git_activity_multi_project_report_*.png q4_report.png
```

---

## Note Tecniche

### Commit Considerati

- **Inclusi:** Commit standard con modifiche ai file
- **Esclusi:** Merge commits (flag `--no-merges`)
- Un solo `git log` per repository: il raggruppamento per autore e giorno avviene in `awk`.
  Oltre a essere molto più rapido (prima si lanciava un `git log` per ogni giorno *per ogni
  autore*), evita un doppio conteggio reale, descritto sotto.

### Attribuzione all'autore

Il match sul nome autore è **esatto**. `git log --author=<nome>` fa invece un match per
sottostringa: con due autori "Luca" e "Luca Bianchi", i commit di quest'ultimo venivano
contati **anche** per "Luca". Conseguenze pratiche:

- Il parametro `autore` richiede il nome completo esatto; se non trova corrispondenze, lo
  script elenca gli autori disponibili nel periodo
- I nomi con caratteri speciali (parentesi, punti) non vengono più interpretati come regex
- Se il valore contiene `@` il filtro confronta l'**email** (esatta, senza distinguere maiuscole, dopo un eventuale `.mailmap`) e include anche tutte le identità che gli alias uniscono allo stesso nome visualizzato
- Con un filtro autore la **ownership non viene calcolata**: il pannello mostrerebbe gli altri autori e i `git blame` sarebbero un costo senza beneficio

### Gestione Date

- Formato richiesto: `YYYY-MM-DD`, range inclusivo su entrambi gli estremi
- I giorni sono attribuiti in base alla **author-date**, non alla committer-date.
  `--since`/`--until` di git filtrano sulla committer-date: un rebase o un cherry-pick
  riscrive quella data, quindi settimane di lavoro potevano finire attribuite al giorno del
  rebase. Il filtro esatto sul periodo è applicato dopo la lettura del log (git non sa
  filtrare per author-date), motivo per cui `--since` viene esteso di 31 giorni indietro.

### File Considerati

**Tutti i file, senza esclusioni** — `node_modules`, lock file, client generati e
librerie vendorizzate contano come qualsiasi altro file nel churn. Non è una svista:
vedi [Perché non escludiamo codice generato/vendorizzato](#perché-non-escludiamo-codice-generatovendorizzato-e-prima-lo-facevamo)
per il perché (in breve: qualunque esclusione per directory può rompere il
rilevamento dei rename di git). Se un repository specifico ha questo tipo di rumore,
tienilo presente leggendo il churn — è la ragione per cui è la meno indicativa delle
tre metriche del report.

### Ownership del Codice (git blame)

Solo per il formato `json` di `git_stats_collector.sh`, disattivabile con
`--no-ownership`. Risponde a una domanda diversa dal resto del report: non "chi ha
lavorato nel periodo" (serie temporale) ma "di chi è il codice presente nell'albero",
secondo `git blame`, all'**ultimo commit ≤ data fine** (non l'HEAD corrente — rende il
risultato riproducibile rieseguendo lo stesso report in futuro). Nessuna esclusione
automatica di file generati/vendorizzati, stessa scelta fatta per il churn e coerente
con il comportamento di default di git-fame.

Un `git blame` per file è inevitabile (git non offre un comando equivalente per l'intero
albero in una sola invocazione): il collector parallelizza le chiamate con `xargs -P`
(fino a `nproc` processi), misurato ~6x più rapido di un'esecuzione sequenziale su un
repository reale da oltre 3000 file. Su repository molto grandi il costo può restare
significativo: usa `--no-ownership` per saltarlo.

### Gestione Date

- Formato richiesto: `YYYY-MM-DD`
- Range inclusivo: include sia la data di inizio che quella di fine
- Orari considerati: `00:00:00` (inizio) - `23:59:59` (fine)

### Performance

Per repository molto grandi (>10K commits), l'analisi può richiedere alcuni minuti. Considera di:

- Ridurre l'intervallo temporale
- Analizzare i repository in batch separati

### Aggiornamento Repository

Di default, i repository **non vengono aggiornati** automaticamente con git fetch. Per abilitare l'aggiornamento esplicito, usa l'opzione `--fetch`:

**Multi-repository:**

```bash
./git_multiproject_stats_collector.sh --fetch --file repos.txt 2025-11-01 2025-11-30
```

**Singolo repository:**

```bash
./git_stats_collector.sh --fetch 2025-11-01 2025-11-30 json
```

---

## 🚨 Troubleshooting

### Problemi Comuni - Installazione

#### I grafici sembrano identici a prima dopo un aggiornamento

**Causa:** in `/usr/local/bin` ci sono **copie** di una versione precedente (installate a
mano o dal pacchetto `.deb`), e il `PATH` le trova prima del repository. Succede tipicamente
con `gitstats`/`gitstats-multi`, che risolvono collector e plotter dal `PATH`.

**Diagnosi e soluzione:**

```bash
command -v plot_git.py          # se stampa /usr/local/bin/..., stai usando la copia
grep -c DELETED_WEIGHT "$(command -v plot_git.py)"   # 0 = versione vecchia

cd ~/git-activity-reports
sudo install -m 755 git_stats_collector.sh git_multiproject_stats_collector.sh \
  plot_git.py plot_multiproject.py /usr/local/bin/
sudo install -m 755 gitstat.sh /usr/local/bin/gitstats
sudo install -m 755 gitstat-multi.sh /usr/local/bin/gitstats-multi
```

Aggiorna **tutti** i file insieme: il JSON è un contratto tra collector e plotter.

#### `SyntaxWarning: 'return' in a 'finally' block`

**Causa:** avviso emesso da `pyparsing`, una dipendenza di matplotlib, durante l'import.
Non riguarda questi script.

**Soluzione:** nessuna, è innocuo. Se il messaggio dà fastidio, `python3 -W ignore::SyntaxWarning`.
Il comando è andato a buon fine se stampa `Grafico generato con successo: ...`.

### Problemi Comuni - Singolo Repository

#### "Nessun dato per l'autore ... (il match è esatto)"

**Causa:** dalla versione 2.0 il filtro autore richiede il nome **completo ed esatto**; prima
era un match per sottostringa (che però causava doppi conteggi tra nomi annidati).

**Soluzione:** lo script elenca da sé gli autori disponibili nel periodo — copia il nome da
quella lista. Se usi gli alias funziona sia il nome Git originale sia quello visualizzato: il nome
richiesto viene prima risolto attraverso la mappa alias (lo script te lo segnala, es.
`Autore "Michele Innocenti" risolto in "minnogit" tramite gli alias`). Il filtro accetta anche un'**email** (ad es. `mario.rossi@example.com`): il confronto è esatto ma non distingue le maiuscole.

#### "Non sei in un repository Git"

**Causa:** Script eseguito fuori da una cartella Git  
**Soluzione:**

```bash
cd /path/to/your/repo
./git_stats_collector.sh 2025-11-01 2025-11-30
```

#### "L'input non sembra un JSON valido"

**Causa:** Hai usato formato `text` invece di `json` con plot_git.py  
**Soluzione:**

```bash
# ✗ Errato
./git_stats_collector.sh 2025-11-01 2025-11-30 text | python3 plot_git.py

# ✓ Corretto
./git_stats_collector.sh 2025-11-01 2025-11-30 json | python3 plot_git.py
```

#### Autore con spazi non funziona

**Causa:** Nome autore non quotato  
**Soluzione:**

```bash
# ✗ Errato
./git_stats_collector.sh 2025-11-01 2025-11-30 text Mario Rossi

# ✓ Corretto
./git_stats_collector.sh 2025-11-01 2025-11-30 text "Mario Rossi"
```

#### "Nessun dato trovato per generare il grafico"

**Causa:** JSON contiene solo entry "TOTALE" oppure nessuna attività nel periodo  
**Soluzione:**

```bash
# Verifica ci siano commit nel periodo
git log --since="2025-11-01" --until="2025-11-30" --oneline

# Se ci sono commit ma solo totale, rimuovi il filtro autore
./git_stats_collector.sh 2025-11-01 2025-11-30 json
```

### Problemi Comuni - Multi-Repository

#### "Non è una cartella valida o un repository Git"

**Causa:** Il percorso non esiste o non contiene `.git`  
**Soluzione:** Verifica il percorso con `ls -la <percorso>/.git`

#### "Nessun dato ricevuto in input"

**Causa:** Lo script bash non ha prodotto output o la pipe è fallita  
**Soluzione:**

```bash
# Testa lo script bash separatamente
./git_multiproject_stats_collector.sh 2025-11-01 2025-11-30 ~/repo1
# Deve stampare JSON valido
```

#### "Errore nel parsing del JSON"

**Causa:** Output JSON malformato (rare ma possibili con nomi autori strani)  
**Soluzione:** Salva l'output e ispezionalo:

```bash
./git_multiproject_stats_collector.sh [...] > debug.json
cat debug.json  # Cerca caratteri speciali o virgole mancanti
```

#### Percorsi con spazi non funzionano

**Causa:** File di percorsi con split errato  
**Soluzione:** Assicurati che ogni percorso sia su una riga separata nel file:

```txt
# ✓ Corretto
/home/user/My Projects/repo

# ✗ Errato (spazi interpretati come separatori)
/home/user/My Projects/repo1 /home/user/repo2
```

### Problemi con le Date

#### Date non riconosciute

**Causa:** Formato data errato  
**Soluzione:**

```bash
# ✓ Corretto
./git_stats_collector.sh 2025-11-01 2025-11-30

# ✗ Errato
./git_stats_collector.sh 01-11-2025 30-11-2025  # Formato europeo
./git_stats_collector.sh 11/01/2025 11/30/2025  # Con slash
```

---

## 💡 Tips & Best Practices

### Performance

**Singolo Repository:**

- Per periodi lunghi (>3 mesi), considera di suddividere in chunk mensili
- I giorni senza attività vengono omessi nel report text (performance migliorata)

**Multi-Repository:**

- Repository molto grandi (>10K commits) possono richiedere minuti
- Usa il formato `--file` per repository list riutilizzabili
- Considera di eseguire analisi in parallelo su macchine diverse

### Organizzazione File

```txt
git-stats-tools/
├── scripts/
│   ├── git_stats_collector.sh
│   ├── git_multiproject_stats_collector.sh
│   ├── plot_git.py
│   └── plot_multiproject.py
├── configs/
│   ├── team-repos.txt
│   ├── backend-repos.txt
│   └── all-projects.txt
└── reports/
    ├── 2025-11/
    │   ├── week1_single.png
    │   ├── overview_multi.png
    │   └── data.json
    └── 2025-12/
```

### Automazione con Cron

**Report settimanale automatico (ogni lunedì):**

```cron
# /etc/crontab o crontab -e
0 9 * * 1 cd /home/user/progetti/backend && /path/to/git_stats_collector.sh "$(date -d 'last monday' +\%Y-\%m-\%d)" "$(date -d 'yesterday' +\%Y-\%m-\%d)" json | python3 /path/to/plot_git.py && mv git_stats.png ~/reports/week_$(date +\%U).png
```

**Report mensile multi-repo (primo del mese):**

```cron
0 8 1 * * /path/to/git_multiproject_stats_collector.sh --file ~/configs/all-repos.txt "$(date -d 'last month' +\%Y-\%m-01)" "$(date -d 'yesterday' +\%Y-\%m-\%d)" | python3 /path/to/plot_multiproject.py && mv git_activity_multi_project_report_*.png ~/reports/month_$(date -d 'last month' +\%Y-\%m).png
```

### Analisi Avanzate con jq

**Trovare l'autore più produttivo:**

```bash
./git_stats_collector.sh 2025-11-01 2025-11-30 json | \
  jq -r '.[] | select(.author != "TOTALE") | "\(.total_commits) \(.author)"' | \
  sort -rn | head -1
```

**Giorni con più attività:**

```bash
./git_stats_collector.sh 2025-11-01 2025-11-30 json | \
  jq -r '.[] | .daily_data[] | "\(.lines) \(.date)"' | \
  sort -rn | head -5
```

**Estrai solo i commit totali per autore (multi-repo):**

```bash
./git_multiproject_stats_collector.sh --file repos.txt 2025-11-01 2025-11-30 | \
  jq -r 'group_by(.author) | map({author: .[0].author, total_commits: map(.commits) | add}) | sort_by(.total_commits) | reverse'
```

---

## 🔧 Personalizzazione

### Perché non escludiamo codice generato/vendorizzato (e prima lo facevamo)

Fino alla v2.x i collector escludevano codice generato/vendorizzato via `.gitattributes`
(`linguist-generated`/`linguist-vendored`) più una lista di default (`node_modules/`,
`dist/`, `vendor/`, `old/`, lock file...). **Rimosso**, dopo aver misurato un difetto
strutturale, non un bug di una singola regola: **qualunque pathspec di esclusione basato
su directory, applicato a `git log --numstat`, rompe il rilevamento dei rename di git**
quando il lato *sorgente* di un file rinominato-con-modifiche cade sotto il pathspec e la
destinazione no. Git non trova più il "prima" nel diff filtrato e conta l'intera
destinazione come aggiunta pura, invece del solo diff reale.

Misurato su un caso concreto: un file con 431 righe di modifica reale veniva riportato
come 6.001 (14×), e un'intera giornata di lavoro passava da 2.066 a 19.973 di churn
(9,7×). Il trigger era `**/old/*`, un'esclusione di default presente da sempre — non solo
le esclusioni "su misura" per Prisma/OpenAPI/TCPDF costruite in questo stesso progetto,
che pure ne soffrivano.

Prima di decidere come correggerlo, abbiamo verificato cosa fanno altri strumenti dello
stesso tipo:

- **I grafici "Code frequency"/"Contributors" di GitHub** non escludono affatto codice
  generato o vendorizzato dalle additions/deletions, e non li presentano come metrica
  principale — sono una pagina di insight secondaria.
- **[git-fame](https://github.com/casperdcl/git-fame)** non fa rilevamento automatico:
  offre solo un `--excl` manuale opzionale, e il suo stesso README avverte che le
  metriche insertions/deletions vanno usate con cautela perché contano anche codice
  storico non più esistente.
- **GitStats** (lo strumento storico) ha ricevuto la stessa richiesta di funzionalità che
  ci siamo posti noi; la risposta del maintainer è stata che l'esclusione automatica
  "non è banale da implementare" e ha un costo in performance.
- **[GitClear](https://www.gitclear.com/count_lines_of_code_but_dont_be_naive)** (un'azienda
  che vende analytics su questo) stima che circa il 95% delle righe di codice contate da
  un diff sia "rumore" di vario tipo — di cui codice non applicativo (generato, test,
  vendor) è solo una delle categorie, insieme a whitespace/convenzioni (54%) e codice
  spostato (30%). La loro conclusione non è "escludi il generato e sei a posto": è che il
  problema è troppo ampio per un filtro di esclusioni.

Nessuno risolve il caso specifico che abbiamo trovato (pathspec che rompe i rename), e
tutti trattano il churn/LOC come segnale rumoroso e secondario, non come dato da
ripulire chirurgicamente. Coerentemente, la scelta qui è **contare tutto, senza
pathspec**: elimina il bug per costruzione (nessuna directory esclusa, quindi nessun
rename può romperla), al prezzo di includere anche codice generato/vendorizzato/lock file
nel churn. Per questo:

- **`churn` è trattato come la meno indicativa delle tre metriche** (vedi
  [Metriche Calcolate](#-metriche-calcolate)) e non è più il primo pannello dei report.
- **Non c'è nessun tetto sul churn**: i grafici usano il valore grezzo
  `aggiunte + 0.4 × rimozioni`, quindi un `node_modules` committato per errore compare per
  intero (vedi l'ultimo punto).
- Se un repository specifico ha bisogno di escludere qualcosa (un `node_modules`
  committato per errore, un dump SQL enorme), fallo con `git filter-repo`/BFG **sulla
  storia analizzata** o accetta il rumore su quel repository — non nel tool.

### `find_generated_candidates.sh` resta, per un altro scopo

Lo script (analizza churn per percorso, verifica generatori Prisma, trova posizioni
storiche) **non pilota più le statistiche di questo tool** — resta utile in modo
indipendente per chi vuole popolare `.gitattributes` a beneficio di **GitHub stesso**
(che usa `linguist-generated`/`linguist-vendored` per collassare i diff nelle PR e per
i grafici di percentuale-linguaggio del repository, indipendentemente da questo tool):

```bash
./find_generated_candidates.sh [--since <data>] [--threshold <pct>] [--depth <n>] [percorso-repo]
```

**Non scrive `.gitattributes`, non modifica nulla**: la classificazione
generato/vendorizzato/scritto-a-mano richiede giudizio umano, come dimostra il fatto che
in sviluppo una cartella di codice archiviato (`old/`) è stata etichettata come "generata"
per errore prima di essere corretta a mano — lo stesso genere di errore che, applicato
automaticamente, avrebbe anche innescato il bug dei rename descritto sopra.

Per ogni percorso sopra soglia riporta un livello di evidenza (FORTE/MEDIA/DEBOLE); i
dettagli sono nell'help dello script (`--help`).

### Un limite che nessuna esclusione risolve comunque

I commit prodotti da **squash o rebase merge** hanno un solo genitore, quindi sono
strutturalmente commit normali e `--no-merges` non può escluderli: riportano il lavoro di
altri sotto il nome di chi ha fatto il merge. In un caso reale un singolo commit di questo
tipo pesava 139.719 righe. Nessun filtro per percorso lo intercetta — va tenuto presente
quando si legge un picco isolato.

### Pesi delle metriche

In testa a `plot_git.py` e `plot_multiproject.py` (il valore va tenuto allineato) resta un
solo parametro:

```python
DELETED_WEIGHT = 0.4      # quanto pesa una riga rimossa rispetto a una aggiunta
```

Cambiarlo cambia il churn di tutti i grafici. `DAILY_CHURN_CAP`, `W_CHURN` e `W_FILES`
non esistono più: appartenevano all'indice composito, che è stato rimosso (vedi
[Indice composito (rimosso)](#indice-composito-rimosso)).

**Nota storica: una soglia va calibrata sui dati, e ricalibrata se il modo di lavorare
cambia.** Il tetto giornaliero del churn, quando c'era, era fissato a 1000 il 9 gennaio
2026. Misurando la distribuzione reale su più repository ad agosto 2026 quel valore era
sceso al **90° percentile** (giornate normali, non anomale) invece del p95-p99 previsto:
il 72% del churn dei due mesi precedenti veniva scartato dal tetto, contro il 44% del
periodo gennaio-maggio. Causa plausibile: uso di agenti di coding AI, che rendono comuni
giornate di scaffolding ampio (es. un commit reale da 336 file/22.180 churn per generare
CRUD su decine di tabelle in una sessione) — non outlier da attenuare, ma il nuovo ordine
di grandezza del lavoro normale. Lo si era alzato a 15000, il p99 osservato. Per misurare
la distribuzione del churn giornaliero di un periodo:

```bash
git_stats_collector.sh 2026-01-01 "$(date +%F)" json | python3 -c "
import json, sys
d = json.load(sys.stdin)
vals = []
for a in d['data']:
    if a['author'].endswith('[bot]'): continue
    for day in a['daily_data']:
        vals.append(day['added'] + 0.4*day['deleted'])
vals.sort()
n = len(vals)
pct = lambda p: vals[min(int(n*p/100), n-1)]
print(f'n={n}  p90={pct(90):.0f}  p95={pct(95):.0f}  p99={pct(99):.0f}  max={pct(100):.0f}')
"
```

### Granularità temporale del report singolo

In `plot_git.py`, funzione `choose_bucket()`: le soglie 45 / 250 giorni decidono quando
passare da giornaliero a settimanale a mensile.

### Colori

In entrambi i plotter, lista `SERIES`. L'ordine **non è cosmetico**: è verificato per
separazione tra colori adiacenti anche in caso di deficit di visione dei colori. Se la
sostituisci con una palette tua, validala invece di scegliere a occhio, e mantieni la
regola di accorpare in "Altro" oltre l'ottava serie anziché generare tinte nuove.

### Escludere/includere i merge commit

I merge sono esclusi con `--no-merges`, presente ora in un solo punto per script (la
singola invocazione di `git log`).

---

## 📈 Metriche Calcolate

Non esiste un singolo numero che misuri il valore del lavoro di sviluppo. Per questo i
report mostrano **tre metriche affiancate** invece di un punteggio unico (un indice composito c'era nelle versioni precedenti: vedi
[Indice composito (rimosso)](#indice-composito-rimosso)).
Sono presentate **in ordine di quanto sono attendibili**, non di quanto sono
impressionanti — è anche l'ordine dei pannelli nei report.

### 1. Giorni attivi — la metrica più robusta

Numero di giorni distinti con almeno un commit. È l'indicatore più difficile da
distorcere: non è gonfiabile né da un singolo commit enorme né da tanti micro-commit,
cattura la continuità del contributo meglio del volume, e non risente in alcun modo di
codice generato o file voluminosi.

### 2. Commit

- Ogni commit unico nel periodo, **esclusi i merge commit**
- Attribuiti all'autore con **match esatto** sul nome

### 3. Churn — volume di cambiamento (la meno indicativa delle tre)

```txt
churn = righe_aggiunte + 0.4 × righe_rimosse
```

Le rimozioni **contano**: cancellare codice morto è lavoro reale. Il peso `0.4 < 1`
riflette il fatto che rimuovere costa in genere meno che scrivere.

**Non viene applicata alcuna esclusione** (codice generato, vendorizzato, lock file, o
altro — vedi [Perché non escludiamo codice generato/vendorizzato](#perché-non-escludiamo-codice-generatovendorizzato-e-prima-lo-facevamo)):
un repository con client generati o lock file molto voluminosi lo mostrerà nel churn. È
la ragione per cui questa metrica non è più la prima del report, e per cui va sempre
letta insieme alle altre due, non da sola.

Il campo `lines = aggiunte + rimosse` resta nel JSON per retrocompatibilità.

### Indice composito (rimosso)

Le versioni precedenti dei report avevano anche un indice composito, mostrato solo nella tabella di
riepilogo:

```txt
indice = Σ giorni [ 1.0 × ln(1 + min(churn_giorno, 15000)) + 0.5 × ln(1 + file_distinti_giorno) ]
```

È stato **rimosso**: era la parte più simile a un punteggio per persona, e un numero per
ogni autore, anche relegato in fondo, si legge come una classifica. I pesi (`1.0` / `0.5`)
erano scelti a mano, e cambiandoli cambiava l'ordine. Restano tre lezioni misurate, utili
per qualunque metrica composita:

1. **Additivo, non moltiplicativo.** Nella forma a prodotto `ln(added) × ln(files)` un
   fattore a zero azzerava tutto (una giornata di sole cancellazioni valeva 0), e i due
   termini si amplificavano a vicenda: un find/replace su 100 file valeva ~6.7x un fix
   algoritmico profondo in un solo file. Con la forma additiva quel rapporto scendeva a
   ~1.4x.
2. **Un tetto va applicato PER GIORNO.** Applicato a un aggregato di periodo si saturava:
   su qualsiasi intervallo più lungo di pochi giorni diventava una costante per tutti, e
   l'indice finiva per misurare solo il numero di file toccati. Vedi [Pesi delle
   metriche](#pesi-delle-metriche) per come il valore stesso del tetto si è rivelato
   dipendente dal modello di sviluppo.
3. **`file_distinti` sono file, non modifiche.** Lo stesso file modificato in 3 commit
   conta 1, non 3. Prima si contavano le righe di `--numstat`, cioè gli eventi di
   modifica, il che rendeva la metrica in buona parte un proxy del numero di commit. La
   colonna «File» del riepilogo segue ancora questa regola.

### Note Importanti

- **Whitespace changes** sono inclusi
- **File rinominati senza modifiche di contenuto contano 0 righe**: git rileva i rename
  di default in `git log --numstat` quando non gli si passa nessun pathspec di esclusione
  (vedi sopra) — verificato, uno spostamento puro non gonfia più il churn. Se il rename
  porta anche modifiche di contenuto, conta solo il vero diff, non il file per intero
- **File binari** contano come file toccati ma non contribuiscono alle righe
- **Refactoring massicci** possono gonfiare le metriche
- **Nessuna esclusione**: codice generato, vendorizzato, lock file e dipendenze committate
  per errore contano come qualsiasi altro file — è la ragione per cui churn è la meno
  indicativa delle tre metriche (vedi sopra)
- Le metriche sono **indicatori**, non misure assolute di produttività

---

## 🎯 Interpretazione dei Dati

### ⚠️ Cosa NON Fare

❌ **Non usare come KPI per valutazione performance**

- Nessuna di queste metriche misura qualità o valore
- Il refactoring appare come alta produttività
- Code review, design, mentoring e debugging difficile sono **strutturalmente invisibili**:
  un fix da 3 righe dopo due giorni di indagine conta come 3 righe

❌ **Non confrontare autori direttamente**

- Complessità delle task varia enormemente
- Bug fix piccoli ≠ feature grandi

❌ **Non cercare in questi grafici una classifica delle persone**

- Il report non ha punteggi né totali per persona: gli autori compaiono in ordine
  alfabetico e come presenza (matrice). Un indice composito che c'era nelle versioni
  precedenti è stato tolto proprio per questo
- Per vedere il lavoro di una persona si filtra per autore al collector; i numeri restano
  indicatori di quantità, non di valore

❌ **Non confrontare valori tra periodi analizzati con versioni diverse dello strumento**

- Le formule sono cambiate (cancellazioni pesate, indice composito rimosso):
  i valori dei report generati prima non sono confrontabili con quelli nuovi

### ✅ Cosa Fare

✓ **Usa per identificare trend**

- Picchi di attività prima di release
- Periodi di inattività inspiegati
- Distribuzione del carico nel tempo

✓ **Usa per retrospective di team**

- "Perché questo progetto ha richiesto così tanto effort?"
- "Chi ha lavorato su cosa e possiamo bilanciare meglio?"
- "Ci sono colli di bottiglia?"

✓ **Confronta le metriche tra loro, non guardarne una sola**

- Molto churn e pochi commit → cambiamenti grossi e rari
- Molti commit e poco churn → iterazione a piccoli passi
- Molti giorni attivi e churn modesto → contributo continuo (spesso il più prezioso, e
  quello che un punteggio basato sul volume nasconde)

✓ **Usa per planning**

- Velocity storica su progetti simili
- Stima di effort per nuove feature
- Allocazione risorse tra progetti

---

## 🚀 Estensioni Future

### Roadmap Possibili

- [ ] Export in formato CSV per Excel/Google Sheets
- [ ] Supporto per branch specifici (analizza feature branch)
- [ ] Filtri per tipo di file (solo backend, solo test, etc.)
- [ ] Dashboard interattiva HTML/JS
- [ ] Integrazione Slack/Discord per report automatici
- [ ] Analisi linguaggi di programmazione (LoC per linguaggio)
- [ ] Heatmap calendario stile GitHub
- [ ] Confronto velocity tra sprint
- [ ] API REST per query dati storici
- [ ] Support per GitLab/Bitbucket API (oltre a git locale)

---

## 📚 Shortcuts Utili

> I comandi più comuni sono già in cima al documento nella [🚀 Guida Rapida](#-guida-rapida). Qui trovi
> solo alias/funzioni bash opzionali per velocizzare l'uso quotidiano.

```bash
# Alias nel .bashrc
alias gitstats='~/tools/git_stats_collector.sh'
alias gitstats-multi='~/tools/git_multiproject_stats_collector.sh'

# Funzione per ultimo mese
last_month_report() {
  local start=$(date -d "$(date +%Y-%m-01) -1 month" +%Y-%m-%d)
  local end=$(date -d "$(date +%Y-%m-01) -1 day" +%Y-%m-%d)
  ./git_stats_collector.sh "$start" "$end" json | python3 plot_git.py
}

# Funzione per ultima settimana
last_week_report() {
  local start=$(date -d "last monday -7 days" +%Y-%m-%d)
  local end=$(date -d "last sunday" +%Y-%m-%d)
  ./git_stats_collector.sh "$start" "$end" json | python3 plot_git.py
}
```

---

## ❓ FAQ

### Posso usare lo script su Windows?

Gli script bash richiedono un ambiente Unix-like. Opzioni:

- WSL (Windows Subsystem for Linux) ✅ Raccomandato
- Git Bash (limitato, potrebbe non funzionare `date -d`)
- Cygwin

### Gli script funzionano con Git LFS?

Sì, gli script analizzano la storia Git standard. File LFS appaiono come modifiche normali.

### Posso analizzare repository remoti?

No direttamente. Devi prima clonare localmente:

```bash
git clone https://github.com/user/repo.git /tmp/repo
./git_stats_collector.sh 2025-11-01 2025-11-30 json
```

### Come gestire autori con email diverse?

Git usa il nome da `git config user.name`. Se una persona ha commit con nomi o email diversi, appariranno separati. Due soluzioni, che si possono usare insieme. La prima è un `.mailmap` nel repository, che i collector rispettano:

```bash
# File .mailmap:
# Preferred Name <preferred@email.com> Old Name <old@email.com>
```

La seconda sono gli alias per email in `git-activity-aliases.json`: una chiave che contiene `@` è un'email (senza distinguere maiuscole) e vale per tutti i repository:

```json
{
  "mario@lavoro.it": "Mario Rossi",
  "mario.personale@example.com": "Mario Rossi"
}
```

Non c'è un'unione automatica per email uguale: email condivise, indirizzi `noreply` e bot unirebbero persone diverse.

### Gli script influenzano il repository?

No, sono **read-only**. Eseguono solo `git log`, non modificano nulla.

---

## 🚀 Comandi Semplificati (gitstats / gitstats-multi)

`gitstats` e `gitstats-multi` sono i comandi pensati per l'uso quotidiano — quelli suggeriti nella
[Guida Rapida](#-guida-rapida) in cima a questo documento. Sono wrapper già pronti nel repository
(`gitstat.sh` e `gitstat-multi.sh`) che fanno da soli la pipe collector → plot, così non devi ricordare
la sintassi completa dei due script principali né il simbolo `|`:

- `gitstats <INIZIO> <FINE> [autore]` → equivale a `git_stats_collector.sh ... json | plot_git.py`
- `gitstats-multi <INIZIO> <FINE> [opzioni] [percorsi...]` → equivale a `git_multiproject_stats_collector.sh ... | plot_multiproject.py`

Entrambi supportano `--fetch`; `gitstats` supporta anche `--repo <path|url>` e `gitstats-multi` accetta
URL Git direttamente come percorso (stesse opzioni dei rispettivi script principali — vedi
[Versione Singolo Repository](#-versione-singolo-repository) e [Versione Multi-Repository](#-versione-multi-repository)
per l'elenco completo).

### Installazione

Se hai installato il **pacchetto Debian** (vedi la sezione Release del repository), `gitstats` e
`gitstats-multi` sono già disponibili: salta questa sezione.

Altrimenti, dalla cartella dove hai clonato questo repository:

```bash
sudo ln -sf "$(pwd)/git_stats_collector.sh" /usr/local/bin/git_stats_collector.sh
sudo ln -sf "$(pwd)/git_multiproject_stats_collector.sh" /usr/local/bin/git_multiproject_stats_collector.sh
sudo ln -sf "$(pwd)/plot_git.py" /usr/local/bin/plot_git.py
sudo ln -sf "$(pwd)/plot_multiproject.py" /usr/local/bin/plot_multiproject.py
sudo ln -sf "$(pwd)/gitstat.sh" /usr/local/bin/gitstats
sudo ln -sf "$(pwd)/gitstat-multi.sh" /usr/local/bin/gitstats-multi

chmod +x git_stats_collector.sh git_multiproject_stats_collector.sh plot_git.py plot_multiproject.py gitstat.sh gitstat-multi.sh
```

(i link puntano ai file del repository: aggiornare il repository — `git pull` — aggiorna anche i comandi installati, senza bisogno di reinstallare nulla)

### Utilizzo

```bash
# Singolo repository, nella sua cartella
gitstats 2025-12-01 2025-12-31
gitstats 2025-12-01 2025-12-31 "Mario Rossi"          # filtro autore
gitstats --repo https://github.com/org/repo.git 2025-12-01 2025-12-31  # repository remoto

# Multi-repository, da qualsiasi posizione
gitstats-multi 2025-12-01 2025-12-31 ~/repo1 ~/repo2
gitstats-multi --file repos.txt 2025-12-01 2025-12-31
```

---

## 🧩 Estensione VS Code

Nella cartella [`vscode-extension/`](vscode-extension/) c'è un'estensione che richiama gli stessi
collector e plotter da Visual Studio Code, senza aprire un terminale: dalla Command Palette
(`Ctrl+Shift+P`) si sceglie **Git Activity: Analizza Progetto Corrente** o **Analizza Tutto il
Workspace (Multi-Repo)** e il grafico si apre in un pannello. Un terzo comando, **Analizza il Mio Lavoro**, mostra lo stesso report ma solo per te (identità da `git config user.email` o dall'impostazione `git-activity.author`). L'estensione non contiene logica di
analisi propria: usa gli script di questo repository, già inclusi nel suo pacchetto `.vsix`.

Richiede gli stessi prerequisiti degli script (Linux/macOS con bash e GNU `date`, Git, Python 3
con `pandas` e `matplotlib`). Si installa dal `.vsix` della [pagina Release](https://github.com/minnogit/git-activity-reports/releases) (vedi
[Installazione](#-installazione)); impostazioni (intervallo di date, cartella di output) e uso sono
nel [README dell'estensione](vscode-extension/README.it.md).
