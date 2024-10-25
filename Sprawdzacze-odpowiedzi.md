# O sprawdzaczach odpowiedzi

## Czym są sprawdzacze odpowiedzi?

Sprawdzacze odpowiedzi są różnymi sposobami sprawdzania poprawności odpowiedzi przez NanoQuiz Java Edition. Na przykład, mogą wymagać poprawności wielkich/małych liter lub akceptować wiele różnych odpowiedzi.

## Jak używać sprawdzaczy odpowiedzi?

### Format

Aby wybrać sprawdzacz odpowiedzi, należy wpisać jego nazwę w nawiasach przed odpowiedzią. Gdy sprawdzacz odpowiedzi nie zostanie poprawnie ustawiony, zostanie użyty domyślny sprawdzacz ([`ci`](#ci-case_insensitive)).

```
pytanie
(sprawdzacz)odpowiedź
```

### Przykłady

Poniższe pytanie pozwala używać zarówno wielkich i małych liter.

```
Jak nazywał się pierwszy król Polski?
Bolesław Chrobry
```

To pytanie wymaga poprawności wielkich/małych liter:

```
Jak nazywał się pierwszy król Polski?
(cs) Bolesław Chrobry
```

Zwróć uwagę na to, że między deklaracją sprawdzacza a odpowiedzią jest spacja. Jest to dozwolone w przypadku większości sprawdzaczy, jednak nie wszystkich (np. [`literal`](#literal)). Jeśli go użyjesz w ten sposób, będzie on wymagał od użytkownika wpisania spacji na początku odpowiedzi. Jeśli nie jest to pożądane zachowanie, należy pominąć spację.

```
Jak nazywał się pierwszy król Polski?
(literal)Bolesław Chrobry
```


# Rodzaje sprawdzaczy odpowiedzi

## Sprawdzacze proste

Sprawdzacze proste sprawdzają odpowiedź według prostych zasad.

### `ci` (`case_insensitive`)
Jest to domyślny sprawdzacz. Zostanie on użyty, jeśli nie zostanie podany żaden inny.
Nie zwraca on uwagi na wielkie litery ani spacje na początku i końcu odpowiedzi.

```
Jak nazywa się nauka zajmująca się badaniem DNA?
genetyka
```

```
O jakim programie jest mowa w tym poradniku?
(ci) NanoQuiz
```

### `cs` (`case_sensitive`)
Ten sprawdzacz zwraca on uwagę na wielkie litery, ale nie zwraca uwagi na spacje na początku i końcu odpowiedzi.

```
Jak nazywał się dowódca 1. Dywizji Pancernej?
(cs) generał Stanisław Maczek
```

### `literal`
Ten sprawdzacz wymaga, aby odpowiedzi dokładnie się zgadzały. Oznacza to, że muszą się zgadzać również wszystkie spacje, dlatego należy pamiętać, aby nie zostawiać spacji po jego nazwie.

```
Kto stworzył NanoQuiz?
(literal)cat24a
```

```
Wpisz dwie spacje:
(literal)  
```


## Sprawdzacze złożone
Są to sprawdzacze modyfikujące działanie innych sprawdzaczy.

### `multi` (`multiple`)
Pozwala na ustalenie wielu poprawnych odpowiedzi. Odpowiedzi te mogą zawierać dodatkowe sprawdzacze. Odpowiedzi należy oddzielić średnikiem (`;`). Jeśli przed odpowiedzią jest spacja, zostanie usunięta (ale tylko jedna).

```
Jak nazywa się siła oddziaływania między ziemią a przedmiotem?
(multi) siła grawitacji; grawitacja
```

```
Jaka instrukcja tworzy pętlę w języku programowania Python?
(multi) (literal)while; (literal)for
```

### `renamed`
Zmienia odpowiedź widoczną na ekranie błędu. Należy podać odpowiedź widoczną na ekranie błędu, średnik, sprawdzaną odpowiedź.

```
Wpisz spację:
(renamed) <SPACJA>; (literal) 
```

```
Jakie liczby wymyślił Leonard Euler?
(renamed) zespolone lub urojone; (multi) zespolone; urojone
```

### `umlaut`
Pozwala wpisywać `A:U:O:` zamiast `ÄÜÖ`. Szczególnie przydatne w przypadku zadań z niemieckiego. Jeśli nie zostanie podany żaden dodatkowy sprawdzacz odpowiedzi, zostanie użyty [`cs`](#cs-case_sensitive).

```
Przetłumacz na niemiecki: wiatrak
(umlaut) Windmühle
```

```
Przetłumacz na niemiecki: wiatrak
(umlaut) Windmu:hle
```