# Revival Road

You own a small garage on an island. Cars pull in, you fix them, people pay you, and you spend it on another lift. Then somebody rolls up in something you really want to keep.

![A busy day at the shop](screenshots/shop.png)

It starts as a one-lift shop where you do everything yourself. Give it time and you'll have a crew, a lobby full of impatient people, and a sign out front you spent far too long picking the lettering for.

There's also a whole island out there, with 400 different cars driving around on it:

![The island from above](screenshots/island.png)

- **Rust in Peace**, the junkyard. Drag something sad home and bring it back to life.
- **Keys & Thank You**, the dealership, for when you'd rather skip the rust.
- **The Quarter Mile**, where you find out if the engine work was worth it.
- **Fuel's Gold**, because race cars drink.
- Three car shows, for showing off.

![Rust in Peace, the junkyard](screenshots/junkyard.png)

![Waiting for the green light at The Quarter Mile](screenshots/race.png)

![A car show at Polish Park](screenshots/car-show.png)

The rare currency is the gold 10mm socket, since nobody has ever managed to hold on to a normal one. You can only earn it by playing. There's nothing to buy, and the ads are fake ones for businesses in town.

You'll also meet Ratchet. Ratchet has opinions. You can switch Ratchet off in the settings, but it feels a bit rude.

## Playing it

1. Go to [Releases](../../releases/latest) and download the Windows or Linux zip.
2. Unzip it somewhere normal, like your Documents or Games folder. Don't run it from inside the zip.
3. Open RevivalRoad.

Windows might say it doesn't recognize the app. That's because the game isn't signed. If you got it from this page, click **More info**, then **Run anyway**.

After that the game updates itself. When there's a new version, a small card shows up on the left. Your shop is saved separately, so updating won't touch it.

## Is it safe?

Fair question. You're downloading an unsigned game from a stranger. So I put both programs from version 0.2.0 through VirusTotal, which runs them past dozens of virus scanners. On December 31, 2026 it said:

| Program | Flagged by | SHA-256 |
| --- | --- | --- |
| Windows, `RevivalRoad.exe` | [2 of 69](https://www.virustotal.com/gui/file/fa56399d37d60e9f69b7e3244a7cd53bb6b575bee1cf759ffb6dada39cee453a) | `fa56399d37d60e9f69b7e3244a7cd53bb6b575bee1cf759ffb6dada39cee453a` |
| Linux, `RevivalRoad.x86_64` | [0 of 63](https://www.virustotal.com/gui/file/3bc22c48927c88c8e3138fb54f6ead02354c5bb99147f0d9d68147bad8c035fb) | `3bc22c48927c88c8e3138fb54f6ead02354c5bb99147f0d9d68147bad8c035fb` |

About those two on Windows: Gridinsoft says "Trojan.Heur!" and Trapmine says "Malicious.high.ml.score". Neither names a known virus. The first goes by suspicious-looking patterns, the second is a machine-learning guess. I compared the program with the official Godot 4.8 one it's built on, and the engine code is identical. What's different is the icon, the name and version, and the game itself. So I think they're false alarms, but a scan can't prove a game is safe, and neither can I. Have a look and decide for yourself.

What the game does online: when it starts, it asks this GitHub page if there's a new version. If there is and you click Update, it downloads it from here. That's all. There's no mining, no account and no tracking, and your save stays on your computer. GitHub sees your IP address when the game checks, same as when you open this page.

To check that you have the same file, unzip the game and run this in PowerShell, in the game's folder:

```
Get-FileHash RevivalRoad.exe
```

On Linux it's `sha256sum RevivalRoad.x86_64`. The result should match the table.

## It's still being built

This is an early test version. Things will change, prices will move around, and something will probably break. If it does, [open an issue](../../issues) and say what you were doing when it happened. A screenshot helps a lot.

Want to know what's coming? There's a [roadmap](ROADMAP.md) with everything I still want to add.

The source isn't here, only the game.
