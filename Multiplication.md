# `public static LongNumber operator *(LongNumber num1, LongNumber num2)`
##  Popis
Vynásobí po složkách vektory `num1` s `num2`

## Algoritmus
Metoda má uvnitř sebe `static string Multiply(string num1, string num2)` která vynásobí dvě velká čísla mezi sebou. Tuto funkci násobení využije pro vynásobení dvou odpovídajících složek na které je poté aplikováno [[StringModulo|StringModulo]] kde tento zbytek po dělení příslušnou hodnotou z [[_primes|_primes]] a uloží se do nového čísla, které je poté vráceno jako výsledek.

## Využití
* [[Power|Power]]