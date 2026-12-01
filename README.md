# 🎵 qobuzdlx.web - Download Your Qobuz Music Library Easily

[![Download qobuzdlx.web](https://img.shields.io/badge/⬇_Download-qobuzdlx.web-6f42c1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Furkanpesen-wq/qobuzdlx.web/releases)

**Visit this link to download the application:** https://github.com/Furkanpesen-wq/qobuzdlx.web/releases

qobuzdlx.web is a small, self-hosted web app that lets you search Qobuz and download the music your subscription already gives you access to — neatly organized into a tagged library that works with any music player. It runs in a tiny Docker container, so it works the same way on a normal Windows PC, a laptop, or a home server. No programming, no terminal commands, no complicated setup files.

---

## ✨ What Is qobuzdlx.web?

qobuzdlx.web is a private web page that runs on your own computer. You open it in your browser, type in a song, album, or artist, and it talks to Qobuz for you. When you pick something, it downloads the audio files and saves them to a folder on your machine — properly named, properly tagged, and ready to play.

Because it runs on your own hardware, your listening library stays with you. Nothing is uploaded to a third-party service, and there are no monthly fees beyond the Qobuz subscription you already have.

The whole thing ships as one compact Docker image that supports both standard Intel/AMD computers (x86) and smaller ARM devices. That means the exact same download works whether you are on a desktop tower in the study or a tiny always-on box in the cupboard.

---

## 🎧 What You Can Do

- **Search Qobuz from a clean web page.** Type an artist, album, or track name and browse the results instantly.
- **Download your subscription's music.** Grab individual tracks, whole albums, or full discographies in one go.
- **Get high-resolution audio.** qobuzdlx.web preserves the quality your subscription entitles you to, including Hi-Res FLAC where available.
- **Build a tagged library automatically.** Every file arrives with correct artist, album, track number, title, and cover art already filled in — no manual fixing afterwards.
- **Keep everything in one tidy folder.** Files are sorted into a sensible folder structure so Plex, Jellyfin, foobar2000, VLC, or your phone's music app can read them without extra work.
- **Run it headless.** Set it up once, leave it running in the background, and access it from any browser on your home network.
- **Stay private.** Your credentials and your music never leave your own machine.

---

## 💻 Before You Begin

You do not need to know anything about coding. You only need a few ordinary things in place first:

1. **A Windows 10 or Windows 11 computer** (64-bit). Both standard Intel/AMD PCs and ARM-based Windows devices are supported.
2. **Docker Desktop for Windows.** This is a free, well-known program that runs small self-contained apps like this one. Download it from Docker's official website and install it the way you would install any normal Windows program. When it finishes, start it and leave it running — you will see a small whale icon near your clock.
3. **An active Qobuz subscription.** qobuzdlx.web downloads the music your subscription already lets you stream. It cannot unlock anything your account does not have access to.
4. **A little free disk space.** Music files are large. A single Hi-Res album can be several hundred megabytes, so plan for a folder with plenty of room — a few gigabytes is a comfortable starting point if you intend to build a collection.
5. **About two gigabytes of memory** available to Docker. This is well within what a normal modern PC has.

You do not need to install Rust, Node.js, or any developer tools. Those are already baked into the image.

---

## 📥 Download the Application

**Visit this link to download the application:** https://github.com/Furkanpesen-wq/qobuzdlx.web/releases

Open the page and look for the most recent release listed at the top. Releases are labeled with version numbers and dates, so the newest one is easy to spot. Download the file attached to that release and save it somewhere you will remember, such as your Downloads folder or a dedicated folder on your Desktop.

Once the download finishes, keep that file handy — you will use the same page again whenever a newer version is published. Bookmarking it now saves you hunting for it later.

---

## 🚀 Getting Started After Downloading

When the download is complete, open Docker Desktop from your Start menu and wait until it says it is running. Then load the downloaded application into Docker using the file you just saved.

The very first launch takes a minute or two while Docker prepares everything. After that, starting and stopping is quick.

Once it is running, open your normal web browser — Chrome, Edge, Firefox, whatever you use — and go to the address shown in the app's information panel. You will see the qobuzdlx.web home screen with a search bar waiting for you. There is no separate desktop program to install and no shortcuts to create; the browser page *is* the app.

If you want to reach it from another device, such as a phone or tablet on the same Wi-Fi, type the same address into that device's browser. The interface adapts to smaller screens, so it stays usable on a phone.

---

## 🔑 Connecting Your Qobuz Account

Before your first download, the app needs to know who you are.

Open the settings area of the web page and enter the email address and password you use for Qobuz. qobuzdlx.web uses these only to sign in on your behalf and to request the files your subscription covers. They are stored on your own machine, inside the app's private data area — never sent anywhere else.

Once signed in, the search bar becomes fully active. If you ever change your Qobuz password, come back to this same settings screen and update it there.

---

## 🎼 Downloading Music Step by Step

1. Type a song, album, or artist name into the search box and press Enter.
2. Browse the results. Artwork, album titles, and track counts are shown so you can pick the right version.
3. Choose what you want. You can select a single track, a full album, or everything by an artist.
4. Pick your quality setting if you want to force a specific format. Leaving it on the default grabs the best version your subscription allows.
5. Start the download and watch the progress indicator. Large albums take a few minutes depending on your internet speed.
6. When it finishes, the files are already sitting in your library folder, fully tagged and organized.

There is no need to rename anything or drag files around afterwards. The folder structure and the tags are written correctly the first time.

---

## 🗂 How Your Library Is Organized

Everything lands in a single library folder with a clear hierarchy: artist first, then album, then track number and title. Cover art is embedded directly inside each audio file, so artwork appears in every player that supports embedded images.

Because the tags are standard and correct, your library will sort properly in Plex, Jellyfin, Emby, foobar2000, MusicBee, VLC, iTunes, and on phones and portable players. Album artists, track numbers, disc numbers, and years are all filled in — which means no more "Unknown Artist" clutter.

You can point your media server at this folder at any time. It will simply pick up whatever is there.

---

## 🛠 Common Questions

**Do I need to keep Docker running?** Yes, while you are using the app. You can close the browser tab whenever you like and reopen it later.

**Where do my downloads go?** To the library folder you selected during setup. You can change the location in the settings area at any time; existing files stay where they are until you move them.

**Can I download while my computer is asleep?** No — the machine needs to be awake and Docker needs to be running. If you want downloads to continue unattended, a small always-on device such as an ARM mini PC or a home server is the ideal home for it.

**Will this use up my subscription's allowances?** It downloads exactly what your subscription entitles you to, at the quality your plan supports.

**Something looks stuck.** Stop the app, start it again, and refresh the browser page. Downloads interrupted midway can simply be started again; completed files are skipped.

---

## 🔄 Keeping It Updated

New versions appear on the same releases page you used earlier. Bookmark it: https://github.com/Furkanpesen-wq/qobuzdlx.web/releases

When a newer release is published, download it and load it the same way you did the first time. Your settings, your account details, and your downloaded library remain untouched — only the application itself is replaced.

---

## 🤝 Feedback and Support

If something does not behave the way you expect, or you would like to see a feature added, open an issue on the repository page. Clear descriptions help: mention what you clicked, what you expected, and what actually happened. Screenshots of the web page are especially useful.

Starring the repository is the simplest way to say thanks and helps other people find the project.

---

Keywords: axum, docker, dockerfile, flac, hires, hires-audio, music, music-download, music-downloader, music-library, qobuz, qobuz-dl, qobuz-download, qobuz-downloader, rust, self-hosted, self-hosting, selfhosted, sveltekit, web-app