# Cabinet

A desktop-style game site: boot screen, lock screen, dock, windows, and 120 games. One file, no build step.

- **Games**: 70 open-source games play inside the site. 50 popular titles, such as Moto X3M and Funny Shooter 2, open their official page in a new tab.
- **InvisiProxy**: opens your own InvisiProxy server inside the site.
- **about:blank**: the power button opens the site in an `about:blank` tab. If pop-ups are blocked, it starts in the current tab.

## Run it in p5.js or any HTML editor

In the [p5.js editor](https://editor.p5js.org), open the file list, click `index.html`, replace everything with this, and press play:

```html
<!DOCTYPE html>
<html>
<body>
<script>
fetch("https://raw.githubusercontent.com/ray100-sketch/cabinet-games/main/index.html")
  .then(r => { if (!r.ok) throw new Error(r.status); return r.text(); })
  .then(html => { document.open(); document.write(html); document.close(); })
  .catch(e => { document.body.textContent = "Could not load the site: " + e.message; });
</script>
</body>
</html>
```

The same code works in any editor that runs HTML. It always loads the newest version of `index.html`, though GitHub can take about five minutes to show a change.

## Set up InvisiProxy

InvisiProxy is a server program, so it cannot run from GitHub or p5.js alone.

1. Deploy a copy by following the steps at [InvisiProxy/InvisiProxyLTS](https://github.com/InvisiProxy/InvisiProxyLTS).
2. Open Cabinet, choose **InvisiProxy**, and paste your server address.

To save the address for everyone, set `PROXY_URL` near the top of the script in `index.html`.

## Add a game

Add a line to `OPEN` in `index.html`: `Name|emoji|Category|repo code|path`. Add the repo to `R`, pinned to a commit. Check that its license lets you share it.

## Credits

Each game belongs to its author and keeps its own license. The **Source** button in a game window opens its repository.

| Games | Repository | License |
| --- | --- | --- |
| Board, puzzle and arcade collection | he-is-talha/html-css-javascript-games | MIT |
| LittleJS games | KilledByAPixel/LittleJS | MIT |
| 2048 | gabrielecirulli/2048 | MIT |
| Hextris | Hextris/hextris | GPL-3.0 |
| HexGL | BKcore/HexGL | MIT |
| Outrun Racer, Falling Blocks, Breakout, Pong | jakesgordon | MIT |
| Clumsy Bird | ellisonleao/clumsy-bird | GPL-3.0 |
| Dino Run | wayou/t-rex-runner | BSD-3-Clause |
| A Dark Room | doublespeakgames/adarkroom | MPL-2.0 |
| We Become What We Behold, The Evolution of Trust, Adventures with Anxiety | ncase | CC0 |
| Space Huggers, Hue Jumper | KilledByAPixel | GPL-3.0 |
| Astray Maze | wwwtyro/Astray | Unlicense |
| Radius Raid | jackrugile/radius-raid-js13k | MIT |
| Elevator Saga | magwo/elevatorsaga | MIT |
| Survivor | scottschiller/SURVIVOR | CC BY-NC 3.0 |
| Tower Builder | iamkun/tower_game | MIT |
| Tower Defense | oldj/html5-tower-defense | MIT |

Cabinet is not affiliated with Apple, CrazyGames, or InvisiProxy.
