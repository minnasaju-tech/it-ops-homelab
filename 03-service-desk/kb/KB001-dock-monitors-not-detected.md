# KB001 – External monitors not detected on a docking station

**Applies to:** Windows 11 laptops with USB-C / Thunderbolt docks
**Audience:** End users (Steps 1–4) · Service desk (Steps 5–7)
**Last updated:** December 2026

## Symptoms
- Laptop is connected to the dock, but one or both external monitors show "No signal"
- Monitors worked before, often stopped after a Windows update or a new dock

## Quick fixes (try these first)
1. Unplug the dock cable from the laptop, wait 10 seconds, plug it back in.
2. Check the monitor cables are firmly connected to the dock, and the monitor is on the correct input (HDMI/DisplayPort).
3. Press **Windows + P** and select **Extend**.
4. Go to **Settings → System → Display** and click **Detect**.

## Service desk steps
5. Open **Device Manager → Display adapters**: update the graphics driver, or **Roll back** if the problem started after an update.
6. Check **Windows Update** for pending driver/firmware updates, and update the dock firmware from the manufacturer's site.
7. Test with a known-good dock and cable to isolate laptop vs dock vs monitor.

## Escalate to Level 2 if
- A known-good dock also fails (possible laptop hardware fault)
- Multiple users report the same issue after an update (possible driver rollout problem)

Include in the escalation: laptop model, dock model, Windows version, steps already tried.

## Related
- KB002 – Teams: others can't hear me
