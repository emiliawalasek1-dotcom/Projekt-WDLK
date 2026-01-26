# Profesjonalne Repozytorium Projektowe - Linux & Bash & LaTeX

## 1. Cel Projektu
[cite_start]Głównym celem niniejszego projektu jest praktyczne zastosowanie wiedzy z zakresu systemów operacyjnych Linux, automatyzacji zadań przy użyciu skryptów Bash, profesjonalnego składu tekstu w systemie LaTeX oraz zaawansowanego zarządzania wersjami w systemie Git[cite: 10]. [cite_start]Repozytorium stanowi cyfrowe portfolio dokumentujące umiejętności techniczne zdobyte podczas laboratoriów[cite: 11].

## 2. Struktura Repozytorium
[cite_start]Projekt został zorganizowany w sposób przejrzysty, zgodnie z wymaganiami technicznymi[cite: 15, 16]:

* [cite_start]**bash/**: Zawiera narzędzia automatyzacji procesów[cite: 17].
    * [cite_start]`classification/`: Skrypt do inteligentnego sortowania plików na podstawie rozszerzeń[cite: 66, 67].
    * [cite_start]`duplicates/`: Narzędzie do wykrywania i interaktywnego usuwania duplikatów plików[cite: 74].
* [cite_start]**latex/**: Dokumentacja techniczna i materiały dydaktyczne[cite: 23].
    * [cite_start]`script/`: Połączone materiały dla studentów w formie jednego dokumentu PDF[cite: 51].
    * [cite_start]`instruction/`: Profesjonalna instrukcja instalacji systemu Ubuntu na maszynie wirtualnej[cite: 57, 61].



## 3. Instrukcja Obsługi

### Kompilacja Dokumentów LaTeX
Aby wygenerować pliki PDF z dokumentów źródłowych:
1. Przejdź do wybranego katalogu (np. `latex/script/`).
2. Uruchom kompilator: `pdflatex main.tex`.
3. [cite_start]Proces powtórz dwukrotnie, aby poprawnie wygenerować spisy treści[cite: 53, 64].

### Uruchamianie Skryptów Bash
Przed uruchomieniem upewnij się, że pliki mają uprawnienia do wykonywania (`chmod +x nazwa_skryptu.sh`).
* [cite_start]**Sortowanie**: `./sortuj.sh [opcjonalny_katalog_wyjściowy]`[cite: 71].
* [cite_start]**Duplikaty**: `./znajdz_duplikaty.sh` – postępuj zgodnie z instrukcjami wyświetlanymi na ekranie[cite: 76, 79].

## 4. Cykl Pracy (Git Flow)
[cite_start]Repozytorium jest zarządzane zgodnie z zasadami profesjonalnego przepływu pracy[cite: 28]:
* [cite_start]**main**: Gałąź chroniona, zawierająca wyłącznie stabilne wersje ("kamienie milowe")[cite: 30].
* [cite_start]**develop**: Gałąź robocza, na której odbywał się cały proces deweloperski[cite: 31, 37].
* [cite_start]**Pull Requests**: Zmiany były integrowane poprzez system recenzji i zatwierdzania Pull Requestów[cite: 38, 41, 43].
