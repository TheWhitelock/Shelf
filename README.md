# Shelf

Shelf keeps your game backlog, year by year: what you played, what you finished, what is
still waiting, and how many hours went where. It reads your library, playtime and
achievements from Steam and keeps everything on your own PC.

Shelf runs on Windows 10 and 11 (64-bit). It opens in a window of its own, using Chrome
or Edge.

## Install

1. Open the [releases](../../releases) and download **Shelf.Desktop-win-Setup.exe** from
   the newest one.
2. Run it. Windows will probably say *"Windows protected your PC"*, because the installer
   is not signed: choose **More info**, then **Run anyway**.
3. That is all. Shelf installs for your Windows account only, asks for no administrator
   rights, and starts right away. It lives next to the clock as a small shelf icon;
   clicking the icon opens the window.

## The first start

Shelf begins with a welcome page that walks you through three steps.

1. **Connect Steam.** Shelf reads your library with a Steam key of your own, which is
   free:
   - Open [steamcommunity.com/dev/apikey](https://steamcommunity.com/dev/apikey) and sign
     in. Steam only gives keys to accounts that have bought something on Steam.
   - As the domain name, type `localhost`. Copy the key Steam shows you.
   - In Shelf, paste the key and the address of your Steam profile (in Steam: your name,
     then **Copy page URL**). Shelf shows the account it found before it saves anything.

   The key is yours alone: do not share it. If your library does not show up, set
   **Game details** to **Public** in your
   [Steam privacy settings](https://steamcommunity.com/my/edit/settings).
2. **Choose your games.** Games you played are ticked already; games you never started
   are listed for you to pick from. Each game lands in the year you last played it.
3. **Import.** Afterwards one button fetches achievements, store details and typical
   playtimes, and another rebuilds earlier years from Steam's records.

Prefer to type your games in by hand? Choose **start with an empty shelf**.

## Your data

- Everything you record is stored on your PC, in `%LOCALAPPDATA%\Shelf`. Clicking the
  version number at the top of Shelf shows the exact folder.
- Shelf backs the database up every hour into the `backups` folder there and keeps the
  last twelve.
- Shelf goes online for two things only: reading your games from Steam, together with
  what Steam publishes about them (store details, and how long reviewers played), and
  checking this page for a newer version. There is no account, and nothing about you is
  sent anywhere else.

## Updates

Shelf looks for a new version by itself and downloads it quietly. The update is applied
the next time Shelf starts. Until then an arrow appears at the top right of the window:
one click restarts Shelf on the new version.

## Uninstall

Windows **Settings**, **Apps**, **Installed apps**, **Shelf**, **Uninstall**. Your data
stays where it is, so installing Shelf again picks it up. To remove the data as well,
delete the `%LOCALAPPDATA%\Shelf` folder afterwards.

## If something is wrong

- No window? Click the shelf icon next to the clock, or start Shelf from the Start menu.
- Shelf writes a log to `%LOCALAPPDATA%\Shelf\logs\shelf.log`. Send that file along when
  you report a problem.
- The icon's menu also opens the data folder, turns **Start with Windows** on or off,
  checks for updates, and quits Shelf.

## Licence

Shelf is freeware: free to use and to pass on, not to be sold, and provided as is,
without warranty. The full terms are in [LICENSE.txt](LICENSE.txt). The open-source
components Shelf contains are listed, with their licences, under **Third-party
licences** in the window that opens when you click the version number.

Shelf is not affiliated with, endorsed by or sponsored by Valve, HowLongToBeat or
Metacritic. Steam is a trademark of Valve Corporation.
