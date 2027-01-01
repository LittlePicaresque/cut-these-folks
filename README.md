# Cut These Folks

**Version 0.1.0 beta** · [Project on GitHub](https://github.com/LittlePicaresque/cut-these-folks)

**English** · [Polski](README.pl.md)

> Turn one picture of a character into a PNG without a background, and into a coloured 3D figure. Free, in your browser, without the internet and without AI inside.

**[Open the program](https://littlepicaresque.github.io/cut-these-folks/)** · **[Download it](https://github.com/LittlePicaresque/cut-these-folks/releases)** (one HTML file) · [How it works](#how-it-works) · [What is new](CHANGELOG.md)

![A painted matador on the left, and on the right the same matador without the background](assets/exports/readme/cutout-en.webp)

*Cut out without a single correction. Picture: Édouard Manet, [A Matador](https://www.metmuseum.org/art/collection/search/436960), The Met, CC0.*

Cut These Folks is made for people who play tabletop role-playing games online, first of all on Alchemy RPG, and for everyone who needs a character without its background.

**This is a first public beta, 0.1.0-beta.1.** The PNG and the scene are the finished part. The 3D figures are an experiment. They work best for one standing character seen from the front.

**Why this repository is public:** for security. The code of the finished program is readable, so that anyone can check what it does before using it. Public does not mean open source: the [licence](#licence-in-plain-words) does not allow copying or changing the code.

## Start in a minute
1. Open the program with the link above. Or open the [list of releases](https://github.com/LittlePicaresque/cut-these-folks/releases), take the newest one at the top, download the file that ends with `.html` and open it in a browser. There is nothing to install.
2. Drop a picture on the mat, or choose **Try it on a sample**.
3. The program cuts the character out. Paint green over what must stay and red over what must go.
4. Under the finished picture, next to **Download**, choose **PNG**. In a narrow window the button is called **Save PNG**.

## What works, and how well

| Part | State | What to expect |
|---|---|---|
| **PNG, WebP and a scene** | Ready | In a small trial with 15 pictures of characters, judged by eye by an AI assistant, 8 came out well without any correction, mostly those on a plain background. The others need some strokes or clicks, most of all painted scenes where the character has the colours of its surroundings. |
| **3D figure in colour (GLB)** | Experimental | Best for one standing person. The depth, the sides and the back are guesses. Some characters look good from every side after a few clicks, others need corrections. |
| **Figure for 3D printing (STL)** | Experimental | The program makes closed shapes and says when a figure falls apart or has open edges. Nobody has printed one yet. |

### The picture
- Green and red strokes, a loop around a part, undo and redo.
- **Plain paper behind the character:** white clothes on a white page stay when they have even a faint outline. A soft wash of paint or a disc behind the character goes away by itself.
- **Holes:** the program fills the holes in the character that it is sure about. It frames the doubtful ones, and you click those that belong to the character.
- New colours for whole parts, such as a cloak or a horse, with their light and shadow kept.
- Transparent PNG, WebP at full size, and a square WebP portrait of at most 1360 × 1360 px.
- A picture may have at most 30 MB, 6000 px on a side and 25 megapixels.

![A man in armour with green and red strokes on him, and the finished cutout beside it](assets/exports/readme/strokes-en.webp)

*A harder picture: gold armour in front of dark red curtains took ten short strokes. Picture: Gaspar de Crayer, [Philip IV in Parade Armor](https://www.metmuseum.org/art/collection/search/436049), The Met, CC0.*

### The scene
Choose **Scene** at the top and put up to six characters on your own background or on a plain colour. Move them, resize them, mirror them and say who stands nearer. They share one shadow. The picture can have the shape of the background, or 16:9, 4:3, 1:1, 3:4 or 9:16. Save it as PNG, JPEG or WebP.

![The man in armour and the matador standing together in a painted landscape](assets/exports/readme/scene-en.webp)

*Both characters from the pictures above on one background. Background: Philipp Hackert, [View of the Gulf of Pozzuoli from Solfatara](https://www.clevelandart.org/art/1983.14), The Cleveland Museum of Art, CC0.*

### The figure
Work on the figure on a computer, in a window at least 1081 px wide. The steps and most tools are only there.

Choose **3D figure** at the top. A new figure of a person begins with four short steps. **Skip the steps** opens all the tools at once, and what the program has found stays:
1. **Points and pose:** the program finds the head, arms and legs. Drag the points that lie in a wrong place, and show the hands when it asks.
2. **Head and hair:** the head gets its own sides and back. Choose the hair, no hair, or a hood or helmet.
3. **Weapons and things:** the program looks for long weapons and round shields and makes them solid, smooth bodies. Add what it has missed from a list of 30 things.
4. **Depth:** look at the figure from the side and bring an elbow or a knee nearer or farther.

After that you see the front and the side next to each other, with six tools:
- **Character and weapons:** person, robe, rider or animal, or your own STL or GLB as a template. The weapons and things are here too.
- **Move:** drag a point and the arm or leg bends or stretches. **Separate what sticks** cuts off what a part drags along by mistake. Under **A piece**, one click with the **Sphere** takes a whole thing, such as the head of a flail.
- **Shape:** the head, the clothes, the hands and the back, with dots that you drag. Under **Sculpt** you pull, raise, press and smooth the figure, and add studs and spikes.
- **Remove and smooth:** draw around a piece or a line across it, and it is gone. A loop inside the character smooths a bump.
- **Colours:** new colours for parts, and the look of the back.
- **Size and files:** height, base, the files for printing and for Tabletop Simulator, and a ready STL or GLB made smaller.

You can save GLB, STL, PLY, a paper figure, a PNG of the figure from any side, and a ZIP for Tabletop Simulator.

![The figure of the man in armour from the front and from the side, with points on its joints](assets/exports/readme/figure-en.webp)

*The figure after the four steps, without any correction.*

![The same figure from the front, from the side and from the back](assets/exports/readme/views.webp)

*The same figure: front, side, back. The front comes from the picture. The side and the back are worked out, and it shows: the rich pattern turns into patches, and the thin baton has become too thick.*

### Your work in one file
**Save work** puts the picture with your strokes, points, weapons, colours and the scene into one `.cutfolks` file on your computer. **Open work** on the start screen brings it back. Your picture is inside that file, so give it only to people who may have the picture.

### On a phone
You can cut out a character, save the PNG and put together a scene. A photo of up to 64 megapixels is made smaller first. To correct a 3D figure you need a computer: save your work on the phone and open it there.

## How it works
**In short:** the program compares the colours in your picture, looks for the shortest border that follows the edges of the character, and then works out a body from the shape. All of it is arithmetic that your own computer does, usually in a few seconds.

### From the picture to the PNG
1. **Colours become numbers.** Every pixel is changed to the CIE Lab colour space, where distances between colours are close to what the eye sees. Three more numbers describe its surroundings: the average lightness and the local contrast at two scales. That makes six numbers for each pixel.
2. **Two descriptions.** The colours of the character and those of the background are each described by a mixture of a few Gaussian distributions. For every pixel the program works out which description fits better, as the logarithm of the ratio of both probabilities.
3. **The border.** The program looks for the division with the lowest total cost. A pixel on the wrong side costs something, and so does every piece of border, but a border along a visible edge is cheap. This is a *continuous minimum cut* (weighted total variation), solved with the Chambolle–Pock method. Steps 2 and 3 repeat a few times, first on a small copy of the picture and then precisely along the border.
4. **Your strokes.** What you paint stays as you painted it. Around a stroke its influence falls with the *geodesic distance*: the way through similar colours is short, and the way across an edge is long.
5. **Plain backgrounds.** On smooth paper the program also rolls a small disc inwards from the edges of the picture. The disc does not fit through small gaps in an outline, so a white dress on a white page stays.
6. **The soft edge.** A *guided filter* makes the border half transparent where hair or fur is thin. Then those pixels take on the colour of the character right beside them, so that hardly any halo of the old background is left.

### From the PNG to the figure
1. **From flat to round.** The height `h` inside the outline is the solution of the Poisson equation `∇²h = −c`, with `h = 0` at the outline, and the half thickness is `√h`. With `c = 2` a long strip becomes a round rod, and with `c = 4` a circle becomes a ball.
2. **People.** For a person that alone is not enough. The program finds the joints: it tries the possible places of the head, arms and legs and takes the set with the lowest total cost. On these joints it lays a body and a head whose side view was drawn by hand. Your picture says how wide each part is.
3. **Weapons.** The program measures the edges of a sword or a staff in the picture, takes it out and puts a separate, smooth solid in its place.
4. **A closed shape.** The front and the back are two surfaces on one grid, joined by a wall at the outline. The program counts the edges. In a closed shape every edge belongs to exactly two triangles.
5. **Colours.** The front takes them straight from the picture. The sides continue the clothes inwards from the edge of the picture and get calmer on the way. The middle of the back is filled with small pieces of the picture from the same height, and the face usually gives way to hair.
6. **Files.** The triangles are written as GLB with the colours, or as STL in millimetres. To make a file smaller, the program merges the points whose loss changes the shape least (*quadric error metrics*).

### Why it needs no AI and no server
- **No AI:** an AI model has learned from a very large number of pictures what a person usually looks like. This program knows only your picture and a few rules written by people. To cut out a character that is mostly enough, because the colours are in the picture and you can show the rest with a stroke. So there is no model to download, and the same picture with the same strokes gives the same result in the same browser.
- **No server:** this work is small enough for an ordinary computer. Everything runs in your browser, so there is nothing to send and no account to make.
- **Where AI is better:** the program does not understand what it sees. It can take a tree for a part of the character when their colours match. It cannot know what the sides and the back look like either. It guesses them with simple rules, and a trained model would often guess better.

## It works offline: check it yourself
1. Download the HTML file.
2. Turn off the internet: Wi-Fi off, cable out, or flight mode.
3. Open the file and make a PNG. Everything works.

Your pictures are never sent anywhere. The file itself forbids it: a rule near its top (`Content-Security-Policy`, `default-src 'none'`) tells the browser to block the program's requests to other addresses. You can read the program too. Open the file in a text editor: the code is not shortened or scrambled, and the comments are still there.

- The browser remembers your language, the colour of the mat and the 3D models that you add as templates, on your computer only.
- When you use the program from its web page, GitHub serves that page and sees the visit, as with any website. Your pictures still stay with you.
- Links to other websites open only when you click them.

## Is my file the right one?
Every release has a file `SHA256SUMS`. It holds a checksum, a kind of fingerprint of each file. The same checksum means that your copy is exactly the published one.

Open a terminal in the folder with the downloaded file and use the name of your file:

| System | Command |
|---|---|
| Windows (PowerShell) | `Get-FileHash .\cut-these-folks-0.1.0-beta.1.html` |
| macOS | `shasum -a 256 cut-these-folks-0.1.0-beta.1.html` |
| Linux | `sha256sum cut-these-folks-0.1.0-beta.1.html` |

Compare the result with the line in `SHA256SUMS`. Capital and small letters mean the same. GitHub also shows its own SHA-256 of each file on the release page. If they differ, delete the file and download it again from this repository. A checksum shows that a file was not changed on its way to you. It does not prove that a program has no faults.

## You are responsible for the pictures you use
Before you rework or share a picture, make sure that you have the right to. The program cannot check it.

| Usually fine | Ask or check first | Do not use |
|---|---|---|
| Pictures you made yourself | Commissioned art: check what your agreement allows | Art found online with no licence stated |
| Public domain and CC0 | CC BY and CC BY-SA: give credit and say what you changed; SA also sets the licence of your version | Works under a "no derivatives" (ND) licence, if you want to share the result |
| Pictures whose licence allows changes | Non-commercial (NC) licences: not for anything you sell. Photos of people: ask them too | Someone else's characters, logos or art without permission |

Removing a background or making a figure gives you no new rights to the original. This is a plain reminder, not legal advice.

## What has been tried
- **Tried:** the whole way in Chrome on Windows and on an Android phone, and a 3D figure loaded into Alchemy RPG.
- **Not tried yet:** Safari, a real 3D print, and figures in Blender or Tabletop Simulator. If you try one of these, please [tell us how it went](https://github.com/LittlePicaresque/cut-these-folks/issues).

Safari may not save WebP. The program then says so and offers the PNG.

## Known weak spots
- A character in the same colours as its background needs several strokes, sometimes a loop. A detailed background, such as a forest or a room, is the hardest.
- In a scene every character keeps the light and the colours of its own picture, so on a very different background it can look pasted in. The shadow expects a flat floor.
- A rider, an animal, a crouching character or several characters at once make worse figures than one standing person. Templates expect a person seen from the front, and a rider or an animal seen from the side.
- The sides and the back of a figure are guesses. Rich patterns turn into patches there, and when the program is not sure who it sees, the back is a mirror of the front, sometimes with a face. **Hide** under **Colours**, **Back of the figure** takes the face off.
- The program often has to ask about hands. Characters with a very large head, a hunched back or a wide cloak get more wrong points.
- It finds a closed helmet, but not one with an open face. Choose **Hood or helmet** for it. Horns and large ears stay flat.
- You have to add short weapons, flails, crossbows, books, bags and shields that hide behind the body by hand.
- Cloaks and hair stay close to the body even when you place them in front or behind.
- The head and the clothes cannot be shaped together with a template.
- The sphere also takes a piece of the body that the thing touches. **Deselect** takes that piece away. **Make round** is for round things only: a shield gets a bulge from it.
- Studs keep their colour when you change the colours of the figure.
- The file with your work holds no undo steps. A large picture saved on a computer may not open on an iPhone.

## Bugs and ideas
Use the [Issues](https://github.com/LittlePicaresque/cut-these-folks/issues) tab, in English or Polish. Say which browser you use and which version of the program it is (**Settings**, then **About**; in a narrow window just **About**). Add a picture only if you may publish it, because everyone can see it there.

Found a security problem? Do not open a public issue. Use **Security → Report a vulnerability**.

## Licence in plain words
- **Use it for free**, also to earn money.
- **What you make is yours**, as far as the original picture allows. The author of the program claims no rights to it.
- **Selling or publishing your work?** Say that you used the program:
  > Made with Cut These Folks by LittlePicaresque: https://linktr.ee/littlepicaresque

  When you share for free, the line without the address or a tag of the author is enough. Playing with your group needs no credit.
- **Pass the program on** for free and unchanged. Do not sell it or remove its name.
- **Read the code**, but do not copy it or any part of it into other projects, and do not make changed or derived versions, by hand or with any tool, including AI.

This is a summary, and the full terms are in [LICENSE](LICENSE). This is not an open source project: this repository holds the finished program and not its working files. The font and the pictures on the start screen are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and [ASSETS.md](ASSETS.md).

## How it was made
The idea and the decisions are LittlePicaresque's, who also tries the program out. The code was written with the help of AI assistants, and they test it too. The program itself runs without AI: it cuts out and builds figures with ordinary calculations on your computer. It contains no AI-generated pictures.

Cut These Folks is an independent project. It is not made or endorsed by the makers of Alchemy RPG or Tabletop Simulator.

## Support
Did it save you time or make your game nicer? You can buy me a coffee and see my other work: [linktr.ee/littlepicaresque](https://linktr.ee/littlepicaresque).
