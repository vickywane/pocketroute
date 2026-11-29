# Demo video script: PocketRoute (under 3 minutes)

Every message below was tested on https://pocketroute-pwa.web.app on 28 Nov 2026. Type them exactly as written: some other phrasings take a different path (see "Phrasings to avoid").

## Before you record

- **iPhone (iOS 26+, Apple Intelligence on):** build from `apps/ios`. Open the app once with signal so the map is saved, then turn on Airplane mode. In Settings → Assistant, turn **Use Gemini when online** off for now. Turn on Do Not Disturb and set the battery and clock to look clean.
- **Chrome on the Mac:** in `chrome://flags`, enable *Prompt API for Gemini Nano* and *optimization-guide-on-device-model*, then relaunch. Check that `chrome://on-device-internals` shows the model as ready. Open the PWA once online, then switch DevTools → Network to **Offline**, or turn off Wi-Fi.
- **Firebase console:** open Remote Config with `assistant_cloud_enabled` visible, in a separate tab.
- **README:** scroll to "The AI boundary" diagram and the eval table, for the last shot.
- **Recording:** use Control Center screen recording on the iPhone, and QuickTime or `Cmd+Shift+5` on the Mac. Record each shot separately and cut them together afterwards.
- Clear History in both apps so the first screen is empty.

## Shots

### 1. The problem (0:00–0:15)
**On screen:** a photo or clip of a Tube platform or tunnel, then the iPhone status bar showing no signal / Airplane mode.
**Say:** "Deep in the Tube, there's no signal. When your train is held or a line closes, Citymapper and Google Maps can't refresh. PocketRoute is what you open when your plan breaks and you can't get online."

### 2. One sentence, offline, on device (0:15–0:45)
**iPhone, Airplane mode on.** On the Re-route screen, type in the describe field:

> Held at Camden on the Northern, need Warren St

**Expect:** tags *Northern line · At Camden Town · To Warren Street · Train held*, the label **Understood on this iPhone**, and 3 routes: Northern line 9 min (Fastest), Northern → Victoria 14 min, Walk instead 26 min.
**Say:** "I describe what happened in plain English. Apple's on-device model reads it into stations, line and situation. Every name is checked against the Tube map saved on the phone, and the routes come from a deterministic engine. The model never invents a station or a route."
**Point at:** the "Understood on this iPhone" label and the tags.

### 3. A follow-up and re-routing from guidance (0:45–1:15)
Type:

> The Charing Cross branch isn't running

**Expect:** "OK, avoiding the Northern line between Camden Town and Warren Street." Northern → Victoria 14 min is now Fastest, then Walk 26 min, then Northern → Piccadilly → Northern 31 min.
**Then:** tap **Northern → Victoria** to open step-by-step guidance, then tap **Something's wrong** to show it re-routes from the current step.
**Say:** "Follow-ups are one sentence or one tap. If something changes mid-journey, I re-route from where I am."

### 4. It asks instead of guessing (1:15–1:40)
Start a new conversation. Type:

> Stuck at Edgware Road, need to get to Bank

**Expect:** "There's more than one Edgware Road on the map. Which one?" with *Edgware Road (Bakerloo)* and *Edgware Road (Circle Line)*. Tap **Edgware Road (Circle Line)** to get 2 routes to Bank (29 min each).
Then type:

> Are there delays on the Central line?

**Expect:** "I can't see live service, delays or platforms offline. If you know a line or station is closed, tell me and I'll route around it."
**Say:** "When a name is ambiguous, it asks. When I ask for live information it can't have, it says so honestly instead of making something up."

### 5. Same flow in the browser, offline (1:40–2:10)
**Chrome, offline, PWA installed.** Type the shot 2 sentence again:

> Held at Camden on the Northern, need Warren St

**Expect:** the same 3 routes, labelled **Understood in this browser** (Gemini Nano through Firebase AI Logic's `PREFER_ON_DEVICE` mode).
**Say:** "The web app works offline too. Firebase AI Logic runs Chrome's built-in Gemini Nano on device, with Gemini in the cloud as the fallback, and the same JSON schema constrains both."
**Optional:** tap the offline indicator to show "You're offline" and the saved-map details.

### 6. Hybrid: Gemini when online (2:10–2:40)
**iPhone, Airplane mode off.** Settings → Assistant → turn on **Use Gemini when online**. Type:

> my train's stuck at camden town and I'm trying to get to oxford circus

**Expect:** the label **Understood by Gemini**, tags *At Camden Town · To Oxford Circus · Train held*, and 2 routes: Northern → Victoria 16 min (Fastest), Northern → Central 19 min.
**Then:** cut to the Firebase console tab and show `assistant_cloud_enabled` in Remote Config.
**Say:** "Online, Gemini through Firebase AI Logic can take over when the on-device model can't. Its reading goes through the same grounding checks, App Check protects the calls, and Remote Config can switch it off without a release."

### 7. How it's built (2:40–3:00)
**On screen:** the README's "AI boundary" diagram, then the eval table (keyword rules 29/30, Apple Intelligence 29/30, Gemini 29/30).
**Say:** "The model only reads words. The saved map and the route engine supply every fact. On our 30-message eval set, each reader scores 29 out of 30. PocketRoute: another way across the Tube, even with no signal."

## Phrasings to avoid

- Camden → Warren Street with the Camden–Euston section closed and step-free on leaves only the 26-minute walk. Fine for showing the closure, but it won't show alternative trains.
- In keyword mode (no on-device model), replies say **Matched by keywords**. If you see that in shots 2 or 5, the model isn't active: check Apple Intelligence or the Chrome flags before recording.
