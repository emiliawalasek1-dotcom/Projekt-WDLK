#!/bin/bash

# Ustawienie katalogu wejściowego
INBOX="inbox"

# 2.4.1 Dynamiczny katalog wyjściowy: użycie drugiego argumentu lub domyślnie "classified/"
# Konstrukcja ${2:-"classified"} przypisuje wartość domyślną, gdy argument nie jest podany[cite: 71, 72, 73].
OUTDIR=${2:-"classified"}

# Sprawdzenie czy katalog wejściowy istnieje
if [ ! -d "$INBOX" ]; then
    echo "Błąd: Katalog wejściowy '$INBOX' nie istnieje."
    exit 1
fi

# Tworzenie katalogu wyjściowego, jeśli nie istnieje
mkdir -p "$OUTDIR"

# Iteracja po plikach w katalogu inbox
for file in "$INBOX"/*; do
    if [ -f "$file" ]; then
        # Pobranie rozszerzenia pliku
        ext="${file##*.}"
        
        # Tworzenie podkatalogu dla danego rozszerzenia wewnątrz OUTDIR
        mkdir -p "$OUTDIR/$ext"
        
        # 2.4.1 Zamiana kopii na przenoszenie (mv zamiast cp)[cite: 69].
        # Zapewnia to, że pliki nie pozostają w inbox/[cite: 70].
        mv "$file" "$OUTDIR/$ext/"
        
        echo "Przeniesiono: $(basename "$file") -> $OUTDIR/$ext/"
    fi
done

echo "Klasyfikacja zakończona pomyślnie."
