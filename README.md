# Profesjonalne Repozytorium Projektowe - Linux & Bash & LaTeX

## 1. Cel Projektu
Głównym celem niniejszego projektu jest praktyczne zastosowanie wiedzy z zakresu systemów operacyjnych Linux, automatyzacji zadań przy użyciu skryptów Bash, profesjonalnego składu tekstu w systemie LaTeX oraz zaawansowanego zarządzania wersjami w systemie Git. Repozytorium stanowi cyfrowe portfolio dokumentujące umiejętności techniczne zdobyte podczas laboratoriów.

## 2. Struktura Repozytorium
Projekt został zorganizowany w sposób przejrzysty, zgodnie z wymaganiami technicznymi[cite: 15, 16]:

* **bash/**: Zawiera narzędzia automatyzacji procesów.
    * `classification/`: Skrypt do inteligentnego sortowania plików na podstawie rozszerzeń
    * `duplicates/`: Narzędzie do wykrywania i interaktywnego usuwania duplikatów plików.
* **latex/**: Dokumentacja techniczna i materiały dydaktyczne.
    * `script/`: Połączone materiały dla studentów w formie jednego dokumentu PDF.
    * `instruction/`: Profesjonalna instrukcja instalacji systemu Ubuntu na maszynie wirtualnej


## 3. Instrukcja Obsługi

### Kompilacja Dokumentów LaTeX
Aby wygenerować pliki PDF z dokumentów źródłowych:
1. Przejdź do wybranego katalogu (np. `latex/script/`).
2. Uruchom kompilator: `pdflatex main.tex`.
3. Proces powtórz dwukrotnie, aby poprawnie wygenerować spisy treści.

### Uruchamianie Skryptów Bash
Przed uruchomieniem upewnij się, że pliki mają uprawnienia do wykonywania (`chmod +x nazwa_skryptu.sh`).
* **Sortowanie**: `./sortuj.sh [opcjonalny_katalog_wyjściowy]`.
* **Duplikaty**: `./znajdz_duplikaty.sh` – postępuj zgodnie z instrukcjami wyświetlanymi na ekranie.
## 4. Cykl Pracy (Git Flow)
Repozytorium jest zarządzane zgodnie z zasadami profesjonalnego przepływu pracy:
* **main**: Gałąź chroniona, zawierająca wyłącznie stabilne wersje ("kamienie milowe").
* **develop**: Gałąź robocza, na której odbywał się cały proces deweloperski.
* **Pull Requests**: Zmiany były integrowane poprzez system recenzji i zatwierdzania Pull Requestów.
