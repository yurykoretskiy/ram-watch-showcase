# RAM Watch

I built this macOS menu bar app with AI coding agents to find out why my 8 GB MacBook slowed down while I was working with several agents at once.

During one incident, 725 copies of the same process were running on my Mac. Fixing that particular problem left me with a question. What else was happening during a normal working day?

## What I could see

<p>
  <img src="light.png" width="48%" alt="RAM Watch in light mode, showing CPU, memory, process groups and free disk space">
  <img src="dark.png" width="48%" alt="The same RAM Watch panel in dark mode with Freeze Guard set to Dry run">
</p>

*The actual AppKit panel rendered with sample data. These images show the interface, not readings from the incident.*

When the Mac slowed down, I could mark the moment and come back to the local logs later. That let me compare CPU activity, memory pressure, swap and free disk space around the same time. I could also see which apps were running multiple processes and how much memory they used.

I built the interface in Swift and AppKit, with C for low-level process measurements. The disk map compares folder sizes across scans. Freeze Guard has a dry run mode that records what it would pause. Those records can't tell me how many freezes, if any, it would have prevented.

## Why I stopped

After a few weeks I knew more about my workload and what I wanted from my next laptop. I also found existing tools that looked promising enough to try.

I had evidence that building RAM Watch had helped me. I still didn't know whether anyone else needed it. That's where I stopped development.

## Project status

Personal portfolio project. The source code, app and diagnostic logs are private. There are no downloads or planned releases. I'm not accepting contributions.

Copyright © 2026 Yury Koretskiy. All rights reserved. No reuse license is granted for the text or images beyond rights provided by law or GitHub's terms.
