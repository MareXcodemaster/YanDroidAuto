# Prywatność i uprawnienia w wersji 1.71

## Jakie dane są używane

* **Ułatwienia dostępu** pozwalają odczytywać okna i wykonywać czynności w interfejsie. Aplikacja sprawdza pakiet Yanosika, położenie jego okien, teksty i opisy elementów, m.in. prędkość, limit, rodzaj zdarzenia, pytania i odległość. Może uruchomić Yanosika, obsłużyć wybrane zgłoszenie, potwierdzenie lub anulowanie i wyświetlić własną nakładkę. Test przycisków może otworzyć i zamknąć menu. Podczas konfiguracji używaj telefonu na postoju.
* **Obraz okna** na Androidzie 14+ jest przetwarzany lokalnie tylko przy rozpoznawaniu symbolu w małym pionowym panelu ostrzeżenia Yanosika. Usługa pobiera obraz konkretnego okna, analizuje środek górnego znaku i zwalnia bitmapy po analizie. Nie wykonuje zrzutu całego ekranu. Do wyświetlenia służą grafiki YanDroidAuto.
* **Dostęp do powiadomień** jest opcjonalny. System może udostępnić powiadomienia z wielu aplikacji. Czytnik ostrzeżeń filtruje pakiet Yanosika przed odczytem treści. Usługa dostępności może również otrzymywać zdarzenia powiadomień Yanosika. Integracja muzyczna może odczytywać aktywne sesje multimedialne i zmiany utworu oraz kierować polecenia do odtwarzacza.
* **Pokazywanie powiadomień** umożliwia komunikat o pracy aplikacji i wybrane alerty. Ostrzeżenia i informacje o jeździe mogą zobaczyć osoby z dostępem do ekranu telefonu lub auta.
* **Ekran w czasie jazdy** może pozostać aktywny. Funkcja wygaszania zasłania wyświetlacz i może ukryć nakładki innych aplikacji. Telefon pozostaje odblokowany. Nie zostawiaj go bez nadzoru.
* **Android Auto** otrzymuje dane do wyświetlenia, w tym odległość i prędkość. Karta używa mechanizmu multimediów, w tym cichego sygnału do próby powrotu na boczny ekran. Może to wpływać na sterowanie innymi odtwarzaczami.

## Przechowywanie i usuwanie

YanDroidAuto przechowuje preferencje lokalnie. Bieżące odczyty są przetwarzane w pamięci procesu. Ta wersja nie zapisuje historii trasy, obrazów panelu ani plików diagnostycznych z odczytami i kliknięciami. System Android może prowadzić własne dzienniki. Aktualizacja nie usuwa automatycznie danych starszych wersji. Wyczyszczenie danych aplikacji usuwa lokalne ustawienia oraz wcześniejsze pliki wewnętrzne.

Wersja 1.71 nie żąda uprawnień do Internetu, lokalizacji GPS, mikrofonu ani galerii. Nie ma własnego serwera ani analityki. Czynności w Yanosiku mogą spowodować przesłanie danych przez Yanosika, w tym lokalizacji zgłoszenia. Yanosik, Android Auto i odtwarzacz działają na własnych zasadach.

Usługę wyłączysz w ustawieniach dostępności Androida. Dostęp do powiadomień znajdziesz w specjalnym dostępie aplikacji. Pokazywanie powiadomień wyłączysz w informacjach o aplikacji. Możesz również zamknąć YanDroidAuto z menu lub je odinstalować.

## Kontakt

Projekt prowadzi [MareXcodemaster](https://github.com/MareXcodemaster). Pytania ogólne można zadać w [Issues](https://github.com/MareXcodemaster/YanDroidAuto/issues). Jest to kanał publiczny. Nie zamieszczaj tam danych osobowych, lokalizacji ani logów.
