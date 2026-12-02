# VidDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

**Od skopiowanego linku do filmu zapisanego na komputerze.**

VidDownloader to aplikacja dla Windows do pobierania filmów z YouTube, Instagrama i Facebooka. Skopiuj link i uruchom program. Krótkie filmy zapisze jako MP4 do udostępniania, a dłuższe jako MKV.

[Pobierz VidDownloader](https://github.com/janekfed/VidDownloader/releases/latest)

## Szybki start

1. Pobierz `VidDownloader_v1.0_PL.zip` lub `VidDownloader_v1.0_EN.zip` z sekcji **Assets** i rozpakuj całe archiwum.
2. Skopiuj link do filmu do schowka.
3. Uruchom `VidDownloader_v1.0_PL.cmd` dla wersji polskiej lub `VidDownloader_v1.0_EN.cmd` dla angielskiej.
4. Pobieranie rozpocznie się automatycznie. Jeśli w schowku brakuje poprawnego linku, skopiuj go i naciśnij **Enter** w oknie programu.

Filmy trafiają do `Pobrane\VidDownloader`. Jeśli systemowy folder Pobrane został przeniesiony lub przekierowany, aplikacja utworzy podfolder `VidDownloader` w jego aktualnej lokalizacji.

## Najważniejsze funkcje

- Automatyczny start po odczytaniu linku ze schowka.
- Obsługa filmów z YouTube, rolek z Instagrama i linków do wideo z Facebooka, w tym Facebook Watch.
- Zapis filmów krótszych niż 20 minut jako MP4 z obrazem H.264 i dźwiękiem AAC, jeśli film ma ścieżkę audio.
- Zapis filmów trwających co najmniej 20 minut lub o nieznanej długości jako MKV bez ponownego kodowania.
- Automatyczne wykrywanie systemowego folderu Pobrane i zapis filmów w jego podfolderze `VidDownloader`.
- Ochrona istniejących plików przez dodanie numeru, gdy nazwa jest już zajęta.
- Informacje o trzech etapach pracy w konsoli.
- Polska i angielska wersja programu.

## Jak działa program

VidDownloader używa yt-dlp do odczytania informacji o filmie i pobrania dostępnych strumieni. FFprobe sprawdza pobrany plik. FFmpeg tworzy wynikowy MP4 lub w razie potrzeby przepakowuje strumienie do MKV.

Po zapisaniu filmu aplikacja otwiera folder `Pobrane\VidDownloader` i zamyka się. W razie błędu okno pozostaje otwarte, żeby można było przeczytać komunikat.

## Prywatność i jakość wideo

Aplikacja łączy się z serwisem źródłowym, aby pobrać film. Konwersja odbywa się na Twoim komputerze, a plik wynikowy jest zapisywany lokalnie.

MP4 jest kodowany z myślą o zgodności z aplikacjami do udostępniania. MKV zachowuje pobrane strumienie. Jakość i dostępność materiału zależą od filmu i serwisu.

## Wymagania

- Windows 10 lub Windows 11 z Windows PowerShell 5.1.
- Dostęp do internetu.
- yt-dlp, FFmpeg i FFprobe dostępne w PATH lub obok skryptu.
- Wersja FFmpeg z filtrem `zscale` do konwersji HDR na SDR przy tworzeniu MP4.

## Oprogramowanie zewnętrzne

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) odczytuje informacje o filmie i pobiera strumienie.
- [FFmpeg i FFprobe](https://ffmpeg.org/) konwertują, przepakowują i sprawdzają pliki wideo.

## Zgłaszanie problemów

Jeśli pobieranie się nie powiedzie, podaj wersję Windows, wersję VidDownloadera, serwis źródłowy i treść błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/VidDownloader/issues/new).
