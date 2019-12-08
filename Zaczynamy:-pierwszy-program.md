# Pierwsze kroki
## Instalacja środowiska
Zanim zaczniemy kodować musimy zainstalować na naszym komputerze odpowiednie programy:
- interpreter języka Python (wraz z potrzebnymi bibliotekami - opcjonalnie) 
- zintegrowane środowisko programistyczne (ang. integrated development environment, IDE, <br>w naszym przypadku będzie to IDLE).

Interpreter wraz ze środowiskiem można pobrać z oficjalnej strony https://www.python.org/. Warto zwrócić uwagę na to, że istnieją dwie wersje języka Python: 2 i 3. Pomiędzy nimi są zasadnicze różnice, znacznie większe niż tylko numerek przy nazwie. Aktualnie rozwijaną wersją jest wersja 3.x i to właśnie jej dotyczy ten poradnik. Od stycznia 2020 wersja 2.x przestanie być wspierana, a tym samym uaktualniana.

Aby pobrać interpreter przechodzimy w zakładkę "Downloads" i wybieramy "Download Python 3.x" (obecnie najbardziej aktualną wersją jest wersja 3.8.0).
![](https://github.com/majsylw/Introduction-to-programming-in-python/blob/master/screens/screenshot.png)
Jeśli szukasz innych wersji, wystarczy zjechać w dół strony i wybrać odpowiednią.
![](https://github.com/majsylw/Introduction-to-programming-in-python/blob/master/screens/releases.png)

Następnie przechodzimy przez proces instalacji.

## Uruchomienie powłoki Pythona (python shell)
Korzystając ze zintegrowanego środowiska programistycznego IDLE możemy pracować w trybie interaktywnym oraz skryptowym.
Działając w trybie interaktywnym mamy do czynienia z powłoką Pythona (python shell).
![](https://github.com/majsylw/Introduction-to-programming-in-python/blob/master/screens/shell.png)
Tryb interaktywny jest użyteczny podczas testowania kodu, ale wpisywane polecenia nie będą zapisane jako program. Aby zapisać nasz kod musimy utworzyć skrypt, czyli plik z rozszerzeniem *.py. W tym celu z menu głównego wybieramy "File", a następnie "New file" (lub kilkamy kombinację Ctrl+N).

Wpiszmy następujący kod w nowo utworzony plik:
```python
def main():
    print("Witaj świecie!")
main()
```
i zapiszmy go (albo wybierając kolejno File -> Save lub kombinację klawiszową Ctrl+S) jako '''witaj_swiecie.py'''.
![](https://github.com/majsylw/Introduction-to-programming-in-python/blob/master/screens/script.png)


