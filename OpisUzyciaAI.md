AI Wygenerowano pliki:
- about.py
- agent_states.py
- agent_trace.py
- chat.py
- start.py

W pliku users.py za pomocą AI wygenerowano sprawdzanie usunięcie i modyfikowanie roli ostatniego admina, wykorzystanie funkcji next() oraz wyświetlenie tabelki z uzytkownikami.

W pliku app.py z pomocą AI zaimplementowano:
- Sprawdzanie czy autoryzacja do narzędzi GitHub i Notion przebiegła poprawnie.
- Ikony w opisie stron.
- Tworzenie i aktualizowanie pola "last_login"
- Usuwanie konwersacji
- Wyświetlanie poprzednich konwersacji
- Załadowanie dostępnych repozytoriów

W pliku config.py wygenerowano i poprawiono treści promtów i przykłady rozmów

W pliku github_oauth.py wygenerowano funkcję list_repositories i list_files.

W plikach github_oauth.py i notion_oauth.py za pomocą AI wykorzystano funkcję urlencode i określono parametry w params. Ponadto w funkcjach exchange_code_for_token i exchange_notion_code zaimplementowano z AI zgłaszanie wyjątków.

W pliku schemas.py AI weryfikowało poprawność językową opisów pól w obiektach Pydantic.

W pliku storage.py za pomocą AI stworzono:
- funkcję _dump
- przekształcanie stanu grafu do JSON oraz grafu w JSON do obiektów Pydantic
- zapis konwersacji w bazie danych oraz ładowanie z niej konwersacji do aplikacji webowej
- Usunięcie konta użytkownika
- Zmiana stanu wydarzenia GitHub na "przetworzone" 
- Zwracanie nieprzetworzonych wydarzeń GitHub
- Zapisywanie tokena autoryzacyjnego Notion i GitHub
- Funckję pop_state

W pliku tools.py AI pomagało w:
- Załadowanie wybranego przez model LLM planu jako aktualnego w get_previous_plan
- Filtrowanie zablokowanych plików w get_commit_diff
- synchronizacja zmian z obecnym planem w modyfy_tasks_status

W pliki ui_common.py AI wygenerowało:
- klase Tee
- Funkcje to_dict
- Funkcje reset_conversation
- Funkcje load_conversation
- Funkcje describe_node
- Uruchomienie grafu jako stream z klasą Tee
- Sprawdzanie wydarzeń na GitHub

W pliku webhook_server.py została wygenerowana funkcja github_webhook
