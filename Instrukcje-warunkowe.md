W programie często musimy obsłużyć następujący scenariusz: wykonać kod, ale tylko pod jakimś warunkiem, w przeciwnym wypadku albo nie robić nic, albo wręcz wykonać zupełnie odmienny kod. W tym celu stworzono instrukcje warunkowe.

## Instrukcja warunkowa if

W języku python instrukcja warunkowa ma postać:

```python
if warunek:
    instrukcja1
    instrukcja2
    ...
```
Warunek występuje bezpośrednio po instrukcji sterującej ```if``` i nie jest zamknięty w okrągłych nawiasach (w przeciwności do większości języków programowania), po nim następuje znak ```:```. W pythonie instrukcje znajdujące się w instrukcji warunkowej są wcięte, tak już wspominałam o tym w przypadku pierwszej lekcji. Oczywiście tworząc warunek możemy korzystać ze wszystkich dobrodziejstw jakie stwarzają operatory porównania oraz logiczne, które przedstawiłam w przypadku wcześniejszych lekcji.

Zobaczmy tę konstrukcje na prostym przykładzie:
```python
wiek = 37
if wiek >= 18:
    print("W Polsce ta osoba jest pełnoletnia!")
## W Polsce ta osoba jest pełnoletnia!
```

Sprawdźmy jeszcze co się stanie się, gdy warunek nie zostanie spełniony:

```python
wiek = 10
if wiek >= 18:
    print("W Polsce ta osoba jest pełnoletnia!")
## Nie zostanie wypisane nic
```

## Instukcja if...else
Co, gdy chcemy wykonać pewien kod, gdy warunek nie jest spełniony? Wtedy z pomocą przychodzi nam słowo kluczowe else:

```python
if warunek:
    instrukcja1
    instrukcja2
else: # kod poniżej wykona się, gdy warunek nie będzie spełniony
    instrukcja3
    instrukcja4
```

Teraz możemy rozbudować nasz wcześniejszy program:
```python
wiek = 15
if wiek >= 18:
    print("W Polsce osoba jest pełnoletnia!")
else:
    print("W Polsce osoba jest niepełnoletnia!")
## W Polsce osoba jest niepełnoletnia!
```

## Instrukcja if...elif..else
Jednak to jeszcze nie koniec! W języku Python, w przeciwności do innych języków programowania, istnieje specjalna konstrukcja, gdy chcemy obsługiwać więcej, niż 3 przypadki:
```python
if warunek:
    instrukcja1
    instrukcja2
elif warunek2: # gdy warunek nieprawdziwy, sprawdz warunek2
    instrukcja3
    instrukcja4
elif warunek3: #gdy warunek2 nieprawdziwy, sprawdz warunek3
    instrukcja5
    instrukcja6
else: #gdy zaden z warunkow nie byl prawdziwy
    instrukcja7
    instrukcja8
```

Rozbudujmy jeszcze bardziej nasz przykład:
```python
wiek = 15
if wiek >= 18:
    print("Ta osoba może pić alkohol.")
elif wiek >= 14:
    print("Ta osoba może wyrobi prawo jazdy kategorii AM.")
else:
    print("Owa osoba nie może pić alkoholu ani wyrobić prawa jazdy kategorii AM")
## Ta osoba może wyrobi prawo jazdy kategorii AM.
```