# Tayseer | تيسير

Know before you go.

Tayseer is a simple web app that helps you find out, before you leave home, if a place in Al Dhafra works for your needs. That means physical things like steps, soft sand and accessible toilets, and also hidden things like noise, crowds and having a quiet spot to take a break.

We built it for the Tatweer Hackathon, Edition 2 (Al Dhafra), Track 2: Community.

Try it here: https://tayseer-uae.github.io/tayseer/

Watch the demo (about 1.5 minutes, with captions): [tayseer-demo.mp4](tayseer-demo.mp4)

## How to try it in 2 minutes

1. Open the link on your phone and tap "Skip for now".
2. Tap "My needs", then the "Pregnant" shortcut, then "Done".
3. Open the "Sample card". Your needs are at the top, marked Good for you, Check first or Not a good fit.
4. Scroll down and tap "Message the place", then go back and tap "Show staff what I need".
5. Go back to Places and tap "Check a place". Write any name, pick an area and answer the 11 questions.
6. Tap ع at the top for Arabic, A+ for bigger text, or ⚙ for dark mode, high contrast and Easy Read.

## Why we built it

A lot of people can't tell if a place will be okay for them until they actually get there. So they guess, call around, or just stay home. Most access guides only think about wheelchairs, but not every disability is visible.

I'm a person of determination myself, and I know that noise, crowds and not knowing what to expect can keep someone at home just as much as a step can.

Tayseer was inspired by the curb cut effect, which is when a design made for people with disabilities ends up helping everyone. At first we only thought about people with physical disabilities. Then we added pregnant women, then families with young kids, and then older adults. Now anyone can use it. Young people from Al Dhafra are the Access Checkers who visit places and keep the cards up to date.

## How it works

### Checking a place (for volunteers)

1. Tap "Check a place", write the name of the place and pick the area.
2. Answer 11 quick questions. Each one is a single tap: Yes, Partly, No or Not sure.
3. Add a note if you want. If you are at the place, you can also add its location.
4. Save the card and share it.

### Visiting a place (for anyone)

1. If you want, tap "My needs" and pick what matters to you. The app never asks why. There are also shortcuts for pregnancy, young kids and older adults.
2. The places that match your needs best show up first.
3. Open a card and your needs are at the top, marked Good for you, Check first or Not a good fit.
4. Tap "Get directions" to open the place in Google Maps.
5. Tap "Message the place" before you go. Tayseer writes a WhatsApp message that asks about anything marked "Check first" or "Not sure", and you can also ask for help, like someone to meet you at the entrance or a wheelchair you can borrow. You choose who to send it to.
6. At the place, tap "Show staff what I need". It shows a big card in Arabic and English with your needs, so you don't have to explain or say why.
7. Every card shows the emergency numbers, 998 for an ambulance and 999 for the police, with buttons that call straight away.

### The 11 questions

The questions cover easy access for wheelchairs and strollers, parking close by, an accessible toilet, baby changing or a family room, shade and places to rest, priority seats or queue, calm sound and light, not too crowded, a quiet spot for a break, clear signs and exits, and a help desk or lost-child point.

Every card shows the date and time it was checked, because noise and crowds change during the day.

## What makes Tayseer different

There are already good access apps, and we looked at them before building:

- Wheelmap is a free map where people rate places, but it mainly covers wheelchair access. https://wheelmap.org
- AccessAble has detailed access guides for venues, mostly in the UK. https://apps.apple.com/us/app/accessable/id1433928170
- Google Maps shows if a place has a wheelchair-accessible entrance, restroom, seating, parking and elevator, but only for wheelchairs. https://support.google.com/maps/answer/9882117
- Malls often have their own maps of facilities like toilets, but only for that one mall.
- In the UAE, the Accessibility App lists places in Dubai that are trained and certified for people of determination, including autism and sensory needs. https://www.khaleejtimes.com/lifestyle/what-does-dubais-latest-accessibility-app-do

What Tayseer does differently:

- It covers physical needs, hidden needs, pregnancy, young kids and older adults in one place, and matches each place to the needs you pick without asking for a diagnosis.
- Places are checked by local young volunteers in about a minute, so a place doesn't need to pay for a certificate to be listed.
- It is made for Al Dhafra, in Arabic and English, and it works offline after the first visit.
- It doesn't stop at information. The "Show staff" card and "Message the place" help people actually get what they need when they arrive.

## Where we are now

Tayseer is ready for a pilot. Before it launches, local volunteers in Al Dhafra need to check real places in person, because we only want cards that someone has actually checked. For now the app shows a sample card and a short note that it is in its pilot.

## Who runs it, what it costs and who benefits

- Young volunteers from Al Dhafra run it by checking places as Access Checkers. In the future, their hours could be recorded through a volunteering platform such as Volunteers.ae.
- Running it today costs nothing. Hosting on GitHub Pages is free, there is no server and no accounts, and Google Maps directions use links that need no API key.
- The people who benefit are people of determination, pregnant women, families with young kids and older adults who live in or visit Al Dhafra, and the places themselves, because visitors know what to expect before they come.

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

