# Wiki – Serwis Prawny 21-9-2025

## Opis projektu

**Serwis Prawny 21-9-2025** to nowoczesna platforma wspierająca cyfrową obsługę prawną – od generowania dokumentów, przez automatyzację procesów, aż po bezpośredni kontakt z ekspertami. Projekt dedykowany jest kancelariom, firmom oraz klientom indywidualnym i zapewnia szybki dostęp do usług prawnych, dokumentacji oraz komunikacji.

Repozytorium publiczne: [serwis_prawny21-9-2025](https://github.com/rrsartneoai/serwis_prawny21-9-2025)

---

## Główne funkcjonalności

1. **Automatyczne generowanie i obsługa dokumentów prawnych**
   - Kreator umów, pism, wniosków
   - Edycja, wersjonowanie, elektroniczne archiwum dokumentów

2. **System komunikacji z prawnikiem**
   - Bezpieczny chat tekstowy i wideo
   - Kalendarz spotkań, powiadomienia

3. **Panel użytkownika i kancelarii**
   - Zarządzanie sprawami, dokumentacją i kontaktami
   - Automatyczna klasyfikacja spraw (status, typ)

4. **Automatyzacja procesów prawnych**
   - Wykorzystanie AI do analizy dokumentów i wsparcia merytorycznego
   - Wyszukiwanie aktów prawnych i interpretacji

5. **Bezpieczeństwo i zgodność z RODO**
   - Szyfrowanie danych, ochrona prywatności

6. **Zaawansowane narzędzia dla kancelarii**
   - Zarządzanie sprawami sądowymi (kalendarz rozpraw, przypomnienia, integracja z systemami sądowymi)
   - Generator dokumentów zgodnych z polskim prawem i praktyką orzeczniczą

---

## Architektura techniczna

- **Monorepo**: frontend (`/frontend`, Next.js), backend (`/app`, FastAPI), SDK (`/sdk`)
- **Języki**: TypeScript (frontend), Python (backend)
- **Frontend**: Next.js, React, Tailwind CSS, shadcn/ui, integracja z API
- **Backend**: FastAPI, SQLAlchemy ORM, Pydantic, JWT
- **Baza danych**: SQLite (możliwość rozbudowy)
- **Integracje**: Supabase, Stripe (płatności), API AI (np. OpenAI), możliwość podłączenia z zewnętrznymi usługami prawnymi

---

## Struktura repozytorium

```
serwis_prawny21-9-2025/
│
├── app/                        # Backend FastAPI
│   ├── main.py                 # Główna aplikacja FastAPI
│   ├── api/                    # Endpointy API
│   │   └── v1/
│   │       ├── endpoints/      # Logika endpointów
│   │       └── schemas/        # Schematy Pydantic dla API
│   ├── core/                   # Konfiguracje, bezpieczeństwo, JWT
│   ├── db/                     # Obsługa bazy danych
│   ├── models/                 # Modele SQLAlchemy
│   └── tests/                  # Testy jednostkowe
│
├── frontend/                   # Frontend Next.js + React + Tailwind
│   ├── package.json            # Zależności frontendu
│   ├── lib/                    # Funkcje komunikacji z API/backendem
│   ├── pages/                  # Strony aplikacji
│   ├── components/             # Komponenty UI (shadcn/ui)
│   └── public/                 # Statyczne zasoby (logo, pliki)
│
├── requirements.txt            # Zależności backendu (Python)
├── README.md                   # Dokumentacja techniczna
├── OPIS.md                     # Opis biznesowy i user-story
├── openapi.yaml                # Specyfikacja OpenAPI (API backend)
├── .replit                     # Konfiguracja środowiska Replit
├── replit.md                   # Instrukcja wdrożenia w Replit
└── sdk/                        # Generowany SDK kliencki do API
    ├── python/
    └── js/
```

---

## Przykłady integracji i rozszerzeń

- Integracja z zewnętrznymi systemami sądowymi oraz usługami AI
- Możliwość obsługi płatności online dzięki Stripe
- Rozbudowa o własne funkcjonalności przez SDK

---

## Instalacja i uruchomienie

Szczegóły instalacji i uruchomienia opisane są w pliku `README.md` oraz `replit.md`. Projekt można uruchomić lokalnie na Replit lub własnym serwerze. Backend FastAPI nasłuchuje na porcie 8000, frontend Next.js na porcie 5000.

---

## Dostęp do aplikacji

- **Frontend:** http://localhost:5000
- **Backend API:** http://localhost:8000
- **Swagger:** http://localhost:8000/api/v1/docs

---

## Rozwój projektu

Projekt jest otwarty na współpracę – zgłaszaj propozycje, błędy, feature requesty.

---

## Licencja

Brak określonej licencji. W sprawie komercyjnego wykorzystania skontaktuj się z właścicielem repozytorium.

---

## Kontakt

Właściciel repozytorium: [rrsartneoai](https://github.com/rrsartneoai)

---