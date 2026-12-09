# Přehled Git příkazů

Dokument shrnuje příkazy z kurzu Git (Haxagon) a vysvětluje jejich použití. Kurz se zaměřuje na práci v terminálu (Linux) a na GitLab jako vzdálený repozitář.

## Úvod do Gitu

Git je nejpoužívanější verzovací systém na světě. Automaticky sleduje všechny změny v projektu (přidání, úpravy i smazání souborů), uchovává historii včetně autora a času a umožňuje vrátit se k libovolné předchozí verzi. Nahrazuje ruční zálohování typu `projekt_v1`, `projekt_v2`.

Hlavní výhody:

- Automatizace: o verzování se stará Git.
- Historie: každá změna je zaznamenána včetně autora a data.
- Záloha a přístup odkudkoliv: po nahrání na GitHub nebo GitLab.
- Větvení: nová funkce nebo oprava chyby bez zásahu do hlavní části projektu.
- Spolupráce: více lidí pracuje na jednom projektu bez přepisování změn.

Základní pojmy:

| Pojem | Význam |
| --- | --- |
| Repozitář | Složka s projektem a celou historií změn; může být lokální i vzdálený (GitHub, GitLab). |
| Commit | Záznam změn v historii projektu, "fotografie" projektu v daném čase; milník, ke kterému se lze vrátit. |
| Init | První commit a inicializace repozitáře; výchozí bod, od kterého Git sleduje změny. |
| Branch (větev) | Paralelní vývojová cesta nezávislá na hlavní časové ose projektu. |
| Merge | Sloučení vedlejší větve zpět do hlavní. |
| Merge conflict | Situace, kdy obě větve upravily stejné místo v kódu a Git nedokáže rozhodnout, kterou verzi zachovat. |
| Staging area | Prostor, do kterého se vkládají změny určené k commitu (jako nákupní košík v e-shopu). |
| Remote | Vzdálený repozitář, typicky pojmenovaný `origin`. |

Git nemá grafické rozhraní, ovládá se příkazy v terminálu. Vývojová prostředí (např. Visual Studio Code) umožňují správu částečně graficky.

---

## 1. Základní nastavení

### `git config`

Nastaví uživatelské jméno a e-mail, které se připojují ke všem commitům. Nastavení je potřeba provést před první prací s Gitem.

Syntaxe:

```bash
git config --global user.name "Vaše Jméno"
git config --global user.email "vasemail@example.com"
```

Příklad:

```bash
git config --global user.name "Jan Novák"
git config --global user.email "jan.novak@example.com"
```

Upozornění: přepínač `--global` nastaví hodnoty pro všechny repozitáře daného uživatele v počítači.

### `git config --global init.defaultBranch`

Nastaví výchozí název větve u nově inicializovaných repozitářů. Git při `git init` může vypsat hint o výchozí větvi (`master`); hint lze ignorovat.

Syntaxe:

```bash
git config --global init.defaultBranch <název>
```

Příklad:

```bash
git config --global init.defaultBranch main
```

---

## 2. Zakládání repozitáře a commity

### `git init`

Inicializuje repozitář: řekne Gitu, aby začal sledovat projekt. Vytvoří skrytou složku `.git`, do které Git ukládá informace o změnách a verzích. Nezáleží na tom, zda je složka prázdná, nebo už obsahuje soubory.

Syntaxe:

```bash
git init
```

Příklad:

```bash
git init
```

Výstup:

```
Initialized empty Git repository in /home/example/repository/.git/
```

Upozornění: výchozí větev se může jmenovat `master`; lze ji změnit přes `git config --global init.defaultBranch <název>` nebo přejmenovat příkazem `git branch -m <název>`.

### `ls -la`

Není to příkaz Gitu, ale slouží k ověření, že vznikla skrytá složka `.git`. Vypíše i skryté soubory a složky.

Syntaxe:

```bash
ls -la
```

Příklad:

```bash
ls -la
```

### `git add`

Přidá změny do staging area, tedy připraví je k commitu. Díky staging area lze commitnout jen část změn (např. opravu chyby zvlášť od nové funkce).

Syntaxe:

```bash
git add soubor
git add .
```

Příklad:

```bash
git add index.html
git add .
```

Upozornění: `git add .` přidá všechny změny v aktuálním adresáři včetně podsložek.

### `git status`

Zobrazí stav repozitáře: které soubory byly změněny nebo jsou nové (před `git add`) a které jsou připravené k commitu (po `git add`).

Syntaxe:

```bash
git status
```