We checked every screen in light, dark, high contrast, Easy Read and Arabic with the axe-core accessibility checker, using the WCAG 2.2 AA rules. After the new features on 18 December we checked 38 screens again and it found no issues.

## Privacy

- No accounts and no personal data.
- Your needs and your saved cards stay on your phone, and you can delete your own cards any time.
- A place's location is only saved when a checker taps "Add this place's location" while they are there.
- Google Maps only opens when you tap "Get directions". WhatsApp only opens when you tap "Share" or "Send on WhatsApp", and you choose who gets the message.
- We ask checkers not to write anyone's name or personal details in their notes.

Volunteers check the cards, and places can change. If something really matters to you, check with the place before you go.

## Adding cards to the shared list

Cards saved in the app stay on the checker's phone and can be shared as a link. To add a card to the list everyone sees, add it to `cards.json`. Cards marked `"sample": true` are only examples, not real checks.

## What works and who tested it

### First round (15 December 2026)

Tayseer is live and runs in the browser on phones and iPads, with no account or download. The core flow works from start to finish: you set your text size, theme and contrast, pick what matters to you, check a place with 10 one-tap questions, add a note, save the card and open it.

- Tester 1, Rateel's sister, used it on an iPhone. She switched between light, dark and high contrast, picked her needs, did a full check of a place and went through the finished card.
- Tester 2, Rateel's father, used it on an iPad. He went through the first-time settings on his own, did a full check of a park, answered all 10 questions, added a note, saved the card and opened it.

Both testers finished a full check and saved a card. On the iPad, the tester tapped Start before typing the place name. The app stopped him and asked for the name, but it showed us the name box needed to stand out more.

### Second round (19 December 2026)

For this round, testers used the app on their own phones, wherever they were, and replied to us by message.

- Tester 3, a friend who plans family trips with his grandmother, used it on an iPhone 17. He said it was a bit confusing at the start and took him about 2 minutes to figure out, and suggested clearer instructions. He said he would use it when planning family trips with his grandma.

What we changed: we added one line on the first screen that explains what Tayseer is for, and a short "How to use Tayseer" guide with 3 steps on the Places screen.

## Changes since Milestone 3

- We made the place name box clearer after our first testing round. The name box now has a strong border and a short example, the cursor goes into it straight away, and if it is empty the message shows right under it.
- We added "Show staff what I need", a big card in Arabic and English that shows the visitor's needs to staff, with no diagnosis or explanation needed.
- We added "Message the place". It writes one WhatsApp message that asks about anything marked "Check first" or "Not sure" and can ask for help before you arrive, like someone to meet you at the entrance, a wheelchair to borrow or a seat while you wait. The "ask for help" part was Rateel's idea.
- We tidied the card screen so the answers come first, then Get directions, Message the place, Show staff and the emergency numbers.
- We added the emergency numbers to every card: 998 for an ambulance and 999 for the police, with buttons that call straight away. These are the official UAE numbers: https://u.ae/en/information-and-services/justice-safety-and-the-law/handling-emergencies/important-phone-numbers-
- We added an 11th check question, "Is there a help desk or a lost-child point?", so families know where to go if a child gets lost. It is also in the "With young kids" shortcut. Older cards and shared links still work and show this question as "Not sure".
- We added a short note on the Places screen saying Tayseer is in its pilot, and a line under "Check a place" saying it is for volunteers at a place, so visitors don't tap it by mistake.
- We added a clear first line and a 3-step "How to use Tayseer" guide, after a tester in our second round found the start confusing.
- We added a short demo video with captions and a "How to try it in 2 minutes" guide.
- We updated the "How Tayseer works" and privacy text to explain the new features.

## Files

| File | What it does |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript) |
| `cards.json` | The shared list of place cards |
| `sw.js` | Lets the app work offline |
| `manifest.json` and the icon files | Let the app be added to the home screen |
| `LICENSE` | MIT open-source licence |
| `tayseer-demo.mp4` | A short demo video of the app, with captions |

## Built with

Plain HTML, CSS and JavaScript, hosted on GitHub Pages. We didn't use any frameworks, libraries or servers. Directions use Google Maps links, which don't need an API key. We wrote all the code during the Tatweer Hackathon in December 2026.

## Team

Team Tayseer (GitHub: tayseer-uae)

- Rateel Mohammed Abdulla (rateelmxa-cloud), Computer Engineering, Abu Dhabi University
- Layan Zeitoun (layan007), Mechanical Engineering, Abu Dhabi University

## Dedication

I dedicate Tayseer to my friend Jack, who passed away last year. Knowing what a place has, and where to find help, can sometimes save a life.

## Licence

MIT. See `LICENSE`.
