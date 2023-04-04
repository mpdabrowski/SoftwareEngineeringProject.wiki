# Refactoring części frontendowej

## Wprowadzenie
Do tej pory udało nam się utworzyć kilka działających funkcjonalności, jednak w celu usprawnienia działania aplikacji oraz poprawnienia doświadczeń użytkowników korzystających z produktu, konieczne będzie wprowadzenie zmian w części frontendowej projektu.

## Konieczne modyfikacje i usprawnienia

### 1. Wykorzystanie biblioteki Vuetify we wszystkich modułach projektu.
Aby poprawić wygląd aplikacji, a także komfort użytkownika należy tam gdzie to możliwe zastąpić tagi htmla tagami vuetify. W miarę możliwości starajmy się unikać używania customowego CSSa i opierać się na domyślnym wyglądzie komponentów vuetify. Wyjątkiem jest kolor przycisków (dla nich stosujemy kolor #ee5a32).

### 2. Zadbanie o responsywność poszczególnych komponentów.
Strona powinna być responsywna i nie wymagać przeładowania jeśli użytkownik wprowadza zmiany. Np. 
1. po dodaniu produktu produkt powinien od razu wyświetlić się na liście;
2. po usunięciu produktu powinien on od razu zniknąć z listy.

### 3. Walidacja danych w formularzach 
Wszystkie formularze (logowanie, rejestracja, dodanie produktu, edycja produktu) powinny zostać zabezpieczone przed wprowadzeniem przez użytkownika nieprawidłowych danych. Użytkownik powinien zostać poinformowany jeśi wprowadził nieprawidłowe dane.

### 4. Zabezpieczenie endpointów
Jeśli endpoint zwraca kod inny niż 200 oznacza to, że wystąpił błąd podczas działania programu lub użytkownik nie ma dostępu do danych zwracanych przez endpoint. We wszystkich miejscach gdzie odpytywane są endpointy należy zabezpieczyć przypadek zwrócenia przez endpoint nieprawidłowego kodu.

### 5. Dodanie komunikatów
Przy przesyłaniu formularzy należy zawsze dodać informację dla użytkownika o sukcesie lub porażce wykonywanej operacji. Należy do tego celu wykorzystać komponent **v-alert**.