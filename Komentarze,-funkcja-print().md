Skoro pierwsze kroki mamy już za sobą i umiemy uruchomić samodzielnie napisany skrypt, przyszedł czas na poszerzenie wiedzy. Będzie to podstawa, na której będziemy później bazować budując dalsze, bardziej skomplikowane programy.

## Komentarze
Jednak zanim poznamy masę konkretnych instrukcji, porozmawiajmy o komentarzach. Komentarz jest wydzielonym fragmentem tekstu, który nie jest interpretowany przez interpreter języka Python. Ma on służyć jedynie człowiekowi, aby kod był czytelniejszy. Zazwyczaj jest to skomentowanie mniej oczywistych partii kodu, pewnego rodzaju notatka informująca czym jest dana zmienna, do czego konkretna partia służy, cz po prostu wyłączamy fragment kodu, którego aktualnie nie chcemy wykonywać.

W języku Python mamy dwa podstawowe rodzaje komentarzy: jedno- oraz wielowierszowe. Te pierwsze zaczynamy znakiem #. Od tego znaku aż do końca wiersza kod nie jest interpretowany. Dodatkowo między znakiem # a komentarzem zwyczajowo zostawiamy odstęp (spację), aby podnieść czytelność programu.

'''python
# funkcja główna programu
def main():
    print("Witaj świecie!") # ta funkcja wypisuje napis
    # wiersz poniżej wczytuje dane z klawiatury
    pobrany_napis = input()
    print("Twój napis to: " + pobrany_napis)

# uruchomienie funkcji głównej
main()
'''

W przypadku komentarzy wielowierszowych korzystamy z trzech znaków " lub ', czyli odpowiednio """ lub '''. Tak naprawdę zapis ten tworzy długi napis/łańcuch znaków, ale o tym jeszcze będziemy się uczyć później.

'''python
"""
Tutaj następuje obszerne wyjaśnienie funkcji main().
Przyjmowane parametry: żadne
Wartość zwracana: żadna
"""
def main():
    print("Witaj świecie!")
    pobrany_napis = input()
    print("Twój napis to: " + pobrany_napis)

main()
'''

Oczywiście możemy w ramach jednego kodu źródłowego dowolnie używać na przemian obu typów komentarzy.

# Funkcja print