Příklad:

```bash
git status
```

### `git commit -m`

Zapíše změny ze staging area do historie projektu s krátkou zprávou (commit message).

Syntaxe:

```bash
git commit -m "zpráva"
```

Příklad:

```bash
git commit -m "Přidání nové funkce pro generování PDF"
```

Upozornění: commit message má jasně vystihovat změnu. Dobré příklady: "Oprava chybného zobrazení na mobilních zařízeních", "Optimized loading times". Špatné příklady: "Update", "asdf", "Bugfix", "Finální verze". Příliš rozsáhlý commit je lepší rozdělit na více menších.

---

## 3. Historie

### `git log`

Zobrazí všechny commity: hash, autora, datum a čas a commit message. Nejnovější commit je nahoře.

Syntaxe:

```bash
git log
```

Příklad:

```bash
git log
```

Výstup:

```
commit d2943f9113cb7240b359bd08af3b51a5d51fb8a5
Author: Váš Username <vasemail@example.com>
Date:   Mon Sep 16 12:50:00 2024 +0200

    Added new feature for customer login

commit 8a7b91cee1b3fd5aafd5838a2867dfedcd92f227
Author: Váš Username <vasemail@example.com>
Date:   Mon Sep 14 11:50:00 2024 +0200

    Initial commit
```

### `git log --oneline`

Zkrácený výpis historie: jeden commit na řádek, zkrácený hash a zpráva.

Syntaxe:

```bash
git log --oneline
```

Příklad:

```bash
git log --oneline
```

Výstup:

```
d2943f9: Added new feature for customer login
8a7b91c: Initial commit
```

---

## 4. Vzdálené repozitáře a SSH

Vzdálený repozitář (GitHub, GitLab) slouží jako záloha na internetu a umožňuje spolupráci. GitHub má největší komunitu a open-source projekty; GitLab navíc nabízí nástroje pro automatizaci testování, nasazování a správu životního cyklu softwaru (DevOps). Kurz se zaměřuje na GitLab.

Projekt lze na GitLabu vytvořit předem (tlačítko "New Project", získá se URL), nebo přidat remote přímo a GitLab projekt vytvoří při prvním `git push`.

### `git remote -v`

Zobrazí propojené vzdálené repozitáře. Pokud žádný není, výstup je prázdný.

Syntaxe:

```bash
git remote -v
```

Příklad:

```bash
git remote -v
```

Výstup:

```
origin	https://gitlab.com/vase-uzivatelske-jmeno/nazev-projektu.git (fetch)
origin	https://gitlab.com/vase-uzivatelske-jmeno/nazev-projektu.git (push)
```

### `git remote add origin`

Propojí lokální repozitář se vzdáleným. Vytvoří remote pojmenovaný `origin`, což je standardní název hlavního remote.

Syntaxe:

```bash
git remote add origin <url>
```

Příklad:

```bash
git remote add origin https://gitlab.com/vase-uzivatelske-jmeno/nazev-projektu.git
```

### `git push`

Nahraje lokální commity na vzdálený repozitář. První push nastaví upstream (větev a remote, do kterého se bude nahrávat); poté stačí `git push`.

Syntaxe:

```bash
git push -u origin <větev>
git push
```

Příklad:

```bash
git push -u origin master
git push
```

Celkový postup přidání změn:

```bash
git add .
git commit -m "popis změn"
git push
```

### `git pull`

Stáhne změny ze vzdáleného repozitáře do lokálního (změny mohli udělat jiní členové týmu nebo vy z jiného místa). Po nastavení upstreamu stačí `git pull`.

Syntaxe:

```bash
git pull
```

Příklad:

```bash
git pull
```

Upozornění: pokud se změny stažené z remote kříží s lokálními, může vzniknout merge conflict (viz sekce Konflikty).

### `git clone`

Stáhne celý projekt včetně historie a nastaví propojení s původním remote.

Syntaxe:

```bash
git clone <url>
```

Příklad:

```bash
git clone https://gitlab.com/url-repozitare.git
```

### SSH klíče

SSH oproti HTTPS přináší bezpečnost (není nutné zadávat heslo, nehrozí jeho odposlech), pohodlí (automatické připojení) a je profesionálním standardem. Po nastavení SSH stačí `git push` a `git pull` bez zadávání přihlašovacích údajů.

#### `ssh-keygen -t ed25519`

Vytvoří klíčový pár (soukromý a veřejný klíč). Na dotaz o umístění stačí potvrdit Enter (uloží se do `~/.ssh/`); heslo k soukromému klíči lze nechat prázdné.

Syntaxe:

```bash
ssh-keygen -t ed25519
```

Příklad:

```bash
ssh-keygen -t ed25519
```

Upozornění: soukromý klíč nikdy nesdílejte.

#### `cat .ssh/id_ed25519.pub`

Vypíše veřejný klíč (začíná `ssh-ed25519`). Ten se vloží do GitLabu: Edit profile, SSH Keys, Add new key, vložit klíč, zadat název a expiraci, Add key.

Syntaxe:

```bash
cat .ssh/id_ed25519.pub
```

Příklad:

```bash
cat ~/.ssh/id_ed25519.pub
```

Upozornění: vkládá se pouze veřejný klíč (soubor s příponou `.pub`). Klíč lze odebrat v GitLabu: Edit profile, SSH Keys, ikona koše, potvrdit.

#### `ssh -T git@gitlab.com`

Ověří spojení s GitLabem přes SSH. Při prvním připojení je potřeba potvrdit zadáním `yes`.

Syntaxe:

```bash
ssh -T git@gitlab.com
```

Příklad:

```bash
ssh -T git@gitlab.com
```

Výstup:

```
Welcome to GitLab, username!
```

#### Nastavení remote přes SSH

Nový remote přímo s SSH adresou:

```bash
git remote add origin git@gitlab.com:vase-uzivatelske-jmeno/nazev-repozitare.git
```

#### `git remote set-url`

Přepne existující remote z HTTPS na SSH (změní jeho URL).

Syntaxe:

```bash
git remote set-url origin <ssh-url>
```

Příklad:

```bash
git remote set-url origin git@gitlab.com:vase-uzivatelske-jmeno/nazev-repozitare.git
```

---

## 5. Větve

Větve umožňují vyvíjet nové funkce a opravovat chyby nezávisle na hlavní verzi. Typické využití: vývoj nové funkce (větev, implementace, po otestování merge do hlavní), oprava chyb a experimenty (když nápad nefunguje, větev se smaže).

Konvence pojmenování větví:

| Název | Použití |
| --- | --- |
| `feature/nova-funkce` | nová funkce |
| `bugfix/oprava-chyby` | oprava chyby |
| `hotfix/nutna-oprava` | rychlá oprava kritické chyby |
| `experiment/nova-myslenka` | testování nápadu |

### `git branch`

Zobrazí seznam všech větví; hvězdička označuje aktivní větev.

Syntaxe:

```bash
git branch
```

Příklad:

```bash
git branch
```

Výstup:

```
  bug/registration-fix
  feature/new-button
* master
```

### `git branch <název>`

Vytvoří novou větev. Do větve se tím nepřepne.

Syntaxe:

```bash
git branch <název>
```

Příklad:

```bash
git branch feature/new-button
```

### `git branch -m`

Přejmenuje aktuální větev, např. výchozí `master` na `main`.

Syntaxe:

```bash
git branch -m <název>
```

Příklad:

```bash
git branch -m main
```

### `git switch`

Přepne do jiné větve. Přepnutí lze ověřit příkazem `git branch`.

Syntaxe:

```bash
git switch <větev>
```

Příklad:

```bash
git switch feature/new-button
```

### `git branch -d` a `git branch -D`

Smaže větev. Malé `-d` smaže pouze již sloučenou větev; u nesloučených změn Git větev nesmaže. Velké `-D` smazání vynutí včetně nesloučených změn.

Syntaxe:

```bash
git branch -d <větev>
git branch -D <větev>
```

Příklad:

```bash
git branch -d feature/new-button
git branch -D experiment/nova-myslenka
```

Upozornění: `-D` je nevratné, přijdete o nesloučené změny.

### `git push -u origin <větev>`

Nahraje novou větev na vzdálený repozitář. Při prvním pushi nastaví upstream. Existenci větve lze ověřit v GitLabu.

Syntaxe:

```bash
git push -u origin <větev>
```

Příklad:

```bash
git push -u origin feature/new-button
```

### `git push origin --delete`

Smaže větev na vzdáleném repozitáři.

Syntaxe:

```bash
git push origin --delete <větev>
```

Příklad:

```bash
git push origin --delete feature/new-button
```

---

## 6. Merge a rebase

### `git merge`

Sloučí vedlejší větev do aktuální. Před sloučením musí být všechny změny commitnuté (`git add`, `git commit`) a je nutné nejprve přepnout na cílovou větev.

Syntaxe:

