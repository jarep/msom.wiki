Projekt dostępny jest w postaci kodu źródłowego na repozytorium https://github.com/jarep/msom.git . Wersja ostateczna znajduje się na gałęzi "master".

By uruchomić projekt zalecamy skorzystanie z IDE [NetBeans](https://netbeans.org/downloads/) w wersji 8 lub nowszej z zainstalowanym serwerem GlassFish w wersji 4 lub nowszej oraz obsługę systemu kontroli wersji.
 
Należy również posiadać zainstalowany w systemie [maven](https://maven.apache.org/) . 

Do uruchomienia projektu konieczne również będzie zainstalowanie serwera baz danych [PostgreSQL](https://www.postgresql.org/download/) i skonfigurowanie go. Podczas instalacji zalecam zainstalowanie również pgAdmin III.

W Postgres należy utworzyć rolę (użytkownika) "msom" , z hasłem "msom" i bazę danych o nazwie "msom" , której użytkownik mson jest właścicielem. PgAdmin III - pozwala podejrzeć bazy danych postregesa oraz na zarządzanie serwerem baz danych. Polecam spróbować się połączyć z bazą, żeby sprawdzić czy działa.
