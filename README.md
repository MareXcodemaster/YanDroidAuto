# YanDroidAuto 1.70

Ostrzeżenia drogowe na bocznym ekranie Android Auto. Aplikacja odczytuje dane z pływającej ikonki Yanosika na telefonie i pokazuje je obok nawigacji. W menu możesz wybrać rodzaj zgłoszenia, a przy aktywnym pytaniu potwierdzić lub odrzucić zdarzenie.

**[Pobierz YanDroidAuto 1.70 na Androida (APK)](https://github.com/MareXcodemaster/YanDroidAuto/releases/download/v1.70/YanDroidAuto-1.70.apk)**

[Opis wydania](https://github.com/MareXcodemaster/YanDroidAuto/releases/tag/v1.70) · [Prywatność i uprawnienia](PRIVACY.md)

## Przed instalacją

- To wersja testowa. Wymaga Androida 9 lub nowszego, osobno zainstalowanego Yanosika i zgodnego zestawu Android Auto do wyświetlania danych w aucie.
- Pobierz plik APK na telefon, otwórz go i postępuj zgodnie z komunikatami Androida. Jeśli system poprosi o zgodę na instalację z tego źródła, sprawdź pochodzenie pliku. Po instalacji możesz cofnąć zgodę.
- Starsze kompilacje prywatne mogą mieć inny podpis. Android może wtedy odmówić aktualizacji. Odinstalowanie starej aplikacji usuwa jej ustawienia.
- Dostępność karty i pełnego menu zależy od telefonu i wersji Android Auto. Na niektórych zestawach aplikacja zainstalowana z APK może się nie pojawić.
- Wykonaj konfigurację i testy na postoju. Tryb pokazu działa na danych przykładowych i nie wysyła zgłoszeń.

## Pierwsze uruchomienie

1. Na postoju włącz w Yanosiku pływającą ikonkę na telefonie. Wróć na pulpit i sprawdź, czy widać prędkość.
2. Otwórz YanDroidAuto i przejdź przez konfigurację. Przed włączeniem usługi dostępności przeczytaj [opis uprawnień](PRIVACY.md).
3. Na telefonie możesz włączyć pokaz przykładowej trasy. Zakończ pokaz przed jazdą.
4. W Android Auto wybierz inną nawigację niż mapa Yanosika. Kiedy Yanosik ukryje pływającą ikonkę, odczyt z niej ustanie.
5. Otwórz YanDroidAuto. W widoku dzielonym karta może ustąpić odtwarzaczowi muzyki. Po zmianie utworu aplikacja domyślnie próbuje wrócić po 3 sekundach. Ostateczny układ i liczbę skrótów ustala Android Auto.

## Jak czytać ostrzeżenia

Aplikacja dobiera własną grafikę do tekstu zdarzenia. Może też dopasować świeże powiadomienie na podstawie odległości. Na Androidzie 14 i nowszym, gdy brakuje tekstu, próbuje odróżnić kontrolę, fotoradar i wypadek po kolorze oraz kształcie symbolu w oknie Yanosika. To metoda eksperymentalna. Może się pomylić. Pozostałe zdarzenia wymagają opisu tekstowego do precyzyjnego rozpoznania.

Trójkąt oznacza zagrożenie lub nieznany typ. Strzałka w pokazie jest symulowana. W rzeczywistym odczycie aplikacja nie odtwarza kierunku z obrazu. Zmiana odległości nie określa strony drogi. Brak ostrzeżenia nie oznacza bezpiecznej drogi. Zgłoszenie poza pokazem może zostać przekazane przez Yanosika innym kierowcom.

## O projekcie

YanDroidAuto jest niezależnym, nieoficjalnym projektem społecznościowym. Nie jest powiązany z Yanosik S.A. ani Google. Do działania wymaga osobno zainstalowanej aplikacji Yanosik. Wszystkie znaki towarowe należą do ich właścicieli.

Repozytorium zawiera opis i politykę prywatności. Instalator APK znajdziesz w sekcji Releases. Kod źródłowy pozostaje prywatny.

Pytania i uwagi możesz zgłaszać w [Issues](https://github.com/MareXcodemaster/YanDroidAuto/issues). Zgłoszenia są publiczne. Usuń z nich dane osobowe, adresy i identyfikatory urządzenia. Nie zamieszczaj zrzutów map ani dzienników telefonu.
