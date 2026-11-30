# PocketRoute

Find another way across the Tube when your train stops and your phone has no signal.

## Inspiration

You are on a London Underground train. The train stops in a tunnel. The driver says that the train will terminate at the next station.

You open Google Maps or Citymapper to find another way. But your phone has no signal, and the app cannot load.

Many deep Tube stations and tunnels have no usable signal. In this situation, people read the map on the wall or ask a stranger. We wanted an app that helps in that moment.

## What it does

PocketRoute keeps a copy of the Tube map on your phone. When your plan breaks, you tell the app what happened in your own words. The app gives you other routes to your destination. It does not need a signal.

Here is an example:

1. You type "Held at Camden on the Northern, need Warren St".
2. The app shows what it understood: you are at Camden Town, you want Warren Street, you are on the Northern line, and your train is held.
3. The app shows three routes. You can stay on the Northern line (9 min), change to the Victoria line at Euston (14 min), or walk (26 min).

Then you can tell the app more. For example, you type "The Charing Cross branch isn't running". The app removes that route and shows the others.

The app also does these things:

- If a name matches two stations, the app asks which one you mean. For example, London has two Edgware Road stations. The app does not guess.
- If you ask "Are there delays on the Central line?", the app tells you that it cannot see live service offline. It does not make up an answer.
- You can ask for step-free routes, fewer changes, or a walk.
- The step-by-step guidance has a "Something's wrong" button. This button finds a new route from the step that you are on.

PocketRoute is an iPhone app (iOS 26 or later). It is also a web app that you can install on your phone or computer.

## How we built it

We used one main rule. The AI reads your words. The saved map and the route engine give all the facts.

Each message goes through five steps:

1. Read. An AI model changes your words into fields: stations, line, what happened, what is closed, and what you prefer.
2. Ground. Our code removes each station or line name that is not in your message. In this app, "ground" means "keep only what you said".
3. Match. Our code finds each name on the saved map. For example, "kx" becomes King's Cross St. Pancras.
4. Route. The route engine finds paths on the saved map. It gives the same answer each time for the same input.
5. Reply. Our code writes the reply from the map data. The AI does not write the reply.

The app is hybrid. It uses an AI model on the device first. It uses Gemini in the cloud when the device model cannot run. Firebase AI Logic connects both.

- On iPhone, Apple's on-device model (Apple Intelligence) reads the message first. If it cannot run, and you are online, Gemini reads the message through Firebase AI Logic. You must turn on Gemini in Settings for this.
- On the web, Firebase AI Logic runs Chrome's built-in Gemini Nano model on your computer. If that model is not available, Firebase AI Logic sends the message to Gemini in the cloud.
- If no model can run, keyword rules read the message. Keyword rules are fixed word patterns in our code.

All models use the same JSON schema. A JSON schema is a fixed list of fields and types. As a result, the rest of the app gets the same type of answer from each model.

Under each message, the app shows who understood it. The labels are "Understood on this iPhone", "Understood in this browser", "Understood by Gemini", and "Matched by keywords".

We also used these Firebase products:

- App Check protects the Gemini calls from misuse.
- Remote Config can turn off Gemini, or change the Gemini model, without a new app release.
- Firebase Hosting serves the web app and the Tube map data.

The Tube map data comes from TfL Open Data. We wrote a tool that changes this data into a network of stations, lines, branches, interchanges, and walking links.

## Challenges we ran into

Small AI models try too hard to help. Apple's on-device model changed station names and added closures that the passenger did not report. For example, a passenger typed "trains not running between camden and euston". The model also marked Euston as closed. As a result, the app showed only the walk option.

We changed the design. The model only reads words, and it does not decide facts. Then we added rules that remove closures the passenger did not say.

The Firebase AI Logic SDK for iOS changed during the hackathon. Version 13 added a new way to use Gemini through Apple's Foundation Models framework. We moved to it, and the Gemini score fell to 11 out of 30. The new setup made each field required, so Gemini put "held" on every message. We gave Gemini its own output type, with a "none" choice for each field. Its score went back to 29 out of 30.

TfL open data has no timetabled run times. We estimate each ride from its distance and the typical speed of the line. Then we add time for stops, boarding, and changes.

## Accomplishments that we are proud of

- The app works with no signal from start to end. If no AI model can run, keyword rules and taps still give routes.
- The AI does not invent a station, a route, or a service status.
- Both apps (iPhone and web) use the same route rules and the same tests.

We measured the AI. We wrote 30 test messages and scored each field. If a reader added a station that the passenger did not say, that message failed.

| Reader | Score |
| --- | --- |
| Keyword rules | 29/30 |
| Apple Intelligence on device | 29/30 (22/30 before our grounding rules) |
| Gemini through Firebase AI Logic | 29/30 |

## What we learned

A small on-device model is good at reading what people mean. It is not good with facts. We give it the reading job only.

Measure a model before you trust it. Our 30 test messages found problems that our manual tests did not find.

Hybrid AI is easier when each path gives the same type of answer. Then the app does not care which model answered.

## What is next for PocketRoute

- When the phone has a signal before the trip, get planned closures from the TfL API. The passenger confirms each closure, and the route search avoids it.
- An Android app, with Gemini Nano on the device.

## Try it

1. Open https://pocketroute-pwa.web.app once while you have a signal.
2. Turn on Airplane mode.
3. Type "Held at Camden on the Northern, need Warren St".
4. To use Gemini, turn off Airplane mode and turn on Gemini in Settings, under Assistant.

To try the iPhone app, build it from `apps/ios` in https://github.com/vickywane/pocketroute. The app needs iOS 26 or later. On-device reading needs Apple Intelligence.
