# Uživatelská dokumentace
## Popis
LongNumber class podporující základní operace s nezápornými celými čísly. Využívá reziduálních vektorů které zrychlují operace sčítání, odčítání a násobení.Bohužel nevýhodou je převedení čísla z pro člověka čitelného tvaru a zpět avšak operace samotné by měli být rychlé při správném zvolení vzájemně nesoudělných čísel využívaných pro modulární aritmetiku. Podrobnosti viz Donald Knuth: Seminumerical algorithms (The Art of Computer Programming, Volume 2).

## Konstrukce objektu
#### 1. `new LongNumber(string bigNum)`
bigNum je číslo menší než 2^68. Do primes se definují základní předdefinované hodnoty

#### 2. `new LongNumber(string bigNum, List<long> primes)`
bigNum je číslo odpovídající zvolenenému rozmezí při volbě navzájem nesoudělných čísel zvolených v listu primes.
primes by se měla volit na základě principů modulární aritmetiky viz Donald Knuth: Seminumerical algorithms (The Art of Computer Programming, Volume 2).

## Metody
* `ToString()` = navrátí hodnotu velkého čísla ve formátu `string`(pomalejší)
* `ToBigInteger()` = navrátí hodnotu velkého čísla ve formátu `BigInteger` ze `System.Numerics` (rychlejší)

### Standartní operace
* `LongNumber a + LongNumber b` = a+b
* `LongNumber a - LongNumber b` = a-b
* `LongNumber a \* LongNumber b` = a*b
* `LongNumber a / LongNumber b` = a/b
* `Power( LongNumber number, int exponent)` = number^exponent 