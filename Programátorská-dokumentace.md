# LongNumber class
## Popis
Class podporující základní operace s nezápornými celými čísly. Fungující na základě modulární aritmetiky viz Donald Knuth: Seminumerical algorithms (The Art of Computer Programming, Volume 2). 


## Konstrukce nového objektu třídy
#### 1. `new LongNumber(string bigNum)`
bigNum je číslo menší než 2^68. Do primes se definují základní předdefinované hodnoty

#### 2. `new LongNumber(string bigNum, List<long> primes)`
bigNum je číslo odpovídající zvolenenému rozmezí při volbě navzájem nesoudělných čísel zvolených v listu primes.
primes by se měla volit na základě principů modulární aritmetiky viz Donald Knuth: Seminumerical algorithms (The Art of Computer Programming, Volume 2).
### Algoritmus 
Při konstrukci se nejdříve načtou `primes` do lokální proměnné `_primes`, pomocí nichž se následně vydělí `bigNum` za využití `StringModulo` z jejíchž výsledků se následně vytvoří `_vector`.
## Obsah
### Hodnoty
* [[_primes|_primes]]
* [[_vector|_vector]]

### Metody
#### Veřejné
* [[ToBigInteger|ToBigInteger]]
* [[ToString|ToString]]
* [[Power|Power]]
##### Operátory
* [[+|Addition]]
* [[-|Subtraction]]
* [[\*|Multiplication]]
* [[/|Division]]

#### Privátní
* [[LongModulo|LongModulo]]
* [[StringModulo|StringModulo]]
* [[StringNumAddition|StringNumAddition]]
* [[IsGreaterOrEqual|IsGreaterOrEqual]]
