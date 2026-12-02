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

**AO:**

- projektowanie API i kontraktów REST
- identyfikacja zasobów i operacji biznesowych
- dobór metod HTTP i projektowanie endpointów
- projektowanie struktur żądań i odpowiedzi (JSON)
- stosowanie kodów statusu HTTP
- definiowanie reguł walidacji i ograniczeń API
- dokumentowanie kontraktu API z wykorzystaniem OpenAPI

**TO:**

- projektowanie testów API na podstawie specyfikacji OpenAPI
- testowanie poprawności żądań i odpowiedzi
- weryfikacja kodów statusu HTTP i struktur JSON
- testowanie scenariuszy pozytywnych i negatywnych
- testowanie parametrów, ograniczeń i walidacji danych
- testowanie filtrowania i wyszukiwania zasobów
- wykorzystanie mock serverów do symulowania API
- przygotowywanie asercji i automatyzacja testów API
- weryfikacja zgodności odpowiedzi z kontraktem API

**PUS:**

- podstawy specyfikacji OpenAPI
- struktura dokumentu OpenAPI (`paths`, `operations`, `parameters`, `requestBody`, `responses`)
- definiowanie schematów danych (`components/schemas`)
- wykorzystanie referencji (`$ref`)
- definiowanie przykładów żądań i odpowiedzi (`example`, `examples`)
- definiowanie ograniczeń i walidacji danych (`required`, `enum`, `minimum`, `maximum`, `minLength`, `maxLength`)
- generowanie dokumentacji API w Swagger UI
- uruchamianie mock servera Prism na podstawie specyfikacji OpenAPI
- importowanie specyfikacji OpenAPI do Bruno
- organizowanie kolekcji żądań i konfiguracja środowisk w Bruno
- przygotowywanie testów i asercji w Bruno