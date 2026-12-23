# Nazuna

Przeglądarka internetowa dla Windows i Linux na silniku Chromium, stawiająca na prywatność i spokojny wygląd. Autor: [Tafel](https://github.com/patryktafel).

- **Strona z prezentacją i pobieraniem:** https://patryktafel.github.io/nazuna-updates/
- **Kod źródłowy:** https://github.com/patryktafel/nazuna

## Dlaczego Nazuna

- **Prywatność jako ustawienie domyślne.** Wbudowany bloker reklam i skryptów śledzących, osobne ciasteczka dla każdej strony, zaburzanie odcisku przeglądarki (canvas, WebGL, audio), DNS przez HTTPS, ochrona WebRTC oraz ostrzeżenia przed stronami z wirusami i wyłudzaniem haseł. Wszystko działa od pierwszego uruchomienia.
- **Sześć wyglądów.** Lawendowa mgła, Washi, Engawa, Satoyama, Ginsekai i Klasyczny.
- **Szybka i lekka.** Karty w tle same usypiają i nie zajmują pamięci.
- **Bez zbędnego balastu.** Bez telemetrii, bez konta i bez chmury. Dane zostają na dysku komputera.
- **Zgodna z Chromium.** Rozszerzenia ze sklepu Chrome i serwisy z DRM (Netflix, HBO Max, Prime Video).

## Pobieranie

Najnowsze wydanie: [Releases](https://github.com/patryktafel/nazuna-updates/releases/latest).

- **Windows 10 i 11:** `Nazuna-<wersja>-Instalator.exe`. Aktualizacje instalują się same.
- **Linux (Ubuntu, Debian i pochodne):** `nazuna_<wersja>_amd64.deb`. Paczka dodaje repozytorium Nazuny, więc nowe wersje przychodzą z aktualizacją systemu.
- **Arch Linux i pochodne:** `nazuna-<wersja>-x86_64.pkg.tar.xz`. Sposób dodania repozytorium jest opisany na stronie z prezentacją.

## Czym jest to repozytorium

Repozytorium nie zawiera kodu przeglądarki. Kod jest w [patryktafel/nazuna](https://github.com/patryktafel/nazuna). Tutaj są:

- wydania (GitHub Releases) z instalatorami i plikiem `latest.yml`, z którego korzysta automatyczna aktualizacja w Windows,
- wydanie `linux-repo` z repozytorium paczek dla apt i pacman,
- folder `docs` ze stroną prezentacyjną (GitHub Pages).
