Celem projektu jest stworzenie biblioteki do pakietu Biopython umożliwiającej obróbkę danych o wariantach sekwencji genomowych oraz przetwarzanie danych nt. wariantów pobranych z internetowych baz danych.
Istotnymi elementami dla oceny projektu będą:
* Zaprojektowanie struktur danych do przechowywania samych wariantów i plików VCF w różnych wersjach formatu
* Obsługa metadanych – źródło pliku, wersja itp.
* Wsparcie dla co najmniej 2 internetowych bibliotek wariantów: 1001 genomes i jakaś większa, bardziej ogólna baza (np. DbSNP)
* Integracja z pakietem biopython (automatyczne testy, dokumentacja, struktura katalogów)
* Wsparcie dla operacji na plikach z wariantami i plikach z przedziałami genomowymi (BED i GFF)
* Wsparcie dla strumieniowego przetwarzania dużych plików (operacje typu filtrowanie bez zapisywania na dysku)

------------

1. Będziemy korzystać w projekcie z kilku pakietów: Biopython, pyVCF, pyBedTools i bcbio-gff (?). Będziemy rozwijać kod Biopythona, który jest zaciągniety w zależności od głównego repozytorium biopythona.  Do pakietu Biopython zaciągniemy w aktualnej na teraz wersji pakiet pyVCF. Pakiety pyBedTools i bcbio-gff (?) będą importowane (zależności).

2. Dodamy funkcjonalność integrującą dane pochodzące z plików w formatach: VCF, BED i GFF, umożliwiającą np. analizę SNP występujących w określonych obszarach exonów.

3. Wykorzystamy formatowanie z plików GFF do plików BED.

4. Zmodyfikujemy funkcję 'fetchowania' pakietu pyVCF, rezygnując z biblioteki pysam, a korzystając z funkcjonalności pakietu pyBedTools, umożliwiającego wybieranie obszarów i feature'sów z plików VCF w połączeniu z BED/GFF.

5. Wprowadzimy możliwość korzystania z 2 baz danych udostępniających pliki VCF, BED oraz GFF: 1001 genomes, dbSNP.

6. Stworzymy moduł do konstrukcji haplotypów na podstawie SNPs dostępnych w plikach VCF.