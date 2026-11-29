# 🏋️ gymWK Pro

**Nowoczesna aplikacja do planowania, rejestrowania i analizowania treningów siłowych.**

gymWK Pro to rozbudowany tracker treningowy zaprojektowany z myślą o osobach, które chcą mieć pełną kontrolę nad swoim planem treningowym, progresją siłową i historią ćwiczeń. Aplikacja łączy intuicyjny interfejs w stylu Liquid Glass z rozbudowanym katalogiem ćwiczeń, indywidualnymi ustawieniami treningowymi oraz szczegółową analizą postępów.

Projekt stawia na wygodę użytkowania, szybkie zapisywanie wyników i możliwość dopasowania treningu do własnych potrzeb.

---

## ✨ Najważniejsze funkcje

### 🏠 Dashboard – centrum treningowe
- Podgląd aktywności treningowej.
- Kalendarz aktywności i tygodniowy przegląd treningów.
- Statystyki treningowe i podsumowanie aktywności.
- Monitorowanie aktualnej masy ciała.
- Podgląd postępów i objętości treningowej.
- Notatka użytkownika dostępna z poziomu głównego ekranu.

### 📋 Plany treningowe
- Tworzenie własnych planów treningowych.
- Przypisywanie rutyn do konkretnych dni tygodnia.
- Konfigurowanie harmonogramu treningowego.
- Możliwość pomijania zaplanowanego treningu.
- Łączenie wielu rutyn w jeden plan.
- Szybkie uruchamianie treningu z poziomu planu.

### 💪 Rutyny i ćwiczenia
- Tworzenie i edycja własnych rutyn.
- Dodawanie, usuwanie i zmiana kolejności ćwiczeń.
- Obsługa superserii.
- Konfiguracja liczby serii i zakresu powtórzeń.
- Serie rozgrzewkowe, robocze i drop sety.
- Możliwość tworzenia własnych ćwiczeń.
- Indywidualny czas odpoczynku dla każdego ćwiczenia.

### 🎯 Indywidualna historia ćwiczeń
Każde ćwiczenie może korzystać z jednego z dwóch trybów zapisywania wyników:

- **Tryb globalny** – ćwiczenie korzysta ze wspólnej historii i progresji niezależnie od rutyny.
- **Tryb indywidualny** – ćwiczenie posiada oddzielną historię i progresję przypisaną do konkretnego wystąpienia w planie treningowym.

Przykład: biceps wykonywany w poniedziałek może mieć osobną historię ciężarów niż biceps wykonywany w środę.

### ⏱️ Aktywny trening
- Interaktywny ekran prowadzenia treningu.
- Rejestrowanie ciężaru i liczby powtórzeń.
- Oznaczanie wykonanych i pominiętych serii.
- Obsługa różnych typów serii.
- Automatyczny timer odpoczynku.
- Indywidualny czas przerwy przypisany do ćwiczenia.
- Możliwość ręcznego uruchomienia, zatrzymania i regulowania timera.
- Licznik czasu trwania treningu.
- Szacowanie pozostałego czasu treningu.
- Automatyczne zapisywanie aktywnego treningu.
- Wygodna klawiatura numeryczna do szybkiego wprowadzania wyników.

### 📚 Katalog ćwiczeń
- Rozbudowana baza obejmująca ponad 1100 ćwiczeń.
- Polskie nazwy ćwiczeń.
- Wyszukiwanie po nazwie.
- Filtrowanie według kategorii i głównej partii mięśniowej.
- Możliwość uwzględnienia mięśni pobocznych.
- Animowane podglądy ćwiczeń.
- Szczegółowe informacje o ćwiczeniach.
- Możliwość dodawania własnych pozycji do katalogu.

Wyszukiwarka wykorzystuje opóźnione filtrowanie, aby ograniczyć niepotrzebne odświeżanie wyników podczas wpisywania tekstu.

### 📈 Analiza i progresja
- Historia wykonanych treningów.
- Podsumowania po zakończeniu treningu.
- Analiza objętości treningowej.
- Monitorowanie progresji ciężarowej.
- Proponowanie kolejnych ciężarów na podstawie wcześniejszych wyników.
- Statystyki tygodniowe i miesięczne.
- Wykresy postępów.
- Analiza zaangażowania poszczególnych grup mięśniowych.

### 🧬 Anatomiczna mapa mięśni
- Wizualizacja zaangażowania grup mięśniowych.
- Rozróżnienie mięśni głównych i pobocznych.
- Analiza aktywności mięśniowej na podstawie zapisanych treningów.
- Podgląd obciążenia mięśni w wybranym okresie.
- Wizualne przedstawienie rozkładu pracy mięśni.

