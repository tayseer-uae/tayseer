# Tayseer | تيسير

**Know before you go.**

Tayseer is a simple web app that lets people find out, before they leave home, whether a place in Al Dhafra will work for their needs. It covers physical needs like steps, soft sand and accessible toilets, and also hidden ones like noise, crowds and having a quiet spot to take a break.

Built for the Tatweer Hackathon, Edition 2 (Al Dhafra), Track 2: Community.

**Try it:** https://tayseer-uae.github.io/tayseer/

## Why I built it

Many people can't tell if a place will be okay for them until they get there. So they guess, call around, or stay home. Most access guides only think about wheelchairs, but not every disability is visible. As a person of determination myself, I know that noise, crowds and not knowing what to expect can stop someone from going out just as much as a step can.

Tayseer is for everyone: People of Determination with physical or hidden disabilities, families with young kids, pregnant women and older adults. Local young people from Al Dhafra are the Access Checkers who keep it up to date.

## How it works

**Checking a place (volunteers)**
1. Tap "Check a place", write the place name and pick the area.
2. Answer 10 quick questions with one tap each: Yes, Partly, No or Not sure.
3. Add a note if you want, and the place's location if you are there.
4. Save the card and share it.

**Visiting a place (anyone)**
1. Optional: tap "My needs" and pick what matters to you. Nobody asks why. There are shortcuts for pregnancy, young kids and older adults.
2. Places that match your needs best are shown first.
3. Open a card to see your needs at the top: Good for you, Check first, or Not a good fit.
4. Tap "Get directions" to open the place in Google Maps.

**The 10 questions**
Easy for wheelchairs and strollers, parking close by, accessible toilet, baby changing or family room, shade and places to rest, priority seats or queue, calm sound and light, not too crowded, a quiet spot for a break, and clear signs and exits.

Every card shows the date and time it was checked, because noise and crowds change during the day.

## Accessibility

- Arabic and English
- Text size follows the phone's own setting, with 4 extra sizes
- Light, dark (or same as the phone) and high contrast
- Easy Read mode: bigger pictures, more space, fewer words
- Read aloud on any screen
- Works with screen readers (VoiceOver and TalkBack)
- Big buttons, a Back button everywhere, and Undo after every answer
- Nothing is shown by colour alone: every answer has a symbol and a word
- No flashing or moving parts
- Works offline after the first visit
- Can be added to the home screen like a normal app

I checked every screen in light, dark, high contrast, Easy Read and Arabic with the axe-core accessibility checker, using the WCAG 2.2 AA rules.

## Privacy

- No accounts and no personal data.
- Your needs and your saved cards stay on your phone. You can delete your own cards at any time.
- A place's location is only saved when a checker taps "Add this place's location" while at the place.
- Directions open in Google Maps only when you tap "Get directions". Sharing uses WhatsApp only when you tap "Share".
- Checkers are asked not to write anyone's name or personal details in notes.

Cards are checked by volunteers and places can change, so if something is important for you, check with the place before you go.

## Adding cards to the shared list

Cards saved in the app stay on the checker's phone and can be shared as a link. To add a card to the list everyone sees, add it to `cards.json`. Cards marked `"sample": true` are examples only and are not real checks.

## What works and who tested it

_To be filled in after testing on 15 December 2026._

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `cards.json` | The shared list of place cards |
| `sw.js` | Lets the app work offline |
| `manifest.json` and the icon files | Let the app be added to the home screen |
| `LICENSE` | MIT open-source licence |

## Built with

Plain HTML, CSS and JavaScript, hosted on GitHub Pages. No frameworks, no libraries and no server. Directions use Google Maps URLs, which need no API key. All code was written during the Tatweer Hackathon, December 2026.

## Team

Team Tayseer (GitHub: tayseer-uae)

- Layan Zeitoun (layan007), Mechanical Engineering, Abu Dhabi University
- rateelmxa-cloud

## Licence

MIT. See `LICENSE`.
