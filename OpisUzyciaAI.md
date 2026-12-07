Najważniejszą częścią pracy inżynierskiej jest system wieloagentowy oraz bezpieczeństwo. Aplikacja webowa służy przede wszystkim do ułatwienia użytkownikom korzystania z systemu wieloagentowego. Z tego względu zdecydowano się wykorzystać GenAI do aspektów pracy związanych z implementacją aplikacji webowej. W szczególności do: generowania lub modyfikowania fragmentów kodu dotyczących interfejsu graficznego aplikacji webowej, mechanizmu jej komunikacji z systemem wieloagentowym, zapisu i odczytu informacji z bazy danych, operacjach na ciągach znaków w Python i konfiguracji serwera webhook. 

Z narzędzi GenAI korzystano na dwa sposoby: wygenerowany kod pełnił rolę podstawy, która następnie była ręcznie poprawiana albo podesłany kod stanowił podstawę, którą GenAI modyfikowało. W obu przypadkach poprawność kodu stworzonego przy użyciu tych narzędzi była analizowana i testowana za pomocą testów funkcjonalnych. 

Z wykorzystaniem narzędzi GenAI wygenerowano:
  - Treść opisu strony
  - Widok stanu agentów i możliwość ich ręcznego modyfikowania
  - Widok logów działania programu oraz mechanizm zbierania informacji w nim wyświetlanych
  - Widok czatu w którym użytkownik może wysyłać wiadomości
  - Mechanizm wyświetlania użytkowników w panelu administratora oraz mechanizm sprawdzania, czy administrator nie próbuje usunąć lub zmienić rolę ostatniego administratora w systemie
  - Skrypt odpowiedzialny za uruchomienie aplikacji wraz z lokalnym serwerem odpowiedzialnym za odbieranie informacji o zdarzeniach z GitHub
  - Mechanizm przekształcania stanu grafu z obiektów Pydantic do formatu JSON oraz z JSON na obiekty Pydantic
  - Zapis i odczyt konwersacji w bazie danych
  - Zmiana stanu przetworzonego wydarzenia z GitHub na "przetworzone" w bazie danych
  - Zwracanie nieprzetworzonych wydarzeń z GitHub z bazy danych
  - Mechanizm zwracania zapisanego w bazie danych stanu użytkownika wykorzystanego podczas tworzenia tokenów autoryzacyjnych
  - Możliwość tworzenie nowych konwersacji
  - Konfiguracja lokalnego serwera do odbioru wydarzeń z GitHub 

Z wykorzystywaniem narzędzi GenAI poprawiono:
  - Sprawdzanie, czy autoryzacja narzędzi GitHub i Notion przebiegła poprawnie
  - Aktualizację informacji o ostatniej godzinie w której użytkownik zalogował się do systemu
  - Możliwość usuwania i wyświetlania konwersacji
  - Wyświetlanie poprzednich repozytoriów oraz plików na nim dostępnych
  - Wykorzystanie biblioteki urllib do definiowania pól w zapytaniach HTTP podczas autoryzacji Notion i GitHub
  - Usunięcie użytkownika z bazy danych
  - Zapis tokenów autoryzacyjnych GitHub i Notion
  - Zastąpienie aktualnego planu tym wybranym przez agenta w ramach narzędzia przywracającego poprzedni plan
  - Filtrowanie zablokowanych plików w narzędziu do zwracania różnicy między dwoma commitami
  - Synchronizacja zmian statusów zadań z obecnym planem

Wygenerowano przykładowe konwersacje przekazane modelom AI jako kontekst oraz zmodyfikowano treść napisanych wcześniej promtów systemowych.
