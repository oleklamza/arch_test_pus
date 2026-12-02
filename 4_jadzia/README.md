# System obsługi zamówień *Bistro Jadzia*

## Ogólny opis

Niewielka lokalna jadłodajnia *Bistro Jadzia* walczy o klienta z kebabami z Instambułu i żabkami z pieca. Zażywna Pani Jadwiga, właścicielka bistro, zdobywa kolejne przyczółki wroga. Idzie jej na tyle dobrze, że sama nie nadąża już z obsługą klientów. Postanowiła zatrudnić kelnerów oraz otworzyć się na zamówienia na wynos. Koniecznie potrzebuje systemu obsługi zamówień.

System powinien udostępniać API umożliwiające przeglądanie menu, składanie zamówień oraz zarządzanie ich realizacją.

Podczas wstępnej rozmowy na temat wymagań udało się zanotować tyle:

- menu składa się z kategorii, do których przypisane są dostępne produkty,
- każdy produkt posiada nazwę, opis i cenę,
- zamówienie musi zawierać co najmniej jedną pozycję,
- każda pozycja zamówienia wskazuje produkt z menu oraz określa jego ilość,
- zamówienie może być składane na miejscu (*DINE_IN*) lub na wynos (*TAKEAWAY*),
- wartość zamówienia jest obliczana na podstawie cen produktów i ich ilości,
- każde zamówienie otrzymuje unikalny identyfikator oraz początkowy status *NEW*,
- zamówienie może zostać potwierdzone (*CONFIRMED*), rozpoczęte do realizacji (*PREPARING*), oznaczone jako gotowe (*READY*) lub anulowane (*CANCELLED*),
- zamówienie może zostać anulowane wyłącznie przed rozpoczęciem jego przygotowania,
- zamówienie może zostać oznaczone jako gotowe wyłącznie po rozpoczęciu przygotowania,
- do każdego zamówienia można przypisać informację o płatności: kwotę, metodę oraz status,
- system powinien udostępniać możliwość przeglądania zamówień z uwzględnieniem wybranych kryteriów, np. statusu lub typu zamówienia,
- w przypadku niepoprawnych danych lub niedozwolonej operacji API powinno zwracać odpowiedni kod HTTP oraz informację o przyczynie błędu.

## Kluczowe zagadnienia

## AO
- Projektowanie API REST i identyfikacja zasobów oraz operacji biznesowych.
- Dobór metod HTTP i projektowanie endpointów.
- Projektowanie struktur żądań i odpowiedzi (JSON).
- Stosowanie kodów statusu HTTP i definiowanie obsługi błędów.
- Definiowanie reguł walidacji i ograniczeń danych API.
- Projektowanie i dokumentowanie kontraktu API z wykorzystaniem OpenAPI.

## TO
- Projektowanie testów API na podstawie specyfikacji OpenAPI.
- Wykorzystanie mock serverów do symulowania działania API.
- Testowanie poprawności żądań i odpowiedzi oraz zgodności z kontraktem API.
- Weryfikacja kodów statusu HTTP i struktur danych JSON.
- Testowanie scenariuszy pozytywnych i negatywnych, w tym parametrów i ograniczeń danych.
- Przygotowywanie asercji i automatyzacja testów API z wykorzystaniem Bruno.

## PUS
- Podstawy specyfikacji OpenAPI i struktura dokumentu.
- Definiowanie operacji API (`paths`, `parameters`, `requestBody`, `responses`).
- Definiowanie schematów danych i wykorzystanie referencji (`components/schemas`, `$ref`).
- Definiowanie przykładów żądań i odpowiedzi oraz ograniczeń danych (`example`, `examples`, `required`, `enum`, `minimum`, `maximum`, `minLength`, `maxLength`).
- Walidacja specyfikacji OpenAPI i generowanie dokumentacji API z wykorzystaniem Swagger Editor i Swagger UI.
- Uruchamianie mock servera Prism na podstawie specyfikacji OpenAPI oraz importowanie specyfikacji i przygotowywanie kolekcji żądań w Bruno.