```bash
git switch <cílová-větev>
git merge <větev>
git merge <větev> -m "zpráva"
```

Příklad:

```bash
git switch master
git merge feature/cart -m "Merge feature/cart --> master"
```

Druhy sloučení:

- Fast-forward merge: hlavní větev nemá od vytvoření vedlejší větve nové commity; sloučení proběhne bez merge commitu.

```
Updating 34c3b34..a3d2f76
Fast-forward
 file1    | 4 ++--
 file2    | 3 ++-
 2 files changed, 5 insertions(+), 2 deletions(-)
```

- Recursive merge: obě větve mají vlastní commity, vytvoří se merge commit. Zprávu lze upravit v editoru nebo přepínačem `-m`.

```
Merge made by the 'recursive' strategy.
 file1.txt    | 4 ++--
 file2.txt    | 3 ++-
 2 files changed, 5 insertions(+), 2 deletions(-)
```

Upozornění: při sloučení může vzniknout merge conflict (viz další sekce).

### `git rebase`

Vezme commity aktuální větve a přehraje je na vrchol zadané větve, jako byste na nich začali pracovat až po posledních změnách. Výsledkem je čistší lineární historie bez merge commitů.

Syntaxe:

```bash
git rebase <větev>
```

Příklad:

```bash
git switch feature
git rebase master
```

Výstup:

```
First, rewinding head to replay your work on top of it...
Applying: váš první commit
Applying: váš druhý commit
```

Upozornění: rebase mění historii commitů, proto může na sdílených větvích způsobit problémy. Je vhodný pro vlastní větve před odesláním do hlavní větve. Může také vyvolat merge conflict.

---

## 7. Konflikty

Merge conflict nastane při slučování větví, které obsahují různé změny na stejném místě souboru. Typické situace:

1. Dva vývojáři upraví stejný řádek v souboru `main.py`.
2. Na větvi `feature-x` se vyvíjí funkce, na `master` byl mezitím proveden hotfix, který upravil stejný soubor.
3. Jedna větev soubor `old_feature.js` smazala, druhá ho upravila a přidala nové funkce.

Konflikt poznáte z výstupu `git merge` nebo `git pull`:

```bash
git merge feature-x
```

```
Auto-merging main.py
CONFLICT (content): Merge conflict in main.py
Automatic merge failed; fix conflicts and then commit the result.
```

### `git status` při konfliktu

Zobrazí konfliktní soubory v sekci "Unmerged paths" (např. "both modified: config"). Nabídne `git commit` po opravě, nebo `git merge --abort` pro zrušení sloučení.

Syntaxe:

```bash
git status
```

Příklad:

```bash
git status
```

### Úprava konfliktního souboru

Git do souboru vloží značky:

```
<<<<<<< HEAD
app_name=MyAwesomeApp
=======
app_name=MyAppV1
>>>>>>> feature/x
```

- `<<<<<<< HEAD` začíná změny z aktuální větve (např. master).
- `=======` odděluje obě verze.
- `>>>>>>> feature/x` ukončuje změny z větve, se kterou se slučuje.

Je potřeba ručně rozhodnout, zda zachovat jednu verzi, nebo zkombinovat obě, a všechny značky odstranit. Výsledek může být např. `app_name=MyAppV1`.

### Potvrzení vyřešeného konfliktu

Po úpravě souboru se změny přidají a commitnou.

Syntaxe:

```bash
git add .
git commit -m "zpráva"
```

Příklad:

```bash
git add .
git commit -m "Solved merge conflict: changed app name"
```

Upozornění: `git merge` není potřeba znovu spouštět, po commitu Git sloučení dokončí.

### `git merge --abort`

Zruší probíhající sloučení a vrátí repozitář do stavu před `git merge`.

Syntaxe:

```bash
git merge --abort
```

Příklad:

```bash
git merge --abort
```

---

## 8. GitLab a merge requesty

GitLab nabízí webové rozhraní: Issues (úkoly), Merge Requests (žádosti o sloučení, revize, schválení), Manage (oprávnění členů), Code (větve, historie commitů, soubory), Build (pipeline CI/CD) a Settings (oprávnění, jméno, CI/CD, přístupové tokeny).

Práce v GitLabu částečně probíhá v grafickém rozhraní, částečně pomocí již popsaných příkazů.

Web IDE: změny souborů přímo ve webovém prohlížeči. Postup: projekt, Edit, Web IDE, úpravy, Source Control, commit message, "Commit and push to 'master'". Po úpravách je potřeba lokálně spustit `git pull`.

