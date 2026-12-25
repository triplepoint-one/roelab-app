<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="docs/media/banner.png">
    <img src="docs/media/banner.gif" alt="RoeLab. Describe it, and watch it wire itself." width="100%">
  </picture>
</p>

I know what a control loop should do long before I've finished dragging the blocks for it. So I describe it, and RoeLab places the blocks, wires them up and runs the model.

You talk to it through your favourite AI companion, and the work happens in MATLAB and Simulink. Once it's set up, there's no window to look after.

I'm a Mac person, so it's made for the Mac first. So far it hasn't been anywhere else.

| Can I have it? | Made for | Tested |
|---|---|---|
| Not yet. This page shows what it does. There's nothing to download, and the source stays with me | A Mac with Apple silicon and MATLAB. With Simulink it builds models too | On one Mac with MATLAB R2026a. Nobody else's yet |

Here's a demonstration of its salient features, in 1 minute 54 and without a sound. Press play:

https://github.com/user-attachments/assets/83494b53-bb21-44da-939b-6b5f1926801b

<p align="center">
  <img src="docs/media/01-wires-itself.gif" alt="A sentence asks for a heater loop. Blocks and wires appear one group at a time until the loop closes, then a pressure curve draws itself and dips to 2.79 bar" width="880">
</p>
<p align="center"><em>Fifteen blocks, sixteen wires, nobody dragged anything. The real edits took 21 seconds, so the snippet is a bit impatient.</em></p>

## What it does

**MATLAB doesn't even have to be open.** RoeLab wakes one up in the background and gets going. Eight seconds, on a calm day.

**Or point it at the window you're working in** and watch the blocks land.

**It doesn't trust its first answer.** Every result gets a hand calculation, and a big decision gets a second simulation built a different way.

**Ask what happens when nothing goes quite to plan,** and it runs the model again and again with every estimate nudged a little.

| | |
|---|---|
| <img src="docs/media/02-three-answers.gif" alt="Four lines of arithmetic say the heater is 94 watts short. A white curve draws, then rings from a second program land exactly on it. Furthest apart: 0.0000005 bar" width="440"> | <img src="docs/media/04-what-if.gif" alt="Three pressure curves. As it is, the pressure dips to 2.79 bar, with a 3.5 kW heater to 2.81, with the controller turned up to 2.82. Of 200 nudged burns, 185, 200 and 193 pass" width="440"> |
| A sum on paper, Simulink, and a second program<br>that has never met the first. | One burn says turn it up. Two hundred say buy the heater. |

**It looks things up before it builds.** MathWorks' 221 guides and its catalogue of blocks arrive with the toolkits. RoeLab searches them on your Mac, together with its working rules and any notes you leave it.

**Long runs leave the conversation.** RoeGrid is the sibling that queues jobs. If you have it, a big sweep gets a MATLAB session to itself and you can carry on talking. Without it, a command that takes longer than three minutes gets a number, and your companion picks up the answer later.

**It finds the data MATLAB keeps apart.** Where the Moon stands tonight is in a package of its own at MathWorks, and macOS may not let your companion look into it. Put a copy into RoeLab's folder, and it's found.

**No code reaches real hardware without a yes,** every single time.

**MATLAB alone is enough.** Without Simulink the tools for models stay away, and scripts, tests, plots and long runs are the same. So far that was only tried on the bench.

**It's becoming a finished Mac app,** with the setup in its window and no Python needed on the Mac. It looks for MATLAB, asks which AI companion should work with RoeLab, and has MATLAB roll a die at the end. It works here. Before it can work anywhere else, it needs our signature from Apple.

The model in the pictures belongs to Kettle, a made-up rocket engine that runs on boiling water. 0.88 newtons of thrust. An apple weighs about one.

## The numbers

| What | Value | How it was measured |
|---|---|---|
| Waking MATLAB in the background | 8.1 s | Middle of three, MacBook Pro with M5 Pro, MATLAB R2026a, 23 December 2026. The same Mac buried in other work took 25 s |
| A small command after that | 0.35 s | Middle of 20, same Mac and day |
| Building the Kettle model | 7.7 s | 15 blocks and 16 wires in six edits, middle of three. The first took 16 s, because Simulink had to load its library. Your companion's thinking time isn't counted |
| One burn, simulated twice to check the solver | 1.5 s | Middle of three. The first took 8.3 s |
| 200 nudged burns | 20 s | Middle of three. The first took 29 s |
| Simulink against the second simulation | 0.0000005 bar apart at most | 1,601 readings of one burn. That's the rounding in the file |
| A search through 2,100 guides, block pages and rules | 0.01 s | Middle of 20. The first one after the app starts takes about a second. The very first reads them all and took 4.2 s |

## Tested on

| Device | System | What ran there |
|---|---|---|
| MacBook Pro with M5 Pro | macOS 27.3 | RoeLab with MATLAB R2026a and Simulink |

## What it can't do

It isn't MATLAB. You need MathWorks' software and a licence for it.

It can't tell you whether your physics is right. Both simulations of the Kettle solve the same equations, so they catch a wrong wire and miss a wrong idea.

The checks, and the yes before hardware, are rules your companion reads. They aren't locks, and the second one is not tested yet, because no hardware was near. If something can burn, keep a hand on the plug.

MATLAB does one thing at a time, so a second conversation may have to wait its turn. It's the same with me.

It has met one Mac with Apple silicon and MATLAB R2026a. Older releases, Intel Macs, Windows, Linux and other AI companions are not tested yet.

## What leaves your computer

RoeLab opens no connection to the internet. There's no account, no analytics and no update check, and it switches off the usage reports of MathWorks' server. What a tool answers becomes part of the conversation, so the company behind your AI companion gets it too: the code it ran, the numbers that came back, the blocks of a model it read. MATLAB makes connections too while it runs, with or without RoeLab.

## How it's made

About 1,300 lines of plain Python with nothing to install. One part starts MathWorks' MATLAB MCP Server and passes its tools through untouched, the other searches the guides on your Mac.

Made by Rohan Vimal at [Triple Point](https://triplepoint.one). The code was developed with Claude. The heater turned out 94 watts short, and we left it that way.

## Thanks

RoeLab passes other people's work along and mostly stays out of its way. These are the people.

| Who | What for |
|---|---|
| [MathWorks](https://github.com/matlab) | MATLAB, Simulink, and the server and two toolkits that do the heavy lifting |
| Ian Bell ([@ibell](https://github.com/ibell)), Jorrit Wronski ([@jowr](https://github.com/jowr)), Sylvain Quoilin and Vincent Lemort | [CoolProp](https://github.com/CoolProp/CoolProp), which worked out the steam table of the example. They wrote [a paper](https://doi.org/10.1021/ie4033999) about it |
| The [Python](https://www.python.org) community | RoeLab is written in it |
| Alfredo Marco Pradil ([@marcologous](https://github.com/marcologous)) | [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk), the lettering in the pictures |
| The people behind the [Model Context Protocol](https://modelcontextprotocol.io) | The common language between the tool and your companion |

## Small print

Made by Triple Point. Not affiliated with, endorsed by or sponsored by the companies named here. The names and logos of the Roe tools and Triple Point belong to Triple Point.

MATLAB and Simulink are registered trademarks of The MathWorks, Inc. See mathworks.com/trademarks for a list of additional trademarks. Apple, Mac, MacBook Pro and macOS are trademarks of Apple Inc., registered in the U.S. and other countries and regions. Windows is a trademark of the Microsoft group of companies. Claude is a trademark of Anthropic, PBC. All other names belong to their owners.

None of MathWorks' software is on this page.

All rights reserved, see the [licence](LICENSE).
