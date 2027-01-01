# ATrons · Software you can step inside

[Explore the island](https://atrons.net/) · [Watch the original 35-second tour](walkthrough.mp4) · [Visit the studio](https://atrons.net/studio) · [Try the inventory demo](https://atrons.net/flow)

I’m Abdullah Irshad, the developer behind ATrons. I built my studio website around a miniature alpine railway. The five stops show how I build software, from a warehouse that keeps working when Excel is locked to a rent bill seen from both sides of the transaction.

[![The ATrons island at golden hour, with a railway connecting the studio and five projects](screenshots/island.jpg)](https://atrons.net/)

## A short ride through the site

Start at the [warehouse](https://atrons.net/flow). Ship a batch while the Excel workbook is locked. Watch the local balance change, then release the lock and see the two records agree. I wanted the difference between a delayed sync and a lost shipment to be visible in a few seconds.

Back on the island, look at the loading bay. The warehouse remembers your actions during the visit. Start a track at the radio tower and watch coloured rings spread from the antenna. Pause the music and the last rings drift down the mast and fade. The music follows you onto the train.

| [ATrons Flow](https://atrons.net/flow) | [ATrons Music](https://atrons.net/music) |
| --- | --- |
| [![Interactive inventory and warehouse demonstration](screenshots/flow.jpg)](https://atrons.net/flow) | [![Interactive phone and music player](screenshots/music.jpg)](https://atrons.net/music) |
| A Windows inventory workflow demonstrated with fictional stock. | A personal Android player. Save a track in the browser demo and simulate losing reception. The app is invitation-only. |

| [K-13 Abdullah Plaza](https://atrons.net/k13) | [GENESIS — The First Winter](https://atrons.net/genesis) |
| --- | --- |
| [![Architectural model of Abdullah Plaza](screenshots/k13.jpg)](https://atrons.net/k13) | [![Winter landscape and resident story](screenshots/genesis.jpg)](https://atrons.net/genesis) |
| Separate the building into floors and compare a level with its plan. | Follow one story through eight residents. This scripted scene illustrates an experimental simulation in development. |

## [ATrons Kiraya](https://atrons.net/kiraya)

Look under the railway beside the warehouse. The three arches lead to Kiraya, an app I built for plaza owners and tenants. I wanted both people to be able to answer the same question at the end of the month. **Has this bill been paid?**

[![ATrons Kiraya showing the owner’s overview alongside a tenant’s monthly bill for a fictional plaza](screenshots/kiraya.jpg)](https://atrons.net/kiraya)

Switch between **Owner** and **Tenant** on the [Kiraya page](https://atrons.net/kiraya). The owner reviews and sends each floor’s bill. A tenant shares a payment photo, the owner confirms it, and the tenant gets a PDF receipt. The screenshots use fictional data.

Kiraya supports English and Urdu. Owners and tenants use the same Android app. Tenants can also open their invitation in a browser on iPhone or desktop. Access requires an invitation from the plaza owner.

## Two ways to explore

The railway works for visitors with time to look around. Someone who needs inventory software can open the project directly, try it and get in touch. The [studio](https://atrons.net/studio) brings services, examples and enquiries together in a readable page alongside the station interior.

[![The software studio inside ATrons Station](screenshots/studio.jpg)](https://atrons.net/studio)

## Engineering decisions

- **Scenes load on demand.** A direct project link can open without drawing the island first.
- **Playback lives outside the 3D scene.** The phone, tower and train share one player, so changing views keeps your place.
- **Navigation works without the camera.** Direct links, keyboard controls, reduced motion and a lightweight view give visitors a way around the island.

Built with JavaScript, Three.js, WebGL and CSS. Bundled with esbuild, tested with Playwright and hosted on Cloudflare Workers with static assets.

This repository documents the finished work. I keep the implementation and editable assets private.

© Abdullah Irshad. All rights reserved.
