# RAM Watch

**How do you investigate a slowdown once your Mac is running normally again?**

I built a menu bar app for my 8 GB MacBook. When it slowed down, I could click **Mark slowdown**, get back to work and investigate later.

<p align="center"><img src="docs/images/ram-watch-demo.gif" width="900" alt="Live RAM Watch panel. Memory details opens and closes. Mark slowdown saves a sample as the CPU reading changes."></p>

*Recorded on my Mac with Freeze Guard in Dry run. I clicked the button for this demo. [How the GIF was made](docs/production-card-codex.md).*

## What did that click save?

At 16:11:39 UTC, the app recorded **33.9% CPU, 82.0% RAM and 8.39 GB of swap**. Watch the last frame. CPU has already dropped to 29.5%, but the log still has the reading from the click.

That timestamp gives me a place to start. I can compare the minutes before and after a glitch instead of trying to remember which apps were running. A single reading can't tell me what caused it.

## The day I had 725 copies of one process

I often work with several AI coding agents at once. In an earlier incident, separate from the demo, a connector kept launching new copies of the same process. In under three minutes, there were 725 of them.

Removing the connector took care of that problem. I still wanted to know what was happening during an ordinary working day, so I kept working on the monitor.

## What I used when the Mac slowed down

| What I wanted to know | Where I looked |
| --- | --- |
| Was one app unusually busy? | CPU activity and the number of processes grouped under each app |
| Was the Mac struggling with memory? | Memory pressure, compressed memory and swap activity around the marker |
| Where did the free disk space go? | Changes in folder sizes between disk scans |

<details>
<summary>See the full panel in light and dark mode (sample data)</summary>

<p>
  <img src="light.png" width="48%" alt="RAM Watch in light mode, showing CPU, memory, process groups and free disk space">
  <img src="dark.png" width="48%" alt="The same RAM Watch panel in dark mode with Freeze Guard set to Dry run">
</p>

</details>

## Why I stopped

After a few weeks I had a clearer idea of what I needed from my next laptop. I also found existing tools that looked worth trying.

The logs told me a lot about my Mac. They couldn't tell me whether anyone else needed another Mac utility. I stopped development and kept RAM Watch for personal use.

## How I built it

I used AI coding agents to build the menu bar interface in Swift and AppKit, with C for low-level process measurements. The app keeps a rolling seven-day log on the Mac.

I ran Freeze Guard in **Dry run** during the week I reviewed. It recorded its decisions without pausing any processes. I can't tell from those logs whether it would have prevented a freeze.

[Read the story behind the decision on LinkedIn](https://lnkd.in/p/grSivJ2S)

## Want to see it running?

I can walk you through RAM Watch on my Mac. The logs and disk maps can reveal private information about my work, and I haven't verified what adjustments another Mac would need. I keep the source, app and raw logs private.

If there's a recurring glitch in your own workflow, [message me on LinkedIn](https://www.linkedin.com/in/yurykoretskiy/). Tell me what happens and what you wish you could see when it does. I can show you how I approached it and discuss building something similar for you.

Copyright © 2026 Yury Koretskiy. All rights reserved. No reuse license is granted for the text or images beyond rights provided by law or GitHub's terms.
