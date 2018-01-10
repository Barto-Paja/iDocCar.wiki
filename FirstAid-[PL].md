# Pierwsze uruchomienie

Przy pierwszym uruchomieniu pojawi się komunikat typu: `Błąd C-001 - Nie połączono z bazą danych`
W tym samym momencie w głównym katalogu programu został utworzony plik config.cfg z domyślnymi parametrami wczytywania danych połączenia do bazy danych. Należy otworzyć plik config.cfg i wypełnić go następująco

`host   // adres IP bazy` \
`user   // nazwa użytkownika w bazie` \
`dbname // nazwa bazy` \
`pass   // hasło użytkownika aplikacji` \

Po zapisaniu zmian wciskamy przycisk "Reconnect". Jeżeli poprawnie zapisaliśmy konfigurację, to pola do logowania powinny zostać odblokowane.

Jeżeli mimo skonfigurowania pliku config.cfg nie możesz się połączyć sprawdź, czy port `3306` nie jest blokowany.