### ⚖️ Pomiary i sylwetka
- Zapisywanie pomiarów masy ciała.
- Historia pomiarów.
- Dodawanie zdjęć sylwetki.
- Galeria zdjęć progresu.
- Porównywanie zmian sylwetki w czasie.
- Kalendarz pomiarów i zdjęć.

### 📅 Historia i kalendarz
- Przegląd wcześniejszych treningów.
- Szczegółowe podsumowania wykonanych sesji.
- Kalendarz aktywności.
- Historia pomiarów i postępów.
- Statystyki regularności treningowej.

### 💾 Kopie zapasowe danych
- Eksport danych aplikacji do pliku JSON.
- Import wcześniej zapisanej kopii zapasowej.
- Możliwość przenoszenia danych i odtwarzania historii.
- Lokalna baza danych oparta na IndexedDB.

---

## 🎨 Interfejs i doświadczenie użytkownika

Aplikacja wykorzystuje nowoczesny styl **Liquid Glass**, z naciskiem na czytelność, płynność i wygodę obsługi.

- Ciemny interfejs.
- Przezroczyste elementy i efekty rozmycia.
- Animowane karty i przejścia.
- Responsywny układ dostosowany do telefonów i komputerów.
- Interfejs zoptymalizowany pod obsługę dotykową.
- Możliwość dodania aplikacji do ekranu głównego telefonu.
- Tryb samodzielnego okna aplikacji (PWA).

---

## 🛠️ Technologie

Projekt wykorzystuje:

| Technologia | Zastosowanie |
|---|---|
| HTML5 | Struktura aplikacji |
| CSS3 | Stylowanie i animacje |
| JavaScript | Logika i interakcje |
| Tailwind CSS | System stylowania interfejsu |
| Dexie.js | Obsługa bazy IndexedDB |
| IndexedDB | Lokalna baza danych |
| SVG | Wizualizacje i mapa mięśni |
| PWA | Instalacja aplikacji na urządzeniach |

Dodatkowo aplikacja korzysta z zewnętrznych zasobów do katalogu ćwiczeń i wizualizacji anatomicznych.

---

## 🚀 Uruchomienie

Aplikacja jest przygotowana jako projekt oparty na pojedynczym pliku HTML.

### Lokalnie
1. Pobierz plik `index.html`.
2. Otwórz go w nowoczesnej przeglądarce.
3. Korzystaj z aplikacji.

### GitHub Pages
1. Utwórz repozytorium na GitHubie.
2. Dodaj plik `index.html` do głównego katalogu repozytorium.
3. Przejdź do **Settings → Pages**.
4. Wybierz publikowanie z gałęzi `main` i katalogu `/root`.
5. Zapisz ustawienia i poczekaj na publikację.

Po opublikowaniu aplikacja będzie dostępna pod adresem GitHub Pages.

---

## 🔐 Dane i prywatność

Dane treningowe są przechowywane lokalnie w przeglądarce użytkownika za pomocą IndexedDB.

Aplikacja nie wymaga zakładania konta ani logowania do własnego serwera. Dane nie są automatycznie synchronizowane pomiędzy urządzeniami, dlatego warto regularnie wykonywać kopie zapasowe.

Należy pamiętać, że wyczyszczenie danych przeglądarki lub zmiana urządzenia może spowodować utratę lokalnych danych, jeśli wcześniej nie wykonano eksportu.

---

## 🗺️ Rozwój projektu

gymWK Pro jest rozwijany jako osobisty projekt, którego celem jest stworzenie kompletnego narzędzia do prowadzenia treningów siłowych.

Priorytety rozwoju:
- dalsze usprawnianie interfejsu;
- rozbudowa analizy progresji;
- rozwój indywidualnych ustawień ćwiczeń;
- ulepszanie statystyk i wizualizacji;
- optymalizacja działania na urządzeniach mobilnych;
- dalsza rozbudowa katalogu ćwiczeń.

---

## 📌 Informacje

**Nazwa projektu:** gymWK Pro  
**Typ projektu:** Aplikacja webowa / PWA  
**Przeznaczenie:** Planowanie i monitorowanie treningów siłowych  
**Interfejs:** Liquid Glass  
**Baza danych:** IndexedDB  
**Autor:** Wiktor Kułak indeks.html cała reszta FORK!!!

---

*Train smarter. Track your progress. Build yourself.*

