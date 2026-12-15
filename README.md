# Tayseer | تيسير

Know before you go.

Tayseer is a simple web app that helps you find out, before you leave home, if a place in Al Dhafra works for your needs. That means physical things like steps, soft sand and accessible toilets, and also hidden things like noise, crowds and having a quiet spot to take a break.

We built it for the Tatweer Hackathon, Edition 2 (Al Dhafra), Track 2: Community.

Try it here: https://tayseer-uae.github.io/tayseer/

## Why we built it

A lot of people can't tell if a place will be okay for them until they actually get there. So they guess, call around, or just stay home. Most access guides only think about wheelchairs, but not every disability is visible.

I'm a person of determination myself, and I know that noise, crowds and not knowing what to expect can keep someone at home just as much as a step can.

Tayseer is for everyone. People of determination with physical or hidden disabilities, families with young kids, pregnant women and older adults can all use it. Young people from Al Dhafra are the Access Checkers who visit places and keep the cards up to date.

## How it works

### Checking a place (for volunteers)

1. Tap "Check a place", write the name of the place and pick the area.
2. Answer 10 quick questions. Each one is a single tap: Yes, Partly, No or Not sure.
3. Add a note if you want. If you are at the place, you can also add its location.
4. Save the card and share it.

### Visiting a place (for anyone)

1. If you want, tap "My needs" and pick what matters to you. The app never asks why. There are also shortcuts for pregnancy, young kids and older adults.
2. The places that match your needs best show up first.
3. Open a card and your needs are at the top, marked Good for you, Check first or Not a good fit.
4. Tap "Get directions" to open the place in Google Maps.

### The 10 questions

The questions cover easy access for wheelchairs and strollers, parking close by, an accessible toilet, baby changing or a family room, shade and places to rest, priority seats or queue, calm sound and light, not too crowded, a quiet spot for a break, and clear signs and exits.

Every card shows the date and time it was checked, because noise and crowds change during the day.

## Accessibility

We wanted anyone to be able to use Tayseer, so we built in:

- Arabic and English
- Text size that follows your phone's setting, plus 4 bigger sizes
- Light mode, dark mode (or same as your phone) and high contrast
- Easy Read mode with bigger pictures, more space and fewer words
- Read aloud on every screen
- Support for screen readers like VoiceOver and TalkBack
- Big buttons, a Back button on every screen and Undo after every answer
- No information shown by colour alone, so every answer has a symbol and a word
- Nothing that flashes or moves
- Works offline after the first visit
- Can be added to your home screen like a normal app

We checked every screen in light, dark, high contrast, Easy Read and Arabic with the axe-core accessibility checker, using the WCAG 2.2 AA rules.

## Privacy

- No accounts and no personal data.
- Your needs and your saved cards stay on your phone, and you can delete your own cards any time.
- A place's location is only saved when a checker taps "Add this place's location" while they are there.
- Google Maps only opens when you tap "Get directions", and WhatsApp only opens when you tap "Share".
- We ask checkers not to write anyone's name or personal details in their notes.

Volunteers check the cards, and places can change. If something really matters to you, check with the place before you go.

## Adding cards to the shared list

Cards saved in the app stay on the checker's phone and can be shared as a link. To add a card to the list everyone sees, add it to `cards.json`. Cards marked `"sample": true` are only examples, not real checks.

## What works and who tested it

_We will fill this in after testing on 15 December 2026._

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `cards.json` | The shared list of place cards |
| `sw.js` | Lets the app work offline |
| `manifest.json` and the icon files | Let the app be added to the home screen |
| `LICENSE` | MIT open-source licence |

## Built with

Plain HTML, CSS and JavaScript, hosted on GitHub Pages. We didn't use any frameworks, libraries or servers. Directions use Google Maps links, which don't need an API key. We wrote all the code during the Tatweer Hackathon in December 2026.

## Team

Team Tayseer (GitHub: tayseer-uae)

- Layan Zeitoun (layan007), Mechanical Engineering, Abu Dhabi University
- Rateel (rateelmxa-cloud), Computer Engineering, Abu Dhabi University

## Licence

MIT. See `LICENSE`.
