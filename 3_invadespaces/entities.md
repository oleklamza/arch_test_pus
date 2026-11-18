# Encje

## Space
Encja `Space` opisuje przestrzeń (pomieszczenie/pokój).

**Pola** (v.1):
- `id` -- identyfikator (klucz główny w tabeli _spaces_)
- `name` -- nazwa przestrzeni
- `capacity` -- pojemność, czyli maksymalna liczba osób w przestrzeni


## Reservation
Encja `Reservation` opisuje rezerwację przestrzeni.

**Pola**:
- `id` -- identyfikator
- `startTime` -- data+czas rozpoczecia (np. `2038-01-13 8:00`)
- `endTime` -- data+czas zakończenia
- `space` -- rezerwowana przestrzeń (w bazie danych id przestrzeni)
