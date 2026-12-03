# KB002 – Teams: others can't hear me in calls

**Applies to:** Windows 11 laptops, Microsoft Teams (new Teams), USB / Bluetooth headsets
**Audience:** End users (Steps 1–4) · Service desk (Steps 5–8)
**Last updated:** December 2026

## Symptoms
- You can hear others in a Teams call, but they can't hear you
- The microphone indicator in Teams doesn't move when you speak

## Quick fixes (try these first)
1. Check you're not muted – both the **mic button in Teams** and the **mute button on your headset cable or earcup**.
2. In the call, click **More (…) → Settings → Device settings** and select your headset under **Microphone** (not the laptop's built-in mic, unless intended).
3. Make a test call: **Settings → Devices → Make a test call**, and listen to the playback.
4. Unplug the headset, wait 10 seconds, plug it back in, and rejoin the call.

## Service desk steps
5. Check Windows microphone privacy: **Settings → Privacy & security → Microphone** – make sure **Microphone access** and **Let desktop apps access your microphone** are On.
6. In **Settings → System → Sound → Input**, confirm the headset is the input device and the volume level moves when speaking.
7. Try a different USB port or a known-good headset to isolate headset vs laptop.
8. Update Teams (**Settings and more → Check for updates**); if the issue persists, sign out, clear the Teams cache, and sign back in.

## Escalate to Level 2 if
- Several users report the same issue at the same time (possible Teams service issue or a bad update)
- A known-good headset also fails on this laptop (possible audio driver or hardware issue)

Include in the escalation: laptop model, headset model, Teams version, Windows version, steps already tried.

## Related
- KB001 – External monitors not detected on a docking station
