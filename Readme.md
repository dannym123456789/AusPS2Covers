<img src="ProjectResources/Logo_with_text.png">

# Hello and welcome to the Australian PS2 Cover Project!


Over the 15 years I've been messing around with the PS2, I've noticed that we Australians have been missing out. Now it's time to change that, because we deserve the cover art we remember, in high quality!

The ultimate goal is to build a complete library of Australian and New Zealand PS2 game covers, with high-quality scans, a low barrier for contributing, and full PCSX2 compatibility.

This is where you come in. Below, you'll see a list of contribution levels. If you have an Australian copy of a game and would like to see it in your PCSX2 library, now's your time to shine. Just choose the contribution level that best suits your skills and follow the instructions.

I'll be starting off with around 50 games, some of which you may already have, and I'll be adding them over the next few months. And as a community, no, as a country, we can work together to build the PS2 cover repository we deserve!

## PCSX2

Let's start with this, as I'm sure you're all looking to use this repo, not just contribute to it. *Well, maybe I am.*

In PCSX2, go to the top menu and click **Tools**, then **Cover Art Downloader**.

Once it opens, copy the link for your preferred style of art from below and paste it into the text box provided in the Cover Art Downloader.

If you have games from other countries that are *legally acquired imports*, you can also add the URL from the [Xlenore/PS2-Covers](https://github.com/xlenore/ps2-covers) project on the second line of the same text box.

Once you've added your links, click **Start**.

PCSX2 will download all available cover art for your games from this repo. *And all the art from your legally acquired imports if you added the second link*


### 2D

```text
https://raw.githubusercontent.com/dannym123456789/AusPS2Covers/main/Covers/EMUReady/2D/${serial}.jpg
```

### 3D

```text
https://raw.githubusercontent.com/dannym123456789/AusPS2Covers/main/Covers/EMUReady/3D/${serial}.png
```

Missing some cover art? See below for how you can contribute!

## Contributing Your Cover Art

This is the pièce de résistance of this project. If no one contributes, then this project is dead in the water. But my dream for this project is to have the high-quality covers we deserve while still keeping it easy for anyone to get involved.

This is where the contribution levels come in. No, they're not money tiers like Patreon or GoFundMe. They're simply a set of guidelines ranging from the easiest tasks to the hardest. Many hands make light work, as they say.

*Quick note before we get started: If you have Platinum cover art or other special editions, you're welcome to add those to the repo too. **BUT THEY WILL NOT SHOW UP IN PCSX2.** Feel free to download and add them manually for now... Just make sure to read the Games List README before submitting your pull request.*

### Level 0 - Fork the Repo

This is the most basic thing you need to do. It's how GitHub works!

* Above the About section at the top of the page, press the **Fork** button.
* On the next page, leave everything at its default settings and press **Create fork**.
* You now have your own version of the repo!
* At this point, if you prefer, you can download `ToolBox.zip` from the Releases section. It contains everything you need for each contribution level, all bundled together in one nice, neat package!
* Make your additions using the guides below.
* Once you're finished, click the **Contribute** button and open a pull request.
* Add a title and description, then press **Create pull request**.

Pull requests will be responded to at a minimum of once a month.

### Level 1 - Raw Scans

This is uploading the original scan of the cover art, and it's the essential first step.

Why is it required? Because this is a community project where everyone should be able to jump in and contribute. Maybe you just want to upload a scan and leave the rest to someone else. That's awesome, and thanks for helping!

See the README before scanning and uploading:

[Covers/Scans/RawScans/Readme.md](https://github.com/dannym123456789/AusPS2Covers/blob/main/Covers/Scans/RawScans/Readme.md)

### Level 2 - Cropped&Cleaned (C&C)

If you know your way around Photoshop, you're up! Use the provided templates to crop a scan and edit to your heart's content. You can even remake an existing C&C if you think you can do a better job!

Just like Level 1, this step is required before any artwork can move on to Levels 3 and 4.

See the README before getting started:

[Covers/Scans/Cropped&Cleaned/Readme.md](https://github.com/dannym123456789/AusPS2Covers/blob/main/Covers/Scans/Cropped%26Cleaned/Readme.md)

### Level 3 - 2D Covers

If you know your way around Photoshop, you're up! *Wait, didn't I already say that?* Anyway, pretty much the same as Level 2, just using the 2D art template in the Templates folder.

See the README before getting started:

[Covers/EMUReady/2D/Readme.md](https://github.com/dannym123456789/AusPS2Covers/blob/main/Covers/EMUReady/2D/Readme.md)

### Level 4 - 3D Covers

A little more tricky here. You're basically using the Blender model in the Templates folder to render an image with the cover wrapped around it. So, if you understand Blender *at least better than I do* and have a PC with the chops to render it, jump on in and have a go.

See the README before getting started:

[Covers/EMUReady/3D/Readme.md](https://github.com/dannym123456789/AusPS2Covers/blob/main/Covers/EMUReady/3D/Readme.md)

## Stretch Goals!
*No, it's not a money thing.*

I've got some big ideas, but not a lot of time to implement them all. So, before I go ahead and sink a bunch of time into setting them up, I want to gauge interest first.

#### 1. The Downloader

A super simple idea, but a big one to implement. I want to make (I mean, tell the AI to make) a web-based downloader for the covers.

It would allow you to upload your `gamelist.cache` file from PCSX2 and give you a list of all your games. From there, you could select which version of the cover art you'd like to download, such as Platinum, Special Editions, etc.

It would then bundle everything into a single ZIP file, ready for you to drop into your PCSX2 Covers folder, or the equivalent folder for PS2 emulation on your Xbox, Steam Deck, PS5, etc.

#### 2. Self-Hosting

Okay, this one is a little bit of a money thing, BUT I'M NOT ASKING FOR ANY!

Again, I don't want to go ahead and spend a bunch of money if no one is interested. But if this project doesn't flop, I'd love to move from Google Drive hosting for our Raw Scans to our own web server and website that everyone can access.

This would also give us the option of having our own custom links in PCSX2 and help avoid any link issues that might come up in the future with Google Drive.

## Credits!
Now, I know a lot of things, but not everything, so here's a list of all the people and places that have helped me along the way.
* [xlenore - Inspiration for the project](https://github.com/xlenore/ps2-covers)
* [PSX Data Center](https://psxdatacenter.com/psx2/plist2.html)
* [PCSX2 Wiki](https://wiki.pcsx2.net/)
* [SuperRetro](https://superretro.com.au/)
* [Chromagi](https://chromagi.com/sony/ps2/)
* A bunch of random eBay people
* And *cough cough* the AIs [GPT](https://chatgpt.com/) & [Claude AI](https://claude.ai/)

## FAQ

<details>
<summary>Where are all the frequently asked questions?</summary>

Well, no one's asked me any questions yet!

</details>

