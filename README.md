# Burnpage: Write and Burn

**Write it. Burn it. Gone for good.**

<p align="center">
  <img src="images/five-screens.png" width="100%" alt="Five Burnpage screens with a made-up note: the note typed on a sheet of paper, with Keep and Burn buttons; the material picker over a parchment page, with paper, parchment, notebook, leaf and wood; the page ready to light, browning under a small lighter flame; the page burning, with flames racing up through the words around a charred hole; and the end, a few falling flakes of ash over the words Gone for good and a Done button">
</p>

**A private writing app for the things you need to get out of your head. Type it, say it or write
it by hand, then keep the page or watch it burn away for good.** The burn is the point: your own
words on a real-looking page of paper, parchment, notebook, leaf or wood, catching, charring and
turning to ash. When it is gone, it is gone.

It is not a messaging app. Nothing is sent to anyone, and there is no account.

## What it does

- **Write freely.** A clean, quiet page. Type, speak (the phone turns speech into text on the phone
  itself, and no audio is kept), write or draw with a finger or stylus, and add emoji. Long notes
  split into pages.
- **Keep it or burn it.** Kept notes stay on the phone. **Burn** goes straight to the page,
  ready to light. The material and the speed, Slow, Natural or Fast, are set on the writing page.
- **Light it yourself.** Hold a finger on the page and it heats, browns, then catches where you
  touched. A second touch starts a second fire.
- **A burn that behaves like fire.** An uneven front, scorch ahead of it, a glowing ember rim,
  flames, smoke, sparks and ash, and a crackle that follows the flames. Each material burns in its
  own way. Letters disappear only where the page under them has burned.
- **Pause, and the fire dies down.** The flames settle and the embers cool. Then carry on from the
  same edge, or keep what is left. A part-burned page keeps its damage and can be burned further,
  never repaired.
- **Burn one page or the whole note.** Take the pages one by one, or stack them and light them
  together: the fire eats down through every page.
- **Quick burn** from the home screen: hold a note and burn it the way you last chose.
- **In your language and your light.** 73 languages, light and dark themes, and layouts for iPhone,
  iPad and Android tablets.

## Private by design

- **No account, no ads, no tracking, no analytics.** Notes never leave the phone.
- **Burning is permanent, not a delete button.** Every note is encrypted with its own key, kept in
  the phone's secure storage and never backed up. A burn destroys the key first, so whatever bytes
  are left behind can no longer be read. A page that starts burning is re-encrypted straight away,
  so closing the app halfway cannot bring burned words back.
- **Screenshots are allowed.** The app says plainly that a screenshot is a copy outside it.
- [Privacy policy](https://willtoforge.com/burn-privacy-policy/privacy/) and
  [terms](https://willtoforge.com/burn-privacy-policy/terms/).

## Free and Pro

Generous by default. **Free forever:** typing, voice, handwriting and emoji, unlimited kept notes
and pages, the whole burn at Slow, Natural and Fast, and two materials.

**Pro** adds every material, now and later, and a speed slider you can move before or during a
burn. Every new user gets Pro free for a week, then one more free week. After that it is a single
one-time unlock (EUR 3.99), with no subscription. Without it you keep your two favourite materials.

## How it is built

- **React Native and Expo**, one code base for Android and iPhone.
- **The burn is one GPU shader** (Skia), drawing paper, ink, scorch, char, the hot rim, flames,
  smoke, embers and ash in a single pass. The same "when does the fire reach this point" formula
  runs in the shader and in the app, so the letters that vanish are exactly the ones the fire
  reached.
- **Studied from real fire.** The look was tuned against frame-by-frame studies of real paper and
  wood burning, and the material and char textures were made with an image model and then tuned by
  hand.
- **Tested off the phone.** Hundreds of automated tests cover the burn field, page layout, the pause
  sequence, handwriting, the encrypted store and the free weeks, and burn frames can be rendered on
  a computer to check a change before it reaches a phone.

## Where it is

Out now on iPhone and iPad: [Burnpage on the App Store](https://apps.apple.com/app/id6846055578), in most
countries. In the EU it follows shortly, once Apple finishes its checks. On Android it is in closed
testing on Google Play, with the public release coming soon.

## How it was made

Designed by Will Douglas and built with AI coding assistants. Part of WillToForge's privacy-first
apps, alongside [Eisenhower Matrix](https://willtoforge.com/eisenhower-matrix/).

## What is in this repository

This is the project's public face, not its source. It holds this page, its picture and the
licence. The code, the tests and the design documents are kept in a private repository. All rights
are reserved; see [LICENSE](LICENSE).

This repository is written by a publish step from the private one; changes made here directly are
overwritten.
