# Strona z wyszukiwaniem produktów w magazynie

## Działanie
Strona z wyszukiwaniem produktów ma za zadanie umożliwienie użytkownikowi wyszukiwania położenia produktów w magazynie 
1. Użytkownik wybiera z listy dostępnych produktów wprowadzany produkt.
2. Użytkownik wprowadza ilość produktu jaka ma zostać przyjęta do magazynu.
3. Użytkownik powinien móc wielokrotnie wykonać punkt 1 i 2. Użytkownik powinien mieć możliwość utworzenia całej listy produktów z zamówienia które chce skompletować.
4. Użytkownik naciska przycisk "Znajdź".
5. System zwraca listę produktów wraz z ich lokalizacjami.
6. Użytkownik powinien zostać poinformowany jeśli produkt znajduje się w magazynie w ilości mniejszej niż wskazana przez użytkownika lub jeśli nie ma go wcale.
7. Jeśli użytkownik akceptuje zwrócone przez system dane naciska przycisk "Akceptuj".

## Api

### Pobieranie uproszczonej listy produktów
Uproszczona lista produktów zawiera jedynie id oraz nazwę produktów. użytkownik aplikacji może z niej wybrać produkty które chce przyjąć na stan.
- Endpoint:
``` /api/product/list/simplified ```
- Metoda: **GET**
- Przykładowy request (w requescie nie należy przesyłać danych poza tokenem autoryzacji):
```json
{
    "headers": 
        {
            "Authorization": "Bearer 9e07f97e5bb263d11f375b150e93b14252cf6b81"
        }
}
```
- Przykładowy response:
```json
{
    "id": 1,
    "name": "Produkt 1"
},
{
    "id": 2,
    "name": "Produkt 2"
},
{
    "id": 3,
    "name": "Produkt 3"
}
```
### Pobieranie dostępnych lokalizacji dla wskazanych produktów
Po wybraniu z listy produktu który ma zostać przyjęty należy pobrać dla niego dostępne półki
- Endpoint ```/api/shelf/find/position```
- Medota **GET**
- Przykładowy request:
```json
{
    "headers":  {
        "Authorization": "Bearer 9e07f97e5bb263d11f375b150e93b14252cf6b81"
        },
    "products": [
        {
            "productId": 1,
            "quantity": 57
        },
        {
            "productId": 2,
            "quantity": 20
        }
    ]
}
```
- Przykładowy response
```json
[
    {
        "shelfId": 1,
        "alley": 1,
        "column": 1,
        "shelf": 2,
        "productId": 1,
        "quantity": 57
    }, 
    {
        "shelfId": 2,
        "alley": 1,
        "column": 1,
        "shelf": 3,
        "productId": 1,
        "quantity": 10
    },
    {
        "shelfId": 3,
        "alley": 2,
        "column": 1,
        "shelf": 1,
        "productId": 1,
        "quantity": 3
    },
    {
        "shelfId": 3,
        "alley": 2,
        "column": 6,
        "shelf": 1,
        "productId": 1,
        "quantity": 7
    }
]
```
### Zatwierdzenie pobrania produktów z półem
Wybór lokalizacji z których pobrane mają zostać produkty należy potwierdzić edpytując przeznaczony do tego endpoint:
- Endpoint: ```/api/shelf/save```
- Metoda: **DELETE**
- Przykładowy request:
```json
[
    {
        "shelfId": 1,
        "productId": 1,
        "quantity": 57
    }, 
    {
        "shelfId": 2,
        "productId": 1,
        "quantity": 10
    },
    {
        "shelfId": 3,
        "productId": 1,
        "quantity": 3
    },
    {
        "shelfId": 3,
        "productId": 1,
        "quantity": 7
    }
]

```
- Endpoint będzie zwracał pusty response

**UWAGA! Wszystkie endpointy w przypadku prawidłowego działania zwrócą response z kodem 200. Należy obsłużyć przypadek w którym endpoint zwraca inny kod!**
