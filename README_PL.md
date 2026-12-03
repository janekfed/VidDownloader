# VidDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**Od skopiowanego linku do filmu w MP4 lub MKV.**

VidDownloader pobiera filmy z obsługiwanych linków do YouTube, rolek na Instagramie i filmów na Facebooku. Dobiera format MP4 lub MKV na podstawie długości filmu.

[Pobierz VidDownloader](https://github.com/janekfed/VidDownloader/releases/latest)

## Szybki start

1. Pobierz `VidDownloader_v1.2_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum do folderu, w którym chcesz trzymać program.
2. Uruchom `Utwórz skrót z ikoną.cmd`. Plik utworzy skrót **VidDownloader** w folderze programu i na Pulpicie, po czym sam się usunie.
3. Skopiuj link do filmu i otwórz skrót. Program rozpocznie pracę automatycznie.
4. Jeśli aplikacja już czeka na link, skopiuj go i naciśnij **Enter** w oknie programu.

Gotowe pliki znajdziesz w `Pobrane\VidDownloader`. Program wykrywa bieżącą lokalizację folderu Pobrane, także po jego przeniesieniu.

## Okno aplikacji

![Podgląd polskiego okna VidDownloader](docs/screenshots/main-pl.png)

*Podgląd przygotowany na podstawie układu aplikacji.*

| Element | Co pokazuje |
| --- | --- |
| Status | Bieżący etap pracy lub prośbę o skopiowanie linku. |
| Pasek postępu | Trwającą pracę, a gdy da się ją zmierzyć, także postęp. |
| Przewijane szczegóły | Komunikaty z przebiegu działania i szczegóły błędów, które można skopiować. |

Okno zawsze używa ciemnego motywu. Po udanym zapisie program otwiera folder wyników i się zamyka. W razie błędu okno pozostaje otwarte z jego szczegółami.

## Zapis filmu

| Długość filmu | Format | Przetwarzanie |
| --- | --- | --- |
| Poniżej 20 minut | MP4 | Kodowanie obrazu H.264 i dźwięku AAC stereo, jeśli materiał ma ścieżkę audio. |
| Co najmniej 20 minut lub nieznana | MKV | Zapis pobranego MKV lub przepakowanie strumieni do MKV bez ponownego kodowania na ostatnim etapie. |

VidDownloader w pierwszej kolejności odczytuje długość pobranego pliku. W razie potrzeby korzysta z metadanych źródła. Przy zapisie MP4 konwertuje do SDR obraz oznaczony jako PQ lub HLG. Jeśli używasz własnego FFmpeg, do tej konwersji potrzebny jest filtr `zscale`.

Nazwa pliku zawiera tytuł filmu i oznaczenie rozdzielczości. Jeśli nazwa jest już zajęta, program dopisuje numer. Przetwarzanie odbywa się na Twoim komputerze.

## Konfiguracja i wymagania

Windows 10 lub 11 z Windows PowerShell 5.1 i dostępem do internetu. Działający WinGet (Instalator aplikacji) jest potrzebny, jeśli brakuje narzędzia do pobierania.

Aplikacja korzysta z dostępnych instalacji [yt-dlp](https://github.com/yt-dlp/yt-dlp) oraz [FFmpeg z FFprobe](https://ffmpeg.org/). Brakujące pakiety instaluje przez WinGet. Przy obsłudze linku z YouTube doinstalowuje również [Deno](https://deno.com/), jeśli go brakuje.

Po rozpakowaniu ZIP pozostaw folder `VidDownloader_Data` obok pliku tworzącego skrót. Jeśli później przeniesiesz aplikację, uruchom wersjonowany plik CMD z folderu `VidDownloader_Data` w nowej lokalizacji, aby odświeżyć skróty.

Jeśli serwis wymaga zalogowania, możesz opcjonalnie umieścić plik cookies z własnej sesji w głównym folderze programu. Użyj nazwy `www.youtube.com_cookies.txt`, `www.instagram.com_cookies.txt` lub `www.facebook.com_cookies.txt`, zależnie od serwisu.

## Zgłaszanie problemów

Podaj wersję Windows, wersję VidDownloader, nazwę serwisu i szczegóły błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/VidDownloader/issues).

## ☕ Wsparcie

Jeśli VidDownloader jest dla Ciebie przydatny, możesz wesprzeć jego rozwój, stawiając mi kawę!

[![Na kofeinę](https://img.buymeacoffee.com/button-api/?text=Na%20kofein%C4%99&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
