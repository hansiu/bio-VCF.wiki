# 21-28.XI
## Programistyczne początki:  
### Wklejenie pyVCF do biopythona (Zosia, Zofia, Hania):  
* Hania: pliki i foldery z funkcjami, __init__.py w bioVCF/Bio/VCF +
* Zofia: skrypty w bioVCF/Scripts/VCF +/-
* Zosia: dane do testów w bioVCF/Tests/VCF i plik testujący test_VCF.py w bioVCF/Tests  +/-

to trzeba z nimi zrobić:  
* poprawki strukturalne - zrobienie tego wg schematu biopythonowego (na np. przykładzie Entrez)
* stestowanie czy działa z biopythonem (python3 setup.py build, install, test; następnie from Bio import VCF i próby)
* ogarnięcie co to wszystko robi
* jak starczy czasu dokumentacja

### Zmiana istniejącego fetcha (Agnieszka i Karolina): +  
* stestowanie czy intersect z pyBedTools działa z plikami .tbi
* jeśli nie - tworzenie BED z jednym regionem podanym i intersect w ten sposób
* (sprawdzenie czy pyVCF jest gdzie indziej zależny od pysama - jak nie, to pozbycie się go)
* dodanie zależności od pyBedTools (import)
* napisanie wieloregionowego fetcha przy pomocy pyBedTools
* tłumaczenie GFF na BED
* przy podawaniu fetchowi GFF opcja np. feature='exon' czy ich lista -> wtedy najpierw filtrowanie GFF, a potem tłumaczenie na BED
* rozwinięcie fetcha na działanie na: podany region (+ plik .tbi /BED z jednym regionem), listę regionów ([region1,region2,region3]), filtrowanie przez BED i GFF

Podział fetcha na podfunkcje:

* fetch na bed + vcf - Karolina +

* fetch na gff + vcf - Agnieszka +

- do sprawdzenia: działanie pybedtools z .tbi; strumieniowanie i obługa baz danych wraz

__--> tu możliwa obsuwa o tydzień, bo dużo niewiadomych - coś może się nagle okazać <--__  

# 28.XI-5.XII
podstawienie nowego fetcha do wciągniętego pyVCF, z zależnościami odpowiednimi - zrobione

TESTY c.d: (Zosia)
* kontynuacja zeszłego tygodnia

SKRYPTY c.d: (Zofia)
* kontynuacja zeszłego tygodnia

FETCH c.d: (Agnieszka)
* testy nowego fetcha
* fetch na streamach zrobienie, test działania i możliwości

HAP  (? Karolina, Hania?):
* przykładowe pliki
* badanie struktury
* parser prosty
* zwracanie podstawowych informacji z pliku


# 5-12.XII
rozwijanie parsera do haplotypów (więcej opcji (__eq__ itp), writer)
funkcje do haplotypów
wsparcie dla baz - początek
skrypty cd.
fetch testy
(+ obsługa metadanych w wolnej chwili)

# 12-19.XII
wsparcie dla baz kontynuacja
haplotypy początek
(+ obsługa metadanych w wolnej chwili)

# 19-26.XII
haplotypy kontynuacja
(+ obsługa metadanych w wolnej chwili)

# 26.XII-2.I

# 2-9.I

# 9-16.I