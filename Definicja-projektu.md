

### Modelowanie systemu obsługi masowej 


Należy opracować komputerowy model systemu obsługi masowej. Model będzie zbudowany z następujących elementów: 

* modułów przetwarzających odpowiedników serwerów, przetwarzających określone zadania. Moduły przetwarzające będą scharakteryzowane liczbą jednostek przetwarzających (liczba procesorów / rdzeni) oraz wydajnością (czasem przetwarzania zadania).
* kontrolerów - określających przepływ zadań pomiędzy różnymi modułami przetwarzającymi,
* zadań, które są realizowane przez system, Zadania posiadają atrybut określający rodzaj (typ) zadania, który ma wpływ na jego obsługę przez system. 



Zadania są generowane w natężeniu określonym przez zadany rozkład prawdopodobieństwa, Wygenerowane zadanie, na podstawie jego typu jest przez kontroler przekazywane do odpowiedniego modułu przetwarzającego. Jeżeli moduł wykorzystuje wszystkie rdzenie zadanie jest ustawiane w kolejce związanej z tym konkretnym modułem. Po przetworzeniu zadania w module kontroler może je przekazać do kolejnego modułu lub usunąć z systemu (zapisać jako zrealizowane). 


Przepływ zadań w zbudowanym modelu będzie symulowany tzn. będziemy obserwować przetwarzanie zadań wraz z upływem czasu. Model będzie umożliwiał monitorowanie parametrów takich jak całkowity czas przetwarzania zadania, obciążenie poszczególnych modułów przetwarzających, czas oczekiwania w kolejkach itp.Obraz 


Należy również opracować graficzny interfejs użytkownika pozwalający na skonstruowanie modelu oraz analizę wyników jego pracy.



_Autorem zadania jest prowadzący dr hab. Michał Cieśla_