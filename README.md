# YanDroidAuto 1.72

Ostrzeżenia drogowe na bocznym ekranie Android Auto. Aplikacja odczytuje dane z pływającej ikonki Yanosika na telefonie i pokazuje je obok nawigacji. W menu możesz wybrać rodzaj zgłoszenia, a przy aktywnym pytaniu potwierdzić lub odrzucić zdarzenie.

**[Pobierz YanDroidAuto 1.72 na Androida (APK)](https://github.com/MareXcodemaster/YanDroidAuto/releases/download/v1.72/YanDroidAuto-1.72.apk)**

[Opis wydania](https://github.com/MareXcodemaster/YanDroidAuto/releases/tag/v1.72) · [Prywatność i uprawnienia](PRIVACY.md)

## Galeria

### Cały ekran Android Auto z muzyką i ostrzeżeniami

Po zmianie utworu obok mapy widać odtwarzacz. YanDroidAuto domyślnie po 3 sekundach próbuje przywrócić kartę ostrzeżeń. Muzyka może nadal grać w tle. O tym, która karta pozostanie na ekranie, decyduje Android Auto.

![Symulacja zmiany utworu, powrotu ostrzeżeń, otwierania menu i cofania zgłoszenia](galeria/android-auto.gif)

[Film MP4 bez dźwięku · 19 s](https://raw.githubusercontent.com/MareXcodemaster/YanDroidAuto/main/galeria/android-auto.mp4) · [Trzy widoki na jednej grafice](galeria/widoki.png)

**Jak czytać animację** — niebieskie kółka wskazują miejsca dotknięcia. Po otwarciu menu wybierz **Zagrożenie → Prace drogowe**. Przycisk **Anuluj** pozwala cofnąć wybór.

Widoki YanDroidAuto pochodzą z emulatora. Mapa, odtwarzacz, utwory i przełączenie karty to ilustracja przykładowego przebiegu. Dolny pasek z opisami dodano do prezentacji.

Tak wygląda tryb pokazu w emulatorze Android Auto. Nagrania są przyspieszone. Prędkości, odległości i kierunki są przykładowe. Podczas pokazu aplikacja nie wysyła zgłoszeń.

### Ostrzeżenia na bocznym ekranie

| Kontrola · animacja | Fotoradar | Pomiar odcinkowy |
|:---:|:---:|:---:|
| [![Odległość maleje, a na końcu pojawia się pytanie o potwierdzenie kontroli](galeria/kontrola.gif)](galeria/kontrola.gif) | [![Fotoradar za 244 m i przekroczenie limitu 70 km/h](galeria/fotoradar.png)](galeria/fotoradar.png) | [![Odcinkowy pomiar prędkości za 359 m](galeria/odcinek.png)](galeria/odcinek.png) |

Pomarańczowy pierścień wypełnia się w miarę zbliżania się do zdarzenia. Gdy przekroczysz limit, prędkość zmieni kolor na czerwony. Jeśli pojawi się pytanie o zdarzenie, wybierz **✓** lub **✕**.

### Jak zgłosić i cofnąć zdarzenie

Wybierz **Zagrożenie → Prace drogowe**. Jeśli to pomyłka, dotknij **Anuluj**, zanim zniknie pasek pod ikoną.

![Wybór prac drogowych w menu zagrożeń, odliczanie i potwierdzenie anulowania](galeria/zgloszenie.gif)

### Menu z aktywnym ostrzeżeniem

Obok przycisków zgłaszania widać prędkość, limit i odległość do fotoradaru. Trzy kropki przy ikonie oznaczają dodatkowe opcje.

![Menu zgłoszeń z prędkością 73 km/h i fotoradarem za 412 m](galeria/menu.png)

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
