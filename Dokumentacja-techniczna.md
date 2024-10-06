# Dokumentacja projektu Otosamochód 🚗

## Spis treści

- [1. Wstęp](#1-wstęp-)
  - [1.1 Cel projektu](#11-cel-projektu)
  - [1.2 Zespół projektowy](#12-zespół-projektowy)
  - [1.3 Zakres projektu](#13-zakres-projektu)
    - [1.3.1 Utworzenie platformy marketplace](#131-utworzenie-platformy-marketplace)
    - [1.3.2 Komunikacja między sprzedającymi a kupującymi](#132-komunikacja-między-sprzedającymi-a-kupującymi)
    - [1.3.3 Dalsze funkcje do rozwinięcia](#133-dalsze-funkcje-do-rozwinięcia)
- [2. Analiza i badania](#2-analiza-i-badania-)
  - [2.1 Analiza rynku](#21-analiza-rynku)
  - [2.2 Grupa docelowa](#22-grupa-docelowa)
  - [2.3 Wymagania biznesowe](#23-wymagania-biznesowe)
  - [2.4 Dodatkowe wnioski z analizy rynku](#24-dodatkowe-wnioski-z-analizy-rynku)
- [3. MVP](#3-mvp-)
  - [3.1 Strona główna](#31-strona-główna)
  - [3.2 Rejestracja i logowanie użytkowników](#32-rejestracja-i-logowanie-użytkowników)
  - [3.3 Dodawanie ogłoszeń](#33-dodawanie-ogłoszeń)
  - [3.4 Przeglądanie ogłoszeń](#34-przeglądanie-ogłoszeń)
  - [3.5 Wyszukiwanie i filtrowanie](#35-wyszukiwanie-i-filtrowanie)
  - [3.6 Mapa lokalizacji pojazdów](#36-mapa-lokalizacji-pojazdów)
  - [3.7 Kontakt ze sprzedawcą](#37-kontakt-ze-sprzedawcą)
  - [3.8 Responsywność i szybkość](#38-responsywność-i-szybkość)
- [4. Wymagania systemowe](#4-wymagania-systemowe-)
  - [4.1 Wymagania funkcjonalne](#41-wymagania-funkcjonalne)
    - [4.1.1 Rejestracja i logowanie użytkownika](#411-rejestracja-i-logowanie-użytkownika)
    - [4.1.2 Dodawanie i edytowanie ogłoszeń](#412-dodawanie-i-edytowanie-ogłoszeń)
    - [4.1.3 Przeglądanie ogłoszeń](#413-przeglądanie-ogłoszeń)
    - [4.1.4 Wyszukiwanie i filtrowanie ogłoszeń](#414-wyszukiwanie-i-filtrowanie-ogłoszeń)
    - [4.1.5 Lokalizacja pojazdów](#415-lokalizacja-pojazdów)
    - [4.1.6 Komunikacja między użytkownikami](#416-komunikacja-między-użytkownikami)
    - [4.1.7 Panel użytkownika](#417-panel-użytkownika)
  - [4.2 Wymagania niefunkcjonalne](#42-wymagania-niefunkcjonalne)
    - [4.2.1 Wydajność](#421-wydajność)
    - [4.2.2 Bezpieczeństwo](#422-bezpieczeństwo)
    - [4.2.3 Użyteczność](#423-użyteczność)
    - [4.2.4 Skalowalność](#424-skalowalność)
    - [4.2.5 Zgodność](#425-zgodność)
    - [4.2.6 Utrzymanie i monitorowanie](#426-utrzymanie-i-monitorowanie)
- [5. Analiza funkcjonalna (Diagramy przypadków użycia)](#5-analiza-funkcjonalna-diagramy-przypadków-użycia-)
  - [5.1 Logowanie i rejestracja](#51-logowanie-i-rejestracja)
  - [5.2 Dodawanie ogłoszenia sprzedaży samochodu](#52-dodawanie-ogłoszenia-sprzedaży-samochodu)
  - [5.3 Wyszukiwanie i filtrowanie ogłoszeń](#53-wyszukiwanie-i-filtrowanie-ogłoszeń)
  - [5.4 Przeglądanie ogłoszeń i mapa lokalizacji](#54-przeglądanie-ogłoszeń-i-mapa-lokalizacji)
- [6. Architektura techniczna](#6-architektura-techniczna-️)
  - [6.1 Technologie użyte w projekcie](#61-technologie-użyte-w-projekcie)
  - [6.2 Diagramy klas (Class Diagrams)](#62-diagramy-klas-class-diagrams)
    - [6.2.1 Relacja między User a Listing](#621-relacja-między-user-a-listing)
    - [6.2.2 Relacja między Listing a Vehicle](#622-relacja-między-listing-a-vehicle)
    - [6.2.3 Relacje User z Message jako nadawca i odbiorca](#623-relacje-user-z-message-jako-nadawca-i-odbiorca)
    - [6.2.4 Relacja między Message a Listing](#624-relacja-między-message-a-listing)
  - [6.3 Diagram sekwencji (Sequence Diagram)](#63-diagramy-sekwencji-sequence-diagrams)
    - [6.3.1 Rejestracja nowego użytkownika](#631-rejestracja-nowego-użytkownika)
    - [6.3.2 Logowanie użytkownika](#632-logowanie-użytkownika)
    - [6.3.3 Dodawanie nowego ogłoszenia](#633-dodawanie-nowego-ogłoszenia)
    - [6.3.4 Wyszukiwanie i filtrowanie](#634-wyszukiwanie-i-filtrowanie)
    - [6.3.5 Kontakt ze sprzedawcą](#635-kontakt-ze-sprzedawcą)
    - [6.3.6 Edycja istniejącego ogłoszenia](#636-edycja-istniejącego-ogłoszenia)
    - [6.3.7 Usuwanie ogłoszenia](#637-usuwanie-ogłoszenia)
    - [6.3.8 Resetowanie hasła](#638-resetowanie-hasła)
    - [6.3.9 Przeglądanie szczegółów ogłoszenia](#639-przeglądanie-szczegółów-ogłoszenia)
  - [6.4 Podsumowanie wyboru technologii i struktury](#64-podsumowanie-wyboru-technologii-i-struktury)

## 1. Wstęp 🚗

### 1.1 Cel projektu

Aplikacja **Otosamochód** ma na celu stworzenie darmowego marketplace’u, który umożliwi użytkownikom łatwe i szybkie kupno oraz sprzedaż samochodów. Naszym celem jest zapewnienie intuicyjnej i przejrzystej platformy, dostępnej zarówno dla osób prywatnych, jak i dealerów samochodowych. Dzięki przejrzystym opcjom wyszukiwania oraz filtrowania, użytkownicy będą mogli szybko znaleźć odpowiedni pojazd lub bezproblemowo wystawić ofertę sprzedaży.

### 1.2 Zespół projektowy

Zespół projektowy składa się z czterech osób, z jasno zdefiniowanymi rolami:

- **Kamil Kuriata** – odpowiedzialny za architekturę systemu i zarządzanie projektem. Kamil koordynuje pracę zespołu oraz nadzoruje kluczowe decyzje technologiczne i strukturalne dotyczące platformy.
- **Jakub Filiks** – frontend developer, odpowiedzialny za tworzenie interfejsu użytkownika. Skupi się na responsywności aplikacji oraz zapewnieniu spójnego i nowoczesnego wyglądu platformy.
- **Kacper Wilk** – frontend developer, wspierający rozwój frontendu, koncentrując się na optymalizacji użyteczności aplikacji oraz implementacji interakcji z użytkownikiem.
- **Grzegorz Libiszewski** – backend developer, odpowiedzialny za budowę logiki biznesowej oraz rozwój API. Jego zadaniem jest zapewnienie niezawodności i skalowalności aplikacji poprzez rozwój solidnej infrastruktury serwerowej.

### 1.3 Zakres projektu

#### 1.3.1 Utworzenie platformy marketplace

- **Strona główna** z ogólną listą dostępnych pojazdów oraz rekomendacjami na podstawie preferencji użytkownika.
- **Konta użytkowników**: Użytkownicy będą mogli zakładać konta, logować się oraz zarządzać swoimi ofertami. Każde konto będzie miało możliwość tworzenia i edytowania ogłoszeń, monitorowania statystyk dotyczących oglądalności ofert, a także kontaktowania się z kupującymi.
- **Dodawanie ogłoszeń**: Intuicyjny formularz umożliwiający dodanie oferty sprzedaży pojazdu, wraz z możliwością przesyłania zdjęć, opisywania stanu technicznego oraz dodawania danych takich jak przebieg, marka, model, rocznik, typ nadwozia i inne.
- **Wyszukiwanie i filtrowanie**: Rozbudowany system wyszukiwania z możliwością filtrowania wyników na podstawie kryteriów takich jak cena, marka, model, rocznik, przebieg, lokalizacja i typ nadwozia.
- **Mapowanie lokalizacji pojazdów**: Integracja z Google Maps pozwalająca użytkownikom na wyszukiwanie pojazdów na podstawie lokalizacji geograficznej.

#### 1.3.2 Komunikacja między sprzedającymi a kupującymi

- Wbudowany system wiadomości pozwalający na bezpośredni kontakt między kupującymi a sprzedającymi. Możliwość integracji z systemami powiadomień push lub powiadomień e-mail.

#### 1.3.3 Dalsze funkcje do rozwinięcia

- **Oceny i recenzje**: Użytkownicy będą mieli możliwość oceniania sprzedawców oraz dodawania komentarzy na temat dokonanych transakcji.
- **Zaawansowane analizy danych**: W przyszłości platforma może oferować sprzedającym statystyki dotyczące oglądalności ich ofert, co pomoże w optymalizacji sprzedaży.
- **Wideo prezentacje**: Funkcja pozwalająca sprzedającym na dodawanie krótkich filmów prezentujących sprzedawany pojazd.

</br>
</br>

<!-- Section 2 -->

## 2. Analiza i badania 📈

### 2.1 Analiza rynku

Rynek sprzedaży pojazdów online w Polsce jest już dobrze rozwinięty, ale posiada kilka istotnych wad, które stwarzają przestrzeń do wprowadzenia nowych rozwiązań. Na podstawie obecnej sytuacji, możemy wyróżnić następujących konkurentów:

#### 2.1.1. Otomoto

Otomoto to dominujący gracz na rynku samochodowym, oferujący szeroki wachlarz ogłoszeń – od samochodów osobowych po motocykle, maszyny rolnicze i części zamienne. Jego największym atutem jest ogromna baza użytkowników oraz długoletnie doświadczenie na rynku.

**Problemy:**

- Wysokie koszty wystawienia ogłoszenia, co zniechęca użytkowników indywidualnych.
- Nadmiar reklam, które obniżają komfort korzystania z portalu.
- Niekiedy słaba szybkość działania, szczególnie przy większej liczbie użytkowników, co wpływa negatywnie na wrażenia użytkowników.

#### 2.1.2. OLX

OLX to marketplace obejmujący szeroki zakres kategorii, w tym także sprzedaż samochodów. Stanowi popularną platformę ogłoszeniową, ale jego konkurencyjność w kategorii sprzedaży aut jest ograniczona.

**Problemy:**

- Choć OLX obsługuje wiele różnych kategorii, nie jest w pełni zoptymalizowany dla rynku samochodowego.
- Podobnie jak Otomoto, jest obciążony dużą liczbą reklam oraz stosunkowo wysokimi opłatami za niektóre rodzaje ogłoszeń.

#### 2.1.3. Facebook Marketplace

Facebook Marketplace, choć bardziej popularny na rynkach zagranicznych, nie jest jeszcze szeroko wykorzystywany w Polsce w sprzedaży pojazdów. Jest łatwo dostępny, ale brakuje mu specjalizacji oraz funkcji dedykowanych sprzedaży samochodów.

**Problemy:**

- Mniejsza popularność w Polsce.
- Brak zaawansowanych narzędzi do filtrowania i przeszukiwania ofert samochodowych.

#### 2.1.4. Allegro

Allegro, podobnie jak OLX, jest wszechstronnym marketplace’em, ale sprzedaż pojazdów jest na nim stosunkowo mało popularna. Allegro głównie kojarzy się z produktami konsumpcyjnymi, co czyni je mniej atrakcyjnym dla sprzedających samochody.

**Problemy:**

- Ograniczona popularność w kategorii samochodowej.
- Brak dedykowanych narzędzi do prezentacji i sprzedaży samochodów.

### 2.2 Grupa docelowa

Naszymi klientami będą osoby prywatne oraz firmy, które poszukują darmowego, łatwego w obsłudze miejsca do wystawiania swoich samochodów. W przeciwieństwie do płatnych portali, **Otosamochód** będzie oferować darmowe ogłoszenia, co przyciągnie użytkowników chcących zaoszczędzić na kosztach publikacji oferty. Dodatkowo, planujemy zapewnić prosty i intuicyjny interfejs, który ułatwi proces dodawania ogłoszeń zarówno osobom indywidualnym, jak i większym sprzedawcom.

### 2.3 Wymagania biznesowe

Naszym głównym celem jest stworzenie darmowej platformy do sprzedaży samochodów, która będzie przyjazna zarówno dla użytkowników prywatnych, jak i dla firm. Serwis musi być:

- **Darmowy** – brak opłat za wystawianie ogłoszeń, co będzie kluczową przewagą nad konkurencją.

- **Prosty w obsłudze** – proces dodawania ogłoszeń powinien być jak najbardziej intuicyjny, co ułatwi korzystanie z platformy użytkownikom o różnym poziomie zaawansowania technologicznego.

- **Responsywny i szybki** – szybkie ładowanie stron oraz responsywność aplikacji będą kluczowe, aby przyciągnąć użytkowników zmęczonych powolnymi portalami konkurencyjnymi.

- **Skalowalny** – platforma powinna być w stanie obsłużyć dużą liczbę użytkowników, zarówno tych dodających, jak i przeglądających ogłoszenia.

- **Funkcjonalny** – platforma musi oferować zaawansowane narzędzia do wyszukiwania i filtrowania ogłoszeń, które zapewnią użytkownikom łatwość w znajdowaniu interesujących ich pojazdów.

### 2.4 Dodatkowe wnioski z analizy rynku

Na podstawie powyższej analizy możemy stwierdzić, że na rynku istnieje luka dla darmowej platformy sprzedaży samochodów, która będzie działać szybko, bez reklam i kosztów dla użytkowników. Skupiając się na optymalizacji szybkości oraz łatwości obsługi, mamy szansę przyciągnąć szeroką bazę użytkowników, zarówno indywidualnych sprzedawców, jak i małe oraz średnie firmy, które chcą zminimalizować koszty sprzedaży.

</br>
</br>

<!-- Section 3 -->

## 3. MVP 🚀

MVP (Minimum Viable Product) dla projektu **Otosamochód** ma na celu dostarczenie kluczowych funkcjonalności, które pozwolą użytkownikom na korzystanie z podstawowych możliwości platformy. Chcemy uruchomić pierwszą wersję aplikacji z minimalnym, ale funkcjonalnym zestawem funkcji, który spełni główne wymagania użytkowników i umożliwi wczesne testowanie rynku. Poniżej przedstawiamy podstawowy zestaw funkcji, które znajdą się w wersji MVP:

### 3.1 Strona główna

- Wyświetlanie listy pojazdów dostępnych do sprzedaży w formie prostego katalogu.

- Możliwość sortowania ogłoszeń według kryteriów takich jak cena, data dodania i lokalizacja.

- Podstawowe filtrowanie według takich kryteriów jak marka, model, typ nadwozia, cena, rocznik.

### 3.2 Rejestracja i logowanie użytkowników

- Możliwość zakładania konta użytkownika (rejestracja przez e-mail i hasło).

- Logowanie i wylogowywanie się z konta.

- Prosty panel użytkownika, umożliwiający przeglądanie swoich ogłoszeń.

### 3.3 Dodawanie ogłoszeń

- Zarejestrowani użytkownicy będą mieli możliwość dodania nowego ogłoszenia sprzedaży pojazdu.

- Formularz dodawania ogłoszenia zawierający kluczowe informacje: marka, model, rocznik, przebieg, cena, stan pojazdu, krótki opis, możliwość dodania zdjęć (min. 3 zdjęcia).

- Podgląd oferty przed publikacją.

### 3.4 Przeglądanie ogłoszeń

- Lista ofert widoczna dla wszystkich użytkowników (zarejestrowanych i niezarejestrowanych).

- Podstawowe informacje na stronie ogłoszenia: marka, model, cena, opis, zdjęcia, dane kontaktowe do sprzedawcy.

### 3.5 Wyszukiwanie i filtrowanie

- Funkcjonalność wyszukiwania pojazdów po kluczowych parametrach (np. marka, model, rocznik, lokalizacja).

- Filtrowanie wyników wyszukiwania na podstawie ceny, typu nadwozia, rocznika, przebiegu i lokalizacji.

### 3.6 Mapa lokalizacji pojazdów

- Prosta integracja z Google Maps, umożliwiająca użytkownikom zlokalizowanie pojazdów na mapie.

- Wyświetlanie dostępnych ogłoszeń w promieniu wybranej lokalizacji.

### 3.7 Kontakt ze sprzedawcą

- Formularz kontaktowy na stronie ogłoszenia, umożliwiający wysyłanie zapytań bezpośrednio do sprzedawcy.

- Powiadomienia e-mail o nowych wiadomościach od potencjalnych kupujących.

### 3.8 Responsywność i szybkość

- Aplikacja powinna być w pełni responsywna, działająca zarówno na urządzeniach mobilnych, jak i desktopach.

- Optymalizacja szybkości ładowania strony i płynności działania interfejsu.

Te kluczowe funkcje pozwolą użytkownikom w pełni korzystać z platformy, przeglądać oferty i kontaktować się ze sprzedawcami. MVP skoncentruje się na podstawowych funkcjonalnościach, z których każda będzie w pełni działająca i przetestowana, aby platforma była stabilna od samego początku.

Rozwinięcie projektu o dodatkowe funkcje, takie jak oceny użytkowników, bardziej zaawansowane analizy danych czy dodatkowe sposoby interakcji, będzie możliwe w późniejszych etapach rozwoju po uruchomieniu wersji MVP.

</br>
</br>

<!-- Section 4 -->

## 4. Wymagania systemowe 📋

### 4.1 Wymagania funkcjonalne

Wymagania funkcjonalne określają konkretne funkcje, które aplikacja **Otosamochód** musi oferować użytkownikom, aby spełniała swoje podstawowe założenia.

#### 4.1.1 Rejestracja i logowanie użytkownika

- Użytkownik musi mieć możliwość założenia konta poprzez formularz rejestracyjny, podając niezbędne dane (e-mail, hasło).

- Użytkownik powinien móc zalogować się na swoje konto za pomocą podanego podczas rejestracji e-maila i hasła.

- System musi zapewniać możliwość resetowania hasła w przypadku jego zapomnienia.

- Po zalogowaniu użytkownik powinien mieć dostęp do swojego panelu użytkownika.

#### 4.1.2 Dodawanie i edytowanie ogłoszeń

- Zarejestrowany użytkownik musi mieć możliwość dodania ogłoszenia sprzedaży pojazdu poprzez formularz.

- Formularz musi umożliwiać podanie podstawowych danych dotyczących pojazdu, takich jak: marka, model, rocznik, przebieg, cena, typ nadwozia, stan techniczny, krótki opis.

- Użytkownik musi mieć możliwość przesyłania minimum trzech zdjęć pojazdu.

- Użytkownik powinien mieć możliwość edytowania swoich aktywnych ogłoszeń w dowolnym momencie.

- System musi oferować opcję usunięcia ogłoszenia przez jego właściciela.

#### 4.1.3 Przeglądanie ogłoszeń

- Każdy użytkownik (zarówno zarejestrowany, jak i niezarejestrowany) musi mieć możliwość przeglądania dostępnych ogłoszeń.

- Ogłoszenia muszą zawierać podstawowe informacje o pojeździe, w tym zdjęcia, opis, cenę oraz dane kontaktowe sprzedającego.

- Użytkownicy muszą mieć możliwość sortowania ogłoszeń według różnych kryteriów (np. data dodania, cena, lokalizacja).

#### 4.1.4 Wyszukiwanie i filtrowanie ogłoszeń

- System musi oferować wyszukiwanie ogłoszeń na podstawie słów kluczowych (np. marka, model).

- Muszą być dostępne filtry, umożliwiające zawężenie wyników na podstawie takich parametrów jak: cena, rocznik, przebieg, lokalizacja, typ nadwozia.

#### 4.1.5 Lokalizacja pojazdów

- Aplikacja musi być zintegrowana z Google Maps, umożliwiając użytkownikom przeglądanie lokalizacji pojazdów na mapie.

- Użytkownik musi mieć możliwość wyszukiwania pojazdów w określonej odległości od podanej lokalizacji.

#### 4.1.6 Komunikacja między użytkownikami

- Użytkownicy muszą mieć możliwość skontaktowania się ze sprzedającym za pomocą wbudowanego formularza kontaktowego.

- Sprzedawca powinien otrzymywać powiadomienia e-mail o nowych wiadomościach.

#### 4.1.7 Panel użytkownika

- Zarejestrowani użytkownicy muszą mieć dostęp do swojego panelu użytkownika, w którym mogą zarządzać swoimi ogłoszeniami (dodawanie, edytowanie, usuwanie).

- Użytkownicy muszą mieć dostęp do statystyk wyświetleń swoich ogłoszeń (ilość wyświetleń, ilość wiadomości).

### 4.2 Wymagania niefunkcjonalne

Wymagania niefunkcjonalne odnoszą się do cech jakościowych aplikacji, takich jak wydajność, bezpieczeństwo, użyteczność i zgodność.

#### 4.2.1 Wydajność

- Czas ładowania strony głównej oraz wyników wyszukiwania nie powinien przekraczać 3 sekund na urządzeniach mobilnych i stacjonarnych.

- System musi obsługiwać do 10 000 aktywnych użytkowników jednocześnie bez zauważalnego spadku wydajności.

- Operacje związane z dodawaniem ogłoszeń muszą być wykonywane w czasie rzeczywistym (maksymalny czas przetwarzania: 2 sekundy).

#### 4.2.2 Bezpieczeństwo

- Aplikacja musi być zgodna z przepisami RODO, zapewniając ochronę danych osobowych użytkowników.

- Dane użytkowników muszą być szyfrowane, zarówno podczas przesyłania (SSL/TLS), jak i przechowywania (np. zaszyfrowane hasła).

- Użytkownicy muszą być chronieni przed atakami typu SQL injection, XSS (Cross-Site Scripting) oraz innymi zagrożeniami bezpieczeństwa aplikacji.

#### 4.2.3 Użyteczność

- Aplikacja musi być intuicyjna i łatwa w obsłudze, zarówno dla użytkowników prywatnych, jak i firm.

- System musi być w pełni responsywny, działający płynnie zarówno na urządzeniach mobilnych, jak i stacjonarnych.

- Interfejs użytkownika musi być prosty, z jasnym podziałem funkcji i narzędzi do zarządzania ogłoszeniami.

#### 4.2.4 Skalowalność

- Aplikacja musi być skalowalna, aby mogła obsłużyć rosnącą liczbę użytkowników i ogłoszeń bez spadku wydajności.

- System musi umożliwiać łatwą rozbudowę o nowe funkcje w przyszłości, takie jak integracje z zewnętrznymi serwisami czy dodatkowe funkcjonalności.

#### 4.2.5 Zgodność

- Aplikacja musi być zgodna z przeglądarkami internetowymi takimi jak Chrome, Firefox, Safari i Edge.

- System musi działać poprawnie na różnych systemach operacyjnych (Windows, macOS, Android, iOS).

#### 4.2.6 Utrzymanie i monitorowanie

- System musi być łatwy do utrzymania i aktualizacji, z możliwością wdrażania poprawek i nowych funkcji bez przerw w działaniu.

- Powinien być wdrożony mechanizm monitorowania działania aplikacji w czasie rzeczywistym (np. systemy monitorowania logów, alertów o błędach).

</br>
</br>

<!-- Section 5 -->

## 5. Analiza funkcjonalna (Diagramy przypadków użycia) 📊

W tej sekcji przedstawione są diagramy przypadków użycia, które ilustrują interakcje między użytkownikami a systemem **Otosamochód**. Diagramy te obrazują, jak różne grupy użytkowników (np. osoby prywatne, firmy, sprzedawcy) wchodzą w interakcję z aplikacją, korzystając z jej głównych funkcji. Każdy diagram przedstawia konkretne przypadki użycia, wraz z opisem, jakie operacje są wykonywane i jakie role pełnią użytkownicy w systemie.

### 5.1 Logowanie i rejestracja

![Logowanie i rejestracja](./images/5_functional_analysis/login_register.svg)

**Opis diagramu**:

Ten diagram przedstawia proces interakcji między użytkownikami a systemem podczas rejestracji i logowania. Niezarejestrowany użytkownik może założyć konto lub zalogować się, jeśli już posiada dane dostępowe. System odpowiada za weryfikację wprowadzonych informacji, autoryzację użytkowników i zarządzanie sesjami. Istnieje również możliwość resetowania hasła przez użytkowników, co uruchamia proces weryfikacji e-maila.

### 5.2 Dodawanie ogłoszenia sprzedaży samochodu

![Dodawanie ogłoszenia](./images/5_functional_analysis/add_listing.svg)

**Opis diagramu**:

Ten diagram pokazuje proces dodawania ogłoszenia przez użytkownika zarejestrowanego. Użytkownik wprowadza szczegóły pojazdu, takie jak marka, model, rocznik, cena oraz zdjęcia, a system zapisuje dane ogłoszenia. Użytkownik może również edytować istniejące ogłoszenia lub usuwać je, gdy stają się nieaktualne. System zarządza wszystkimi operacjami, w tym przechowywaniem danych ogłoszeń w bazie.

### 5.3 Wyszukiwanie i filtrowanie ogłoszeń

![Wyszukiwanie i filtrowanie](./images/5_functional_analysis/search_filter.svg)

**Opis diagramu**:

Diagram ten przedstawia proces wyszukiwania i filtrowania ogłoszeń na platformie. Zarówno użytkownicy zarejestrowani, jak i niezarejestrowani, mogą przeszukiwać bazę ogłoszeń według określonych kryteriów, takich jak marka, model, cena, lokalizacja itp. System odpowiada za przetwarzanie zapytań i zwracanie wyników zgodnych z preferencjami użytkownika.

### 5.4 Przeglądanie ogłoszeń i mapa lokalizacji

![Przeglądanie ogłoszeń](./images/5_functional_analysis/view_listing.svg)

**Opis diagramu**:

Ten diagram przedstawia proces przeglądania ogłoszeń oraz korzystania z mapy lokalizacji pojazdów. Użytkownicy mogą przeglądać szczegółowe informacje o pojazdach oraz wyświetlać ich lokalizację na mapie dzięki integracji z Google Maps. System obsługuje wyświetlanie danych z ogłoszeń oraz prezentuje lokalizacje pojazdów na mapie.

### 5.5 Kontakt z użytkownikiem (sprzedawcą)

![Kontakt z użytkownikiem](./images/5_functional_analysis/contact_user.svg)

**Opis diagramu**:

Diagram ten przedstawia proces kontaktu między kupującym a sprzedawcą. Użytkownik może wysłać wiadomość do sprzedawcy za pośrednictwem formularza kontaktowego, a system przesyła wiadomość do sprzedawcy, który otrzymuje powiadomienie. Komunikacja między użytkownikami odbywa się w systemie, który dodatkowo wysyła powiadomienia e-mailowe do sprzedawcy.

### 5.6 Zarządzanie kontem użytkownika

![Zarządzanie kontem](./images/5_functional_analysis/manage_account.svg)
  
**Opis diagramu**:

Ten diagram przedstawia proces zarządzania kontem użytkownika. Użytkownik zarejestrowany może edytować swoje dane profilowe (np. e-mail, imię i nazwisko) oraz zmieniać hasło. Ponadto użytkownik może zarządzać swoimi ogłoszeniami, przeglądać je, edytować lub usuwać. System przechowuje i aktualizuje wszystkie dane związane z kontem użytkownika.

### Podsumowanie

Każdy z tych diagramów przypadków użycia prezentuje kluczowe interakcje między użytkownikami a systemem **Otosamochód**. Dzięki temu możliwe jest dokładne zrozumienie, jak różne funkcje aplikacji są realizowane i jakie operacje są obsługiwane przez system na poziomie funkcjonalnym. Sekcja ta stanowi integralną część dokumentacji, wyjaśniającą zachowanie systemu z perspektywy użytkownika.

</br>
</br>

<!-- Section 6 -->

## 6. Architektura techniczna 🛠️

W tej sekcji omówimy technologie oraz strukturę techniczną, które zostaną wykorzystane w projekcie **Otosamochód**, a także przedstawimy diagramy klas ilustrujące relacje między głównymi komponentami systemu.

### 6.1 Technologie użyte w projekcie

#### Technologie front-endowe

- **TypeScript**:  
  TypeScript to nadzbiór JavaScript dodający statyczne typowanie. Pozwala na wczesne wykrywanie błędów, ułatwia czytelność kodu i współpracę w zespole. Dzięki temu zarządzanie dużymi komponentami w aplikacji staje się bardziej efektywne.

- **React**:  
  React to biblioteka JavaScript służąca do budowy interfejsów użytkownika. Umożliwia tworzenie dynamicznych i responsywnych komponentów, co pozwoli na zbudowanie szybkiego i interaktywnego front-endu obsługującego funkcje takie jak wyszukiwanie, przeglądanie oraz zarządzanie ogłoszeniami.

- **MUI (Material-UI)**:  
  MUI to biblioteka komponentów UI oparta na wzorcach projektowych Material Design. Ułatwia tworzenie nowoczesnych i spójnych interfejsów użytkownika, zapewniając responsywność na różnych urządzeniach.

#### Technologie back-endowe

- **PHP**:  
  PHP to skryptowy język programowania używany do tworzenia aplikacji webowych po stronie serwera. W projekcie **Otosamochód** PHP będzie wykorzystywany do budowy logiki biznesowej, obsługi zapytań HTTP, interakcji z bazą danych oraz autoryzacji użytkowników.

### Baza danych

- **SQL (np. MySQL lub PostgreSQL)**:  
  Relacyjna baza danych SQL pozwala na efektywne zarządzanie danymi związanymi z ogłoszeniami, użytkownikami i innymi elementami systemu. Umożliwia definiowanie relacji między danymi, co ułatwia skalowalność i tworzenie zaawansowanych zapytań.

#### Integracje

- **Google Maps API**:  
  Integracja z Google Maps umożliwi użytkownikom lokalizowanie pojazdów na mapie. Pozwoli to na wyświetlanie wyników wyszukiwania w oparciu o lokalizację oraz precyzyjne wyszukiwanie pojazdów w określonym promieniu.

#### Chmura i infrastruktura

- **Google Cloud (planowane)**:  
  Planowane jest wdrożenie aplikacji na platformie Google Cloud, co zapewni skalowalność i niezawodność. Usługi takie jak Google Cloud SQL i Google Compute Engine umożliwią łatwe zarządzanie, monitorowanie i skalowanie aplikacji w zależności od potrzeb.

### 6.2 Diagramy klas (Class Diagrams)

Aby lepiej zrozumieć strukturę techniczną aplikacji, przedstawiamy diagramy klas, które ilustrują główne komponenty systemu oraz relacje między nimi.

#### 6.2.1. Relacja między User a Listing

![Diagram klas User i Listing](./images/6_technical_architecture/class/user_listing_relation.svg)

**Opis diagramu**:  
Ten diagram przedstawia relację między klasami **User** i **Listing**. Pokazuje, że jeden użytkownik może posiadać wiele ogłoszeń (relacja 1:N). Klasa **User** zawiera podstawowe informacje o użytkowniku, takie jak imię, nazwisko, email i hasło, oraz metody związane z zarządzaniem kontem. Klasa **Listing** reprezentuje ogłoszenie i zawiera informacje takie jak tytuł, opis, cena, data dodania, lokalizacja oraz zdjęcia.

#### 6.2.2. Relacja między Listing a Vehicle

![Diagram klas Listing i Vehicle](./images/6_technical_architecture/class/listing_vehicle_relation.svg)

**Opis diagramu**:  
Diagram pokazuje relację jeden do jednego między **Listing** a **Vehicle**, co oznacza, że każde ogłoszenie dotyczy jednego pojazdu. Klasa **Vehicle** zawiera szczegółowe dane techniczne pojazdu, takie jak marka, model, rocznik, przebieg, typ nadwozia i inne. Ta separacja pozwala na lepszą organizację danych i możliwość ponownego wykorzystania klasy **Vehicle** w przyszłości.

#### 6.2.3. Relacje User z Message jako nadawca i odbiorca

![Diagram klas User i Message](./images/6_technical_architecture/class/user_message_relation.svg)

**Opis diagramu**:  
Ten diagram ilustruje, że użytkownik może być zarówno nadawcą, jak i odbiorcą wiadomości. Klasa **Message** umożliwia komunikację między użytkownikami platformy. Zawiera treść wiadomości, datę wysłania oraz referencje do nadawcy i odbiorcy.

#### 6.2.4. Relacja między Message a Listing

![Diagram klas Message i Listing](./images/6_technical_architecture/class/message_listing_relation.svg)

**Opis diagramu**:  
Diagram pokazuje, że wiadomość może być powiązana z konkretnym ogłoszeniem. Jest to szczególnie przydatne, gdy komunikacja dotyczy szczegółów oferty. Dzięki temu zarówno nadawca, jak i odbiorca mogą łatwo odnieść się do konkretnego ogłoszenia podczas komunikacji.

### 6.3 Diagramy sekwencji (Sequence Diagrams)

#### 6.3.1. Rejestracja nowego użytkownika

![Rejestracja użytkownika](./images/6_technical_architecture/sequence/register_new_user.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces rejestracji nowego użytkownika w aplikacji **Otosamochód**:

1. **Użytkownik** otwiera stronę rejestracji w interfejsie użytkownika (UI).
2. Użytkownik wypełnia formularz rejestracyjny, podając wymagane dane (np. adres e-mail, hasło).
3. Interfejs użytkownika (UI) przesyła dane rejestracyjne do backendu.
4. Backend wysyła zapytanie do bazy danych (DB), aby sprawdzić, czy podany adres e-mail już istnieje.
5. **Warunek:**
   - **Jeśli adres e-mail istnieje** w bazie danych:
     - Backend zwraca komunikat o błędzie do UI z informacją, że e-mail jest już zarejestrowany.
     - UI wyświetla użytkownikowi komunikat o błędzie.
   - **Jeśli adres e-mail nie istnieje**:
     - Backend zapisuje nowego użytkownika w bazie danych.
     - Baza danych potwierdza zapisanie nowego użytkownika.
     - Backend wysyła do UI informację o pomyślnej rejestracji.
     - UI wyświetla użytkownikowi potwierdzenie udanej rejestracji.

#### 6.3.2. Logowanie użytkownika

![Logowanie użytkownika](./images/6_technical_architecture/sequence/login.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces logowania użytkownika do aplikacji **Otosamochód**:

1. **Użytkownik** otwiera stronę logowania w interfejsie użytkownika (UI).
2. Użytkownik wprowadza swój adres e-mail i hasło w formularzu logowania.
3. Interfejs użytkownika (UI) przesyła dane logowania do backendu.
4. Backend wysyła zapytanie do bazy danych (DB), aby zweryfikować, czy podany e-mail istnieje i czy hasło jest poprawne.
5. **Warunek:**
   - **Jeśli dane logowania są poprawne**:
     - Backend zwraca do UI potwierdzenie pomyślnego logowania.
     - UI przekierowuje użytkownika do jego panelu użytkownika.
   - **Jeśli dane logowania są niepoprawne**:
     - Backend zwraca do UI komunikat o błędzie z informacją, że e-mail lub hasło są nieprawidłowe.
     - UI wyświetla użytkownikowi komunikat o błędzie.

#### 6.3.3. Dodawanie nowego ogłoszenia

![Dodawanie ogłoszenia](./images/6_technical_architecture/sequence/add_listing.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces dodawania nowego ogłoszenia przez użytkownika w aplikacji **Otosamochód**:

1. **Użytkownik** otwiera formularz dodawania ogłoszenia w interfejsie użytkownika (UI).
2. Użytkownik wypełnia formularz, podając szczegółowe informacje o pojeździe, takie jak marka, model, rocznik, przebieg, cena, opis oraz dodaje zdjęcia.
3. Interfejs użytkownika (UI) przesyła wprowadzone dane do backendu.
4. Backend dokonuje walidacji otrzymanych danych, sprawdzając ich poprawność i kompletność.
5. **Warunek:**
   - **Jeśli dane są poprawne**:
     - Backend zapisuje ogłoszenie w bazie danych (DB), tworząc wpis dla nowego ogłoszenia oraz powiązanego pojazdu.
     - Baza danych potwierdza zapisanie ogłoszenia.
     - Backend zwraca do UI informację o pomyślnym dodaniu ogłoszenia.
     - UI wyświetla użytkownikowi potwierdzenie dodania ogłoszenia.
   - **Jeśli dane są niepoprawne**:
     - Backend zwraca do UI komunikat o błędach walidacji (np. brak wymaganych pól, niepoprawne formaty danych).
     - UI wyświetla użytkownikowi komunikat o błędach, umożliwiając poprawienie danych w formularzu.

#### 6.3.4. Wyszukiwanie i filtrowanie

![Wyszukiwanie i filtrowanie](./images/6_technical_architecture/sequence/search_filter_listing.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces wyszukiwania i filtrowania ogłoszeń przez użytkownika w aplikacji **Otosamochód**:

1. **Użytkownik** otwiera stronę wyszukiwania w interfejsie użytkownika (UI).
2. Użytkownik wprowadza kryteria wyszukiwania i filtrowania, takie jak marka, model, cena, lokalizacja, rocznik itp.
3. Interfejs użytkownika (UI) przesyła kryteria wyszukiwania do backendu.
4. Backend generuje odpowiednie zapytanie do bazy danych na podstawie otrzymanych kryteriów.
5. Backend wykonuje zapytanie do bazy danych (DB).
6. Baza danych zwraca do backendu listę ogłoszeń spełniających kryteria wyszukiwania.
7. Backend przesyła wyniki do UI.
8. Interfejs użytkownika (UI) wyświetla użytkownikowi listę znalezionych ogłoszeń.

#### 6.3.5. Kontakt ze sprzedawcą

![Kontakt ze sprzedawcą](./images/6_technical_architecture/sequence/seller_contact.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces kontaktu użytkownika ze sprzedawcą w aplikacji **Otosamochód**:

1. **Użytkownik** przegląda szczegóły wybranego ogłoszenia w interfejsie użytkownika (UI).
2. Użytkownik wypełnia formularz kontaktowy, wpisując treść wiadomości do sprzedawcy.
3. Interfejs użytkownika (UI) przesyła treść wiadomości oraz ID ogłoszenia do backendu.
4. Backend waliduje otrzymane dane (np. sprawdza, czy treść wiadomości nie jest pusta).
5. Backend zapisuje wiadomość w bazie danych (DB), powiązując ją z ogłoszeniem oraz użytkownikami (nadawcą i odbiorcą).
6. Backend korzysta z usługi e-mail (EmailService), aby wysłać powiadomienie e-mail do sprzedawcy o nowej wiadomości.
7. **Sprzedawca** otrzymuje e-mail z informacją o nowej wiadomości od potencjalnego kupującego.
8. Backend zwraca do UI potwierdzenie pomyślnego wysłania wiadomości.
9. UI wyświetla użytkownikowi potwierdzenie wysłania wiadomości do sprzedawcy.

#### 6.3.6. Edycja istniejącego ogłoszenia

![Edycja ogłoszenia](./images/6_technical_architecture/sequence/edit_listing.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces edycji istniejącego ogłoszenia przez użytkownika w aplikacji **Otosamochód**:

1. **Użytkownik** loguje się do aplikacji i otwiera swój panel użytkownika.
2. Użytkownik wybiera ogłoszenie, które chce edytować z listy swoich ogłoszeń.
3. Interfejs użytkownika (UI) wysyła do backendu żądanie pobrania danych wybranego ogłoszenia, przekazując jego ID.
4. Backend pobiera dane ogłoszenia z bazy danych (DB).
5. Baza danych zwraca dane ogłoszenia do backendu.
6. Backend przesyła dane ogłoszenia do UI.
7. UI wyświetla użytkownikowi formularz edycji z wypełnionymi aktualnymi danymi ogłoszenia.
8. Użytkownik wprowadza zmiany w formularzu edycji.
9. UI przesyła zaktualizowane dane ogłoszenia do backendu.
10. Backend dokonuje walidacji otrzymanych danych, sprawdzając ich poprawność i kompletność.
11. **Warunek**:
    - **Jeśli dane są poprawne**:
      - Backend aktualizuje ogłoszenie w bazie danych (DB).
      - Baza danych potwierdza pomyślną aktualizację.
      - Backend zwraca do UI informację o pomyślnej aktualizacji ogłoszenia.
      - UI wyświetla użytkownikowi potwierdzenie zaktualizowania ogłoszenia.
    - **Jeśli dane są niepoprawne**:
      - Backend zwraca do UI komunikat o błędach walidacji (np. brak wymaganych pól, nieprawidłowe formaty danych).
      - UI wyświetla użytkownikowi komunikat o błędach, umożliwiając poprawienie danych w formularzu.

#### 6.3.7. Usuwanie ogłoszenia

![Usuwanie ogłoszenia](./images/6_technical_architecture/sequence/delete_listing.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces usuwania istniejącego ogłoszenia przez użytkownika w aplikacji **Otosamochód**:

1. **Użytkownik** loguje się do aplikacji i otwiera swój panel użytkownika.
2. Użytkownik wybiera ogłoszenie, które chce usunąć, z listy swoich ogłoszeń.
3. Interfejs użytkownika (UI) wyświetla prośbę o potwierdzenie usunięcia, aby upewnić się, że użytkownik chce wykonać tę akcję.
4. Użytkownik potwierdza chęć usunięcia ogłoszenia.
5. UI wysyła do backendu żądanie usunięcia ogłoszenia, przekazując jego ID.
6. Backend weryfikuje uprawnienia użytkownika, sprawdzając, czy jest on właścicielem ogłoszenia i ma prawo do jego usunięcia.
7. Backend usuwa ogłoszenie z bazy danych (DB).
8. Baza danych potwierdza pomyślne usunięcie ogłoszenia.
9. Backend zwraca do UI informację o pomyślnym usunięciu ogłoszenia.
10. UI wyświetla użytkownikowi potwierdzenie usunięcia ogłoszenia.

#### 6.3.8. Resetowanie hasła

![Resetowanie hasła](./images/6_technical_architecture/sequence/password_reset.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces resetowania zapomnianego hasła przez użytkownika w aplikacji **Otosamochód**:

1. **Użytkownik** klika przycisk „Zapomniałem hasła” na stronie logowania.
2. Interfejs użytkownika (UI) wyświetla formularz do wprowadzenia adresu e-mail.
3. Użytkownik wprowadza swój adres e-mail i przesyła żądanie resetowania hasła.
4. UI przesyła żądanie resetowania hasła do backendu z podanym adresem e-mail.
5. Backend sprawdza w bazie danych (DB), czy podany adres e-mail istnieje.
6. **Warunek**:
   - **Jeśli adres e-mail istnieje**:
     - Backend generuje token resetowania hasła.
     - Backend zapisuje token oraz datę wygaśnięcia w bazie danych (DB).
     - Backend wysyła e-mail do użytkownika z linkiem resetującym hasło za pośrednictwem usługi e-mail (EmailService).
     - EmailService dostarcza e-mail z linkiem resetującym do użytkownika.
     - Backend zwraca do UI potwierdzenie wysłania e-maila.
     - UI wyświetla użytkownikowi komunikat o wysłaniu e-maila z instrukcjami resetowania hasła.
   - **Jeśli adres e-mail nie istnieje**:
     - Backend zwraca do UI potwierdzenie wysłania e-maila, nie ujawniając informacji o braku konta (dla zachowania prywatności użytkowników).
     - UI wyświetla użytkownikowi komunikat o wysłaniu e-maila z instrukcjami resetowania hasła.
7. **Użytkownik** otrzymuje e-mail z linkiem resetującym hasło i klika w ten link.
8. EmailService przekierowuje użytkownika do formularza wprowadzania nowego hasła w UI.
9. Użytkownik wprowadza nowe hasło i przesyła je do backendu wraz z tokenem.
10. Backend weryfikuje token resetowania hasła w bazie danych (DB).
11. **Warunek**:
    - **Jeśli token jest ważny**:
      - Backend aktualizuje hasło użytkownika w bazie danych (DB).
      - Backend inwaliduje użyty token, aby zapobiec jego ponownemu użyciu.
      - Backend zwraca do UI potwierdzenie pomyślnej zmiany hasła.
      - UI wyświetla użytkownikowi komunikat o pomyślnej zmianie hasła.
    - **Jeśli token jest nieprawidłowy lub wygasły**:
      - Backend zwraca do UI komunikat o błędzie resetowania hasła.
      - UI wyświetla użytkownikowi komunikat o błędzie resetowania hasła, sugerując ponowne żądanie resetowania.

#### 6.3.9. Przeglądanie szczegółów ogłoszenia

![Przeglądanie ogłoszenia](./images/6_technical_architecture/sequence/listing_details.svg)

**Opis diagramu**:

Ten diagram sekwencji przedstawia proces przeglądania szczegółów wybranego ogłoszenia przez użytkownika w aplikacji **Otosamochód**:

1. **Użytkownik** klika na konkretne ogłoszenie z listy dostępnych ofert w interfejsie użytkownika (UI).
2. Interfejs użytkownika (UI) wysyła żądanie do backendu, przekazując ID wybranego ogłoszenia, aby pobrać jego szczegółowe dane.
3. Backend wysyła zapytanie do bazy danych (DB), aby pobrać wszystkie informacje związane z danym ogłoszeniem oraz dane sprzedawcy.
4. Baza danych (DB) zwraca do backendu dane ogłoszenia oraz informacje o użytkowniku (sprzedawcy).
5. Backend przesyła szczegółowe dane ogłoszenia do UI, w tym informacje o pojeździe, opis, cenę, zdjęcia oraz dane kontaktowe sprzedawcy.
6. Interfejs użytkownika (UI) inicjuje żądanie do Google Maps API (Maps) w celu pobrania lokalizacji pojazdu na mapie.
7. Google Maps API (Maps) zwraca dane mapy z oznaczoną lokalizacją pojazdu.
8. UI wyświetla użytkownikowi szczegółowe informacje o ogłoszeniu, włącznie z mapą lokalizacji pojazdu, co umożliwia użytkownikowi lepsze zrozumienie położenia oferowanego pojazdu.

#### Podsumowanie diagramów sekwencji

Każdy z diagramów sekwencji przedstawia kluczowe procesy zachodzące w systemie **Otosamochód**, umożliwiając zrozumienie przepływu informacji oraz interakcji między użytkownikami a systemem. Diagramy resetowania hasła i przeglądania szczegółów ogłoszeń są istotnymi elementami dokumentacji, ponieważ opisują mechanizmy zapewniające bezpieczeństwo kont użytkowników oraz pełne informacje o ofertach.

### 6.4 Podsumowanie wyboru technologii i struktury

Wybór powyższych technologii oraz jasno zdefiniowana struktura klas gwarantują, że **Otosamochód** będzie aplikacją:

- **Responsywną i wydajną**: Dzięki użyciu React i MUI na froncie oraz efektywnej strukturze danych.
- **Bezpieczną i niezawodną**: Poprzez solidną logikę backendową w PHP i dobrze zaprojektowaną bazę danych SQL.
- **Skalowalną**: Planowane wdrożenie w chmurze Google Cloud zapewni elastyczność w obsłudze rosnącej liczby użytkowników.
- **Przyjazną dla użytkownika**: Intuicyjny interfejs oraz funkcjonalności takie jak integracja z Google Maps zwiększą satysfakcję użytkowników.
- **Łatwą w utrzymaniu i rozwoju**: Jasna architektura i dobrze zdefiniowane klasy ułatwią przyszłe prace nad aplikacją.
