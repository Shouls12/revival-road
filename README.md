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

The island keeps its own time. A full day takes 20 minutes, and after dark the streetlights, windows and signs come on. The shop never closes. The weather turns too: rain, storms, fog and snow, with trees that change through the seasons. People drive differently in it, so expect more 4WD in the snow and no convertibles. If you only want sunshine, you can switch the weather off.

![The island after dark](screenshots/night.png)

![The same streets in the snow](screenshots/snow.png)

The streets are busier than they used to be. Traffic keeps to the lights, the police and the garbage truck make their rounds, and once you own a heavy-duty lift, big trucks start pulling in with jobs of their own.

The rare currency is the gold 10mm socket, since nobody has ever managed to hold on to a normal one. You can only earn it by playing. There's nothing to buy, and the ads are fake ones for businesses in town.

You'll also meet Ratchet. Ratchet has opinions. You can switch Ratchet off in the settings, but it feels a bit rude.

## Playing it

1. Go to [Releases](../../releases/latest) and download the Windows or Linux zip.
2. Unzip it somewhere normal, like your Documents or Games folder. Don't run it from inside the zip.
3. Open RevivalRoad.

Windows might say it doesn't recognize the app. That's because the game isn't signed. If you got it from this page, click **More info**, then **Run anyway**.

After that the game updates itself. When there's a new version, a small card shows up on the left. Your shop is saved separately, so updating won't touch it.

**On Windows with 0.2.0 or 0.3.0?** Those two can miss updates on some PCs. If no card shows up, download the newest zip once and unzip it over the old folder. Your shop stays as it is.

## Is it safe?

Fair question. You're downloading an unsigned game from a stranger. So I put both programs from version 0.3.1 through VirusTotal, which runs them past dozens of virus scanners. On January 1, 2027 it said:

| Program | Flagged by | SHA-256 |
| --- | --- | --- |
| Windows, `RevivalRoad.exe` | [2 of 69](https://www.virustotal.com/gui/file/ea49cb860ed719d6f3428edcb60a469d3e35e20b05869a3184fc37ea70c32ed7) | `ea49cb860ed719d6f3428edcb60a469d3e35e20b05869a3184fc37ea70c32ed7` |
| Linux, `RevivalRoad.x86_64` | [0 of 64](https://www.virustotal.com/gui/file/c01b57ba5c6a6ade1420967183a0b2ae2ef34ac88be0aa7d2fea141972fc1b09) | `c01b57ba5c6a6ade1420967183a0b2ae2ef34ac88be0aa7d2fea141972fc1b09` |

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
