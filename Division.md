# `public static LongNumber operator /(LongNumber numerator, LongNumber nominator)`
##  Popis
Celočíselně vydělí `numerator` pomocí `nominator`

## Algoritmus
Pomocí [[StringNumAddition|StringNumAddition]] se přidává x-krát `nominator`, dokud [[IsGreaterOrEqual|IsGreaterOrEqual]] neurčí, že výsledný součet je větší než numerator, počet x je pak výsledkem