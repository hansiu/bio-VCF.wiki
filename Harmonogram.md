# 21-28.XI
## Programistyczne początki:  
### Wklejenie pyVCF do biopythona (dwie/trzy osoby):  
* pliki i foldery z funkcjami, __init__.py do bioVCF/Bio/VCF
* skrypty (jeśli są) do bioVCF/Scripts/VCF
* dane do testów istniejące i zebrane nowe do bioVCF/Tests/VCF
* plik testujący test_VCF.py do bioVCF/Tests
* poprawki strukturalne

### Zmiana istniejącego fetcha (dwie osoby):  
* stestowanie czy intersect z pyBedTools działa z plikami .tbi
* jeśli tak - wywalenie pysamowego fetcha, jeśli nie - wymyślenie innego rozwiązania bądź zrobienie fetcha zależnego od pliku
* (sprawdzenie czy pyVCF jest gdzie indziej zależny od pysama - jak nie, to pozbycie się go)
* dodanie zależności od pyBedTools
* napisanie wieloregionowego fetcha przy pomocy pyBedTools
* tłumaczenie GFF na BED
* rozwinięcie fetcha na działanie na: podany region (+ plik .tbi (?)), listę regionów (?), filtrowanie przez BED i GFF

__--> tu możliwa obsuwa o tydzień, bo dużo niewiadomych - coś może się nagle okazać <--__

# 28.XI-5.XII
podstawienie nowego fetcha do wciągniętego pyVCF, z zależnościami odpowiednimi, stestowanie na znalezionych plikach już.
poprawki
streamy
fetch na streamach - test działania i możliwości

# 5-12.XII
wsparcie dla baz - początek
haplotypy początek
(+ obsługa metadanych w wolnej chwili)

# 12-19.XII
wsparcie dla baz kontynuacja
haplotypy kontynuacja
(+ obsługa metadanych w wolnej chwili)

# 19-26.XII
(+ obsługa metadanych w wolnej chwili)

# 26.XII-2.I

# 2-9.I

# 9-16.I