# VidDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**Od skopiowanego linku do filmu w MP4 lub MKV.**

VidDownloader pobiera filmy z obsługiwanych linków do YouTube, rolek na Instagramie i filmów na Facebooku. Obsługuje pojedyncze filmy i pobieranie wielu filmów z kanału YouTube. Dobiera format MP4 lub MKV na podstawie długości filmu i dostępności HDR.

[Pobierz VidDownloader](https://github.com/janekfed/VidDownloader/releases/latest)

## Szybki start

1. Pobierz `VidDownloader_v2.1_Windows_x64_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum do folderu, w którym chcesz trzymać program.
2. Uruchom `Utwórz skrót z ikoną.cmd`. Plik utworzy skrót **VidDownloader** w folderze programu i na Pulpicie, po czym sam się usunie.
3. Skopiuj link do filmu i otwórz skrót. Program rozpocznie pracę automatycznie.
4. Jeśli aplikacja już czeka na link, skopiuj go i naciśnij **Enter** w oknie programu.

Gotowe pliki znajdziesz w `Pobrane\VidDownloader`. Program wykrywa bieżącą lokalizację folderu Pobrane, także po jego przeniesieniu.

## Pobieranie z kanału YouTube

Skopiuj adres kanału i otwórz VidDownloader. Wybierz poszczególne filmy lub kliknij **Zaznacz wszystkie**, a następnie **Pobierz zaznaczone**. Adres zakończony na `/videos`, `/shorts` lub `/streams` ogranicza listę do tej zakładki.

Program pobiera filmy po kolei. Pasek pokazuje postęp całej kolejki, a wiersz nad nim aktualizuje procent, prędkość i szacowany czas pobierania. **Esc** lub **X** przerywa bieżące pobieranie i zatrzymuje kolejkę. Po zakończeniu program podaje liczbę pobranych, pominiętych i nieudanych pozycji.

Historia udanych pobrań znajduje się w `Pobrane\VidDownloader\_Logs\DownloadHistory.jsonl`. Program pomija zapisane w niej filmy również po przeniesieniu lub usunięciu pliku. Starsze pobrania z YouTube bez wpisu może rozpoznać w folderze zapisu po tytule i czasie trwania.

## Okno aplikacji

![Podgląd polskiego okna VidDownloader](docs/screenshots/main-pl.png)

*Podgląd przygotowany na podstawie układu aplikacji.*

| Element | Co pokazuje |
| --- | --- |
| Status | Bieżący etap pracy lub prośbę o skopiowanie linku. |
| Pasek postępu | Postęp filmu lub całej kolejki. |
| Przewijane szczegóły | Komunikaty z przebiegu działania i szczegóły błędów, które można skopiować. |

Okno zawsze używa ciemnego motywu. Po udanym zapisie pojedynczego filmu program otwiera folder wyników i się zamyka. Po pobraniu kolejki podsumowanie pozostaje widoczne. W razie błędu okno pozostaje otwarte z jego szczegółami.

## Zapis filmu

| Materiał | Format | Przetwarzanie |
| --- | --- | --- |
| SDR poniżej 20 minut | MP4 | Kodowanie obrazu H.264 i dźwięku AAC stereo, jeśli materiał ma ścieżkę audio. |
| HDR w dowolnej długości oraz SDR od 20 minut lub o nieznanej długości | MKV | Zapis pobranego MKV lub przepakowanie strumieni do MKV bez ponownego kodowania na ostatnim etapie. |

VidDownloader w pierwszej kolejności odczytuje długość pobranego pliku. W razie potrzeby korzysta z metadanych źródła. Gdy serwis udostępnia HDR, program wybiera strumień HDR i zachowuje go w MKV bez ponownego kodowania obrazu.

Nazwa pliku zawiera tytuł filmu i oznaczenie rozdzielczości. Jeśli nazwa jest już zajęta, program dopisuje numer. Przetwarzanie odbywa się na Twoim komputerze.

## Konfiguracja i wymagania

Windows 10 lub 11 z Windows PowerShell 5.1 i dostępem do internetu. Działający WinGet (Instalator aplikacji) jest potrzebny, jeśli brakuje narzędzia do pobierania.

Paczki Windows x64 zawierają yt-dlp 2026.12.06. Aplikacja używa dołączonej kopii lub dostępnej instalacji [yt-dlp](https://github.com/yt-dlp/yt-dlp) oraz [FFmpeg z FFprobe](https://ffmpeg.org/). Brakujące pakiety instaluje przez WinGet. Przy obsłudze linku z YouTube doinstalowuje również [Deno](https://deno.com/), jeśli go brakuje.

Po rozpakowaniu ZIP pozostaw folder `VidDownloader_Data` obok pliku tworzącego skrót. Jeśli później przeniesiesz aplikację, uruchom plik `VidDownloader.cmd` z folderu `VidDownloader_Data` w nowej lokalizacji, aby odświeżyć skróty.

Jeśli serwis wymaga zalogowania, możesz opcjonalnie umieścić plik cookies z własnej sesji w głównym folderze programu. Użyj nazwy `www.youtube.com_cookies.txt`, `www.instagram.com_cookies.txt` lub `www.facebook.com_cookies.txt`, zależnie od serwisu.

## Zgłaszanie problemów

Podaj wersję Windows, wersję VidDownloader, nazwę serwisu i szczegóły błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/VidDownloader/issues).

## ☕ Wsparcie

Jeśli VidDownloader jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