Vytvoření větve v GUI: projekt, tlačítko +, New branch, název a zdrojová větev, Create branch. Všechny větve jsou vidět v Code, Branches.

Nahrání změn z lokálu na vzdálenou větev:

```bash
git switch nazev-vetve
git add .
git commit -m "Popis změn"
git push
```

Pokud vzdálená větev neexistuje, Git ji vytvoří s názvem lokální větve.

Synchronizace vzdálené větve s lokálním repozitářem:

```bash
git switch nazev-vetve
git pull
```

### Merge request (MR)

Merge request se liší od klasického merge tím, že umožňuje revizi a schválení před sloučením. Provádí se na GitLabu a může obsahovat zpětnou vazbu od týmu. Není to příkaz Gitu, ale funkce GitLabu.

Postup: projekt, Merge Requests, New merge request, výběr zdrojové a cílové větve (obvykle master nebo main), vyplnění názvu (ostatní pole jsou volitelná), Create merge request. Po kontrole se změny sloučí tlačítkem Merge.

Důležité volby:

- Delete source branch when merge request is accepted: po sloučení se smaže vedlejší větev (ve výchozím nastavení zaškrtnuto).
- Squash commits when merge request is accepted: commity z vedlejší větve se sloučí do jednoho, historie je čitelnější. V týmu na velkém projektu se doporučuje zachovat všechny commity, aby se chyba dala snadněji dohledat.

---

## Tabulka všech příkazů

| Příkaz | Popis |
| --- | --- |
| `git config --global user.name "Jméno"` | Nastaví jméno autora připojované ke všem commitům. |
| `git config --global user.email "email"` | Nastaví e-mail autora připojovaný ke všem commitům. |
| `git config --global init.defaultBranch <název>` | Nastaví výchozí název větve u nových repozitářů. |
| `git init` | Inicializuje repozitář a vytvoří skrytou složku `.git`. |
| `ls -la` | Vypíše i skryté soubory, tedy lze ověřit existenci složky `.git`. |
| `git add soubor` | Přidá konkrétní soubor do staging area. |
| `git add .` | Přidá všechny změny v aktuálním adresáři včetně podsložek do staging area. |
| `git status` | Zobrazí změněné, nové a ke commitu připravené soubory (a konfliktní soubory). |
| `git commit -m "zpráva"` | Zapíše změny ze staging area do historie se stručnou zprávou. |
| `git log` | Zobrazí kompletní historii commitů (hash, autor, datum, zpráva). |
| `git log --oneline` | Zobrazí historii commitů ve zkrácené podobě, jeden commit na řádek. |
| `git remote add origin <url>` | Propojí lokální repozitář se vzdáleným pojmenovaným `origin`. |
| `git remote -v` | Vypíše propojené vzdálené repozitáře. |
| `git push` | Nahraje lokální commity na vzdálený repozitář. |
| `git push -u origin <větev>` | Nahraje větev na remote a nastaví upstream. |
| `git pull` | Stáhne změny ze vzdáleného repozitáře do lokálního. |
| `git clone <url>` | Stáhne celý vzdálený projekt včetně historie a nastaví remote. |
| `ssh-keygen -t ed25519` | Vytvoří pár SSH klíčů (soukromý a veřejný). |
| `cat .ssh/id_ed25519.pub` | Vypíše veřejný SSH klíč, který se vkládá do GitLabu. |
| `ssh -T git@gitlab.com` | Ověří SSH spojení s GitLabem. |
| `git remote set-url origin <ssh-url>` | Změní URL existujícího remote, např. z HTTPS na SSH. |
| `git branch` | Zobrazí seznam větví a označí aktivní. |
| `git branch <název>` | Vytvoří novou větev. |
| `git branch -m <název>` | Přejmenuje aktuální větev. |
| `git switch <větev>` | Přepne do zadané větve. |
| `git branch -d <větev>` | Smaže pouze již sloučenou větev. |
| `git branch -D <větev>` | Vynuceně smaže větev včetně nesloučených změn. |
| `git push origin --delete <větev>` | Smaže větev na vzdáleném repozitáři. |
| `git merge <větev>` | Sloučí zadanou větev do aktuální větve. |
| `git merge <větev> -m "zpráva"` | Sloučí větev a nastaví zprávu merge commitu. |
| `git rebase <větev>` | Přehraje commity aktuální větve na vrchol zadané větve a vytvoří lineární historii. |
| `git merge --abort` | Zruší probíhající sloučení, např. při merge conflict. |
