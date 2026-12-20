# Google Play listing: Tiny Explorers

Copy each section into the matching box in the Google Play Console
(**Grow → Store presence → Main store listing**).

---

## App name (max 30 characters)

```
Tiny Explorers: Kids Hunts
```

## Short description (max 80 characters)

```
Scavenger hunts that get kids outside, plus animals, colors, numbers & shapes.
```

## Full description (max 4000 characters)

```
Turn any walk, backyard or rainy afternoon into an adventure!

Tiny Explorers is a gentle learning app for children aged 3 to 8. Kids learn animals, colors, numbers and shapes with big friendly pictures and spoken words, then head out on real-world scavenger hunts to find things for themselves.

🔍 EXPLORE OUTSIDE: SCAVENGER HUNTS
• Three hunts to start: Backyard, Neighborhood Walk and Rainy Day Indoors
• The app asks out loud: "Can you find a leaf?"
• Kids snap a photo of each thing they find
• A grown-up taps "Yes!" to confirm, and the photo becomes a sticker
• Finish a hunt to win a trophy 🏆
• Every find is saved in a colorful sticker book

🎨 LEARN THE BASICS
• Animals with their sounds
• Colors, numbers with counting dots, and shapes
• Tap any picture to hear the word spoken aloud

👨‍👩‍👧 MADE FOR FAMILIES
• Less scrolling, more exploring: the app's best moments happen off the screen
• Parents stay involved with a quick check on every photo
• Big buttons and simple screens designed for small hands
• Works offline once installed

🔒 PRIVATE BY DESIGN
• No ads
• No accounts or sign-up
• No tracking or analytics
• No in-app purchases
• Photos stay on your device and are never uploaded
• Settings are protected by a simple grown-up check

Tiny Explorers is made by an independent developer who believes kids' apps should be safe, calm and good for them.
```

---

## Graphics (all in the `store/` folder)

| Play Console field | File | Size |
|---|---|---|
| App icon | `icon-512.png` (repo root) | 512×512 |
| Feature graphic | `store/feature-graphic.png` | 1024×500 |
| Phone screenshots (upload 4–8) | `store/screenshots/*.png` | 1080×1920 |

Suggested screenshot order: `2-hunts`, `3-find-it`, `4-grownup-check`, `5-sticker-earned`, `6-hunt-progress`, `7-sticker-book`, `1-home`.

---

## Other Play Console answers

| Question | Answer |
|---|---|
| Category | **Education** (or Parenting) |
| Tags | Kids, Educational, Outdoor |
| Privacy policy URL | `https://clintyboi5-gif.github.io/tiny-explorer/privacy.html` |
| Contact email | *your support email* (shown publicly on the listing) |
| Contains ads? | **No** |
| App access | All functionality is available without special access |
| Target audience (age groups) | **Ages 5 and under** and **Ages 6–8** |
| Could it appeal to children only? | Yes, designed for children |
| Teacher Approved / Families policy | Opt in to Google Play's **Families** program |
| Content rating questionnaire | Category: Reference, News or Educational → answer **No** to violence, fear, sexuality, language, drugs, gambling. Users can't interact or share content; no location sharing; no purchases. Expected rating: **Everyone / PEGI 3** |
| Government app / financial features / health | No |

### Data safety form

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **No** |
| Is all user data encrypted in transit? | Not applicable (no data leaves the device) |
| Do you provide a way for users to request data deletion? | Not applicable; photos can be deleted in Grown-up Settings |

Why "No" is accurate: photos are stored only on the device (in the app's local storage) and never transmitted. The app contains no analytics, ads or third-party SDKs, and its fonts and images are bundled with the app.

### Permissions to declare
- **Camera**: used only when the child taps "I found it!" to photograph a scavenger-hunt item.

---

## Packaging with PWABuilder: steps

1. Go to **pwabuilder.com**, paste `https://clintyboi5-gif.github.io/tiny-explorer/` and click **Start**.
2. Click **Package for stores → Android → Generate Package**. Keep the suggested package ID (e.g. `io.github.clintyboi5_gif.twa`) or choose your own, then **write it down: it can never change**.
3. Download the zip. Keep **`signing.keystore`** and **`signing-key-info.txt`** somewhere safe and backed up. You need them for every future update, and losing them means you can never update the app.
4. In the zip, open **`assetlinks.json`**. Send it to me (or its contents): it has to be published at `/.well-known/assetlinks.json` on your site, or the Play app will show a browser address bar at the top. (Because the site lives at a GitHub Pages sub-path, this may need a small extra step, and I'll handle it.)
5. In the Play Console, create the app and upload the **`.aab`** file under **Testing → Closed testing** first. New personal developer accounts must run a closed test with at least 12 testers for 14 days before they can publish to everyone.
