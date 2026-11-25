# Hello and welcome to the AUS PlayStation 2 Cover Project!


Over the 15 years I've been messing around with the PS2, I've noticed that we Australians have been missing out. Now it's time to change that, because we deserve the cover art we remember, in high quality!

The ultimate goal is to build a complete library of Australian and New Zealand PS2 game covers, with high-quality scans, a low barrier for contributing, and full PCSX2 compatibility.

This is where you come in. Below, you'll see a list of contribution levels. If you have an Australian copy of a game and would like to see it in your PCSX2 library, now's your time to shine. Just choose the contribution level that best suits your skills and follow the instructions.

I'll be starting off with around 50 games, some of which you may already have. And as a community, no, as a country, we can work together to build the PS2 cover repository we deserve!

## PCSX2

Let's start with this, as I'm sure you're all looking to use this repo, not just contribute to it. *Well, maybe I am.*

In PCSX2, go to the top menu and click **Tools**, then **Cover Art Downloader**.

Once it opens, copy the link for your preferred style of art from below and paste it into the text box provided in the Cover Art Downloader.

If you have games from other countries that are *legally acquired imports*, you can also add the URL from the Xlenore/PS2-Covers project on the second line of the same text box.

Once you've added your links, click **Start**.

PCSX2 will download all available cover art for your games from this repo. *and all the art form your legally acquired imports if you added the second link*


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

*Quick note before we get started: If you have Platinum cover art or other special editions, you're welcome to add those to the repo too. Just make sure to read the Games List README before submitting your pull request.*

### Level 0 - Fork the Repo

This is the most basic thing you need to do. It's how GitHub works!

* Above the About section at the top of the page, press the **Fork** button.
* On the next page, leave everything at its default settings and press **Create fork**.
* You now have your own version of the repo!
* Make your additions using the guides below.
* Once you're finished, click the **Contribute** button and open a pull request.
* Add a title and description, then press **Create pull request**.

Pull requests will be responded to at a minimum of once a month.

### Level 1 - Raw Scans

This is the least technical level. All you need is a copy of the game you want to see in PCSX2 and a 600 DPI scan of its cover.

#### Tips:

* If you don't own a good scanner, Officeworks usually does scans for around 60c each if you take them to the service desk.
* Both Officeworks and GitHub in the browser have a 25 MB upload limit. Bring a USB and have a look at the upload script in the Tools folder.
* If you're having trouble getting the cover to sit flat on the flatbed scanner, placing a sheet of A4 EVA foam on top can help flatten it out. (You can also purchase the foam at Officeworks.)

#### Guidelines:

* Start by checking the games list to see if a scan has already been uploaded.
* Take your game cover out of the case.
* Scan the entire cover, including the front, back and spine, on a flatbed scanner at 600 DPI using A4 size and a high-quality scanner.
* Upload it using the upload script provided in the Tools folder (there's a README in there too).
* If you're finished here, open the `GamesList.csv` spreadsheet and mark the Raw Scans entry for your game as `Yes`.

#### No-No's:

* Editing the raw scan in any way. We want the original so future edits can be made.
* Banding or scan lines in the scan.
* Scans below 600 DPI.
* Photos or automatic document feeder (ADF) scans.


### Level 2 - Clean and Crop (C&C)

This is for the Photoshop nerds out there; the aim here is to have a display copy of the full cover ready to be used in making the 2D and 3D variants

#### Tips:

* Krita is free, and Photoshop is not.
* You do not need to be the original uploader of the raw scan to make a C&C version of a game.

#### Guidelines:

* Start by downloading the `.kra` or `.psd` templates from the `Tools/Templates` folder.
* Download the raw scan you're making a C&C version of, or use the one you uploaded in Level 1.
* Open the template and copy the raw scan into it without resizing the canvas.
* Move and rotate the scan to fit just the cover within the canvas.
* You can now use your Photoshop skills to touch up the artwork as much as you like to make it look great!
* Remove any blemishes, adjust colours, and generally clean up the artwork. The goal is to get it as close to factory condition as possible.
* Once you're done, export the finished cover as a `.PNG`.
* The file size should be small enough that you won't need an upload script, but there's one in the `Scripts` folder specifically for C&Cs if you need it.

#### No-No's:

* Uploading a C&C copy that's worse than what's already available.
* Not uploading a `.PNG`.
* Changing the canvas size (this will break things in other levels).
* Getting butt-hurt if someone uploads something better than yours.
