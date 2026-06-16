# DevOps_11_Static_and_Dynamic_code_analysis
Repozitoř k 11. lekci

# DevOps Úkol 11: Statická analýza kódu (SAST) pomocí nástroje Bandit

Tento repozitář obsahuje řešení domácího úkolu zaměřeného na zavedení bezpečnostních principů DevSecOps. Pomocí nástroje Bandit provádíme statickou analýzu zdrojového kódu aplikace v Pythonu a integrujeme tuto kontrolu přímo do CI/CD pipeline.

## 🎯 Cíle projektu
* Instalace a konfigurace bezpečnostního nástroje Bandit v lokálním prostředí (RHEL10).
* Provedení statické analýzy (SAST) nad ukázkovou zranitelnou aplikací `app.py`.
* Vygenerování přehledného reportu zranitelností pro kontrolu.
* Automatizace testování v CI/CD pipeline pomocí GitHub Actions (volitelná část).
* Nastavení Security Gate – pipeline se automaticky přeruší, pokud kód obsahuje chyby s vysokou závažností (High Severity).

## 📂 Struktura projektu
Projekt je rozdělen do následujících stavebních kamenů:

* `app.py` - Ukázková Flask microservice, která záměrně obsahuje bezpečnostní chyby (OWASP Top 10) pro demonstraci SAST.
* `bandit_report.txt` - Výstupní lokální report vygenerovaný nástrojem Bandit obsahující detailní přehled nalezených chyb.
* `.gitignore` - Konfigurace pro Git zajišťující, že se do repozitáře neodesílají pomocné soubory mezipaměti (`__pycache__`) ani lokální bezpečnostní reporty.
* `.github/workflows/sast.yml` - Definice automatizované pipeline pro GitHub Actions, která spouští bezpečnostní scan při každém pushi.

## 🚀 Návod k použití

### 1. Prerekvizity
* Spuštěná virtuálka s **RHEL10**.
* Nainstalovaný Python 3.
* Přístup přes SSH (MobaXterm nebo VS Code).

### 2. Lokální spuštění analýzy
Vytvoření a aktivace virtuálního prostředí:
```bash
python3 -m venv .venv
source .venv/bin/activate
```
Instalace nástroje Bandit:
```Bash
pip install --upgrade pip
pip install bandit
```
Spuštění statického scanu a uložení výsledku do textového souboru:
```Bash
bandit -r app.py -o bandit_report.txt -f txt
```

### 3. Integrace do CI/CD (GitHub Actions)
Pipeline je navržena tak, aby propustila drobné nedostatky, ale okamžitě zafungovala jako stopka v případě vážného ohrožení. Spuštění scanu v pipeline s filtrem na kritické chyby:

```Bash
# Prepinac -lll zaruci selhani s exit code 1 pouze u chyb High Severity
bandit -r . -lll
```

## Bezpečnost
Nástroj Bandit v aplikaci úspěšně identifikoval a zablokoval kritické zranitelnosti (High Severity), jako jsou použití zranitelného modulu subprocess s shell=True (Command Injection), kryptograficky prolomený hash hashlib.md5 a zapnutý Flask debug režim v produkčním prostředí.