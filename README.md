# RAM Watch

**How do you investigate a slowdown once your Mac is running normally again?**

I built RAM Watch as a personal workaround for intermittent glitches on my 8 GB MacBook. I often had several AI coding agents running at once. When the Mac slowed down, I wanted to know what had changed in the last few minutes.

## The day I had 725 copies of one process

During one incident, a connector kept launching new copies of the same process. In under three minutes, there were 725 of them.

Removing the connector took care of that problem. I still wanted to know what was happening during an ordinary working day, so I kept working on the monitor.

## What I used when the Mac slowed down

<p>
  <img src="light.png" width="48%" alt="RAM Watch in light mode, showing CPU, memory, process groups and free disk space">
  <img src="dark.png" width="48%" alt="The same RAM Watch panel in dark mode with Freeze Guard set to Dry run">
</p>

*Light and dark views of the native panel. Both use sample data. The 725-process incident is described above.*

The button I wanted within reach was **Mark slowdown**. One click added a timestamp to my local logs. I could get back to work and look at the minutes around that marker later.

| What I wanted to know | Where I looked |
| --- | --- |
| Was one app unusually busy? | CPU activity and the number of processes grouped under each app |
| Was the Mac struggling with memory? | Memory pressure, compressed memory and swap activity around the marker |
| Where did the free disk space go? | Changes in folder sizes between disk scans |

## Why I stopped

After a few weeks I had a clearer idea of what I needed from my next laptop. I also found existing tools that looked worth trying.

The logs told me a lot about my Mac. They couldn't tell me whether anyone else needed another Mac utility. I stopped development and kept RAM Watch for personal use.

## How I built it

I used AI coding agents to build the menu bar interface in Swift and AppKit, with C for low-level process measurements. The app keeps a rolling seven-day log on the Mac.

I ran Freeze Guard in **Dry run** during the week I reviewed. It recorded its decisions without pausing any processes. I can't tell from those logs whether it would have prevented a freeze.

## Project status

This repository documents a personal workaround. The app, source code and diagnostic logs stay private. There are no downloads or planned releases.

Copyright © 2026 Yury Koretskiy. All rights reserved. No reuse license is granted for the text or images beyond rights provided by law or GitHub's terms.
