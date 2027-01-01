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
- **Off the Hook**, the tow yard. Cars break down around town, and somebody has to go and get them.
- Three car shows, for showing off.

![Rust in Peace, the junkyard](screenshots/junkyard.png)

![A race at The Quarter Mile](screenshots/race.png)

![A car show at Polish Park](screenshots/car-show.png)

![Off the Hook, the tow yard](screenshots/tow-yard.png)

The island keeps its own time. A full day takes 20 minutes, and after dark the streetlights, windows and signs come on. The shop never closes. The weather turns too: rain, storms, fog and snow, with trees that change through the seasons. People drive differently in it, so expect more 4WD in the snow and no convertibles. If you only want sunshine, you can switch the weather off.

![The island after dark](screenshots/night.png)

![The same streets in the snow](screenshots/snow.png)

The streets are busier than they used to be. Traffic keeps to the lights, the police and the garbage truck make their rounds, and once you own a heavy-duty lift, big trucks start pulling in with jobs of their own. So do monster trucks, and the tractors and the combine from the farm. Now and then a motorcycle rides through town.

![The farm, next to the airport](screenshots/farm.png)

The rare currency is the gold 10mm socket, since nobody has ever managed to hold on to a normal one. You can only earn it by playing. There's nothing to buy, and the ads are fake ones for businesses in town.

Each player gets four shops, so you can run one your way and try something else in the next. And there's a guide on the shop computer for when you forget what a tool does.

![The shop computer](screenshots/computer.png)

You'll also meet Ratchet. Ratchet has opinions. You can switch Ratchet off in the settings, but it feels a bit rude.

## Playing it

**On Windows**, go to [Releases](../../releases/latest), download `RevivalRoad-Setup.exe` and open it. It puts the game in your Start menu, and on your desktop if you like. It doesn't need an administrator password.

Played the zip version before? Run the installer once and your shop is already there. Then you can delete the old folder. If you remove the game later, your shop stays on your PC.

Rather have a plain folder, or on Linux?

1. Go to [Releases](../../releases/latest) and download the Windows or Linux zip.
2. Unzip it somewhere normal, like your Documents or Games folder. Don't run it from inside the zip.
3. Open RevivalRoad.

**On Linux** there's also an AppImage, `RevivalRoad-Linux.AppImage`, with nothing to unzip. Open it with [Gear Lever](https://flathub.org/apps/it.mijorus.gearlever) and the game gets its own spot in your start menu. Or make it executable and run it. It updates itself too. Keep it in a folder of your own, like your home folder, so it can.

Windows might say it doesn't recognize the app, for the installer and the zip alike. That's because the game isn't signed. If you got it from this page, click **More info**, then **Run anyway**.

After that the game updates itself. When there's a new version, a small card shows up on the left. Your shop is saved separately, so updating won't touch it.

**Coming from 0.3.1 or older?** The save folder is called `Revival Road` now, it used to be `CartownRevived`. Your shop moves into the new main menu by itself, and the old file stays where it was as a backup. If no update card shows up, run the installer or download the newest zip once.

## Is it safe?

Fair question. You're downloading an unsigned game from a stranger. So I put the programs from version 0.4.1 through VirusTotal, which runs them past dozens of virus scanners. On January 1, 2027 it said:

| Program | Flagged by | SHA-256 |
| --- | --- | --- |
| Windows, `RevivalRoad.exe` | [2 of 69](https://www.virustotal.com/gui/file/5260f73248f8593c654843ef37009b63470dede68c5c4d3a9146754793bc4caa) | `5260f73248f8593c654843ef37009b63470dede68c5c4d3a9146754793bc4caa` |
| Windows installer, `RevivalRoad-Setup.exe` | [0 of 64](https://www.virustotal.com/gui/file/96c1880876c94387c8c4a3ecc3fb8a29623d5f279262aa6bde969275f1a218ad) | `96c1880876c94387c8c4a3ecc3fb8a29623d5f279262aa6bde969275f1a218ad` |
| Linux, `RevivalRoad.x86_64` | [0 of 64](https://www.virustotal.com/gui/file/620016ecfbaee4c1eb8f919c61bc0a6b0d96ebd0330a67593b0a889ad090e37f) | `620016ecfbaee4c1eb8f919c61bc0a6b0d96ebd0330a67593b0a889ad090e37f` |
| Linux AppImage, `RevivalRoad-Linux.AppImage` | [1 of 63](https://www.virustotal.com/gui/file/e2e31fe00e6b6a823bcd8d81e6b551c5003230f20f8fbb7f4e235d35655a4f6f) | `e2e31fe00e6b6a823bcd8d81e6b551c5003230f20f8fbb7f4e235d35655a4f6f` |

About those two on Windows: Gridinsoft says "Trojan.Heur!" and Trapmine says "Malicious.high.ml.score". Neither names a known virus. The first goes by suspicious-looking patterns, the second is a machine-learning guess. I compared the program with the official Godot 4.8 one it's built on, and the engine code is identical. What's different is the icon, the name and version, and the game itself. So I think they're false alarms.

The Linux AppImage has one too since 0.4.1: Microsoft says "Trojan:Script/Wacatac.B!ml". Wacatac is a real kind of malware, but the "ml" at the end suggests a machine-learning guess. Inside, only the game program changed since the 0.4.0 AppImage, which had no flags, and it's the same program as in the Linux zip, which has none either. So I think that's a false alarm as well. If you'd rather skip it, take the zip.

Still, a scan can't prove a game is safe, and neither can I. Have a look and decide for yourself.

What the game does online: when it starts, and about once an hour while it's open, it asks this GitHub page if there's a new version. If there is and you click Update, it downloads it from here. It can also tell the Discord app on your own computer that you're playing, with your level and how many cars you have. You can switch that off in the settings. That's all. There's no mining, no account and no tracking, and your save stays on your computer. GitHub sees your IP address when the game checks, same as when you open this page.

To check that you have the same file, unzip the game and run this in PowerShell, in the game's folder:

```
Get-FileHash RevivalRoad.exe
```

On Linux it's `sha256sum RevivalRoad.x86_64`, or `sha256sum RevivalRoad-Linux.AppImage` before its first update. The result should match the table.

## It's still being built

This is an early test version. Things will change, prices will move around, and something will probably break. If it does, [open an issue](../../issues) and say what you were doing when it happened. A screenshot helps a lot.

Want to know what's coming? There's a [roadmap](ROADMAP.md) with everything I still want to add.

The source isn't here, only the game.
