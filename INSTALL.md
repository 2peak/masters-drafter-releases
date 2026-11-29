# Install Masters Drafter

Masters Drafter is a Brawl Stars draft helper. It runs on a Mac with an **Apple Silicon** chip (M1 or newer) — not on an Intel Mac. You need your own player tag, the one under your name in Brawl Stars.

1. **Download.** On the [releases page](https://github.com/2peak/masters-drafter-releases/releases), open the newest version and download the file ending in **`-mac.zip`**.
2. **Move it to Applications.** Open the zip, then **drag** `Masters Drafter` into your **Applications** folder. Drag it — don't double-click it in Downloads. macOS runs an app opened from Downloads out of a read-only copy, and it won't be able to update itself later.
3. **Clear the download flag.** Open **Terminal**, paste this line and press Return:

   ```
   xattr -dr com.apple.quarantine "/Applications/Masters Drafter.app"
   ```

   Do this even if the app seems fine. It's what lets updates install, and it's also the fix if you ever see "the app is damaged" — it isn't.
4. **Throw away the download.** Delete the zip and the copy in Downloads, so you always open the one in Applications.
5. **Open it the first time.** Double-click it in Applications. macOS will say it can't verify the app: click **Done**, then open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to Masters Drafter. Confirm with your password or Touch ID. You only do this once.
6. **Create your folder.** On the first screen, click **Create ~/Masters Drafter**.
7. **Type your tag.** The app asks who's playing. Type your player tag — a leading `#` is fine either way. It's kept on your Mac.
8. **Wait a minute.** The stats download by themselves and the draft screen opens when they arrive.

## After that

- The app checks for new versions when you open it. If one is ready it asks **Install now** or **Later**; nothing changes until you click. You can also use **Masters Drafter → Check for Updates…**.
- If an update ever says it couldn't be installed, your app is in the wrong place: redo steps 2 to 4 and it won't happen again.
- Your ratings, builds, favourites and draft notes stay in `~/Masters Drafter/team/` on your Mac.
- Your points, record and brawler pool arrive from Peak's Mac. If a note says **"Ask Peak to add you"**, he hasn't added your tag yet — send it to him.

Send other people the [releases page](https://github.com/2peak/masters-drafter-releases/releases), not the app itself: a copy sent by AirDrop or iMessage is far more likely to show "damaged".
