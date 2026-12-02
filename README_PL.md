# VidDownloader

[English version](README.md) · [Wersja polska](README_PL.md)

Od skopiowanego linku do filmu w MP4 lub MKV.

VidDownloader to narzędzie dla systemu Windows, które pobiera filmy z obsługiwanych linków do YouTube, rolek na Instagramie i filmów na Facebooku. Skopiuj link i uruchom program. VidDownloader dobierze format do długości filmu, zapisze plik i otworzy folder wyników.

[Pobierz VidDownloader](https://github.com/janekfed/VidDownloader/releases/latest)

## Szybki start

1. Pobierz `VidDownloader_v1.0_PL.zip` z sekcji **Assets** i rozpakuj całe archiwum.
2. Skopiuj link do filmu do schowka.
3. Uruchom `VidDownloader_v1.0_PL.cmd` z rozpakowanego folderu.
4. Jeśli program poprosi o link, skopiuj go i naciśnij **Enter**.

Gotowy film znajdziesz w `Pobrane\VidDownloader`. Jeśli folder Pobrane został przeniesiony, program użyje jego aktualnej lokalizacji.

## Najważniejsze funkcje

- Uruchamianie pobierania na podstawie linku ze schowka.
- Zapis filmów krótszych niż 20 minut w MP4 z obrazem H.264 i dźwiękiem AAC, jeśli materiał zawiera dźwięk.
- Zapis filmów trwających co najmniej 20 minut lub o nieznanej długości w MKV.
- Automatyczne wykrywanie folderu Pobrane w systemie Windows.
- Automatyczne doinstalowywanie brakujących narzędzi przez WinGet.
- Otwieranie folderu wyników po zapisaniu pliku.
- Polska i angielska wersja programu.

## Jak działa program

VidDownloader odczytuje link ze schowka i sprawdza, czy potrzebne narzędzia są dostępne. Używa tych, które wykryje na komputerze. Jeśli brakuje yt-dlp, FFmpeg lub FFprobe, instaluje potrzebne pakiety przez WinGet. FFprobe jest częścią pakietu FFmpeg. Przy linku z YouTube program doinstalowuje również Deno, jeśli go brakuje.

Program sprawdza długość filmu i na tej podstawie wybiera MP4 lub MKV. Po zapisaniu pliku otwiera folder wyników i się zamyka.

## Prywatność i jakość wideo

Przetwarzanie wideo odbywa się na Twoim komputerze. Program korzysta z internetu, aby pobrać materiał i brakujące narzędzia. Jeśli serwis wymaga zalogowania, możesz opcjonalnie dostarczyć plik cookies z własnej sesji.

MP4 z obrazem H.264 i dźwiękiem AAC jest zgodny z wieloma odtwarzaczami i aplikacjami. Jakość zapisanego filmu zależy od materiału źródłowego.

## Wymagania

- Windows 10 lub Windows 11.
- Windows PowerShell 5.1.
- Dostęp do internetu.
- Działający WinGet (Instalator aplikacji), jeśli brakuje któregoś z potrzebnych narzędzi.

## Oprogramowanie zewnętrzne

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) pobiera materiały z obsługiwanych linków.
- [FFmpeg i FFprobe](https://ffmpeg.org/) przetwarzają obraz i dźwięk oraz odczytują informacje o plikach multimedialnych.
- [Deno](https://deno.com/) zapewnia środowisko JavaScript używane przez yt-dlp przy obsłudze YouTube.

## Zgłaszanie problemów

Jeśli pobieranie się nie powiedzie, podaj wersję Windows, wersję VidDownloadera, nazwę serwisu i treść błędu w [zgłoszeniu na GitHubie](https://github.com/janekfed/VidDownloader/issues).
