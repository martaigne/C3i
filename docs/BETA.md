# C3i Windows beta

Windows x64 · game reference build 1.4.344.0 · English game UI.
Linux capture, OCR and the frontend are not supported in this build.

## Start

> **This Windows beta is unsigned.** Windows may show “Unknown publisher”
> or a SmartScreen warning. Only download the installer from
> [C3i GitHub Releases](https://github.com/martaigne/C3i/releases).
> Check its SHA-256 against the `Setup.exe` entry in that release's
> `SHA256SUMS.txt`. If the checksum is missing or doesn't match, don't run it.

1. After checking the download, run the installer. For a portable ZIP, extract the entire archive
   to a writable folder and keep `reader/` beside `C3i.exe`.
2. Install the **.NET 10 Desktop Runtime, x64** if Windows asks for it:
   <https://dotnet.microsoft.com/en-us/download/dotnet/10.0>.
3. Open `C3i.exe`. Open **Tools… → Game setup…** if setup is not already visible.
   Find the installed PGI/Steam copy, or browse to its `Bin64/MWOClient.exe`.
   Choose MWO's existing `Omicron.log`. Run MWO once first if its log folder does
   not exist. Steam libraries on another drive can be detected or chosen manually.
4. Choose **Check and save setup**. The check reads game files and checks the
   bundled reader, English OCR and Windows window-capture support. It takes no
   screenshot and does not launch the live reader. Missing English OCR must be
   installed through Windows language settings.
5. Optionally choose **Tools… → My Pilot…** and save your exact MWO pilot name,
   including spaces. Blank uses **My Pilot** without assigning your weapons to
   a roster row. This is a local preference; no login or API key is involved.
6. Close setup. Choose **Start reader** before queueing. It waits for the next
   map-loading log marker. Opening C3i alone never starts capture.

Sessions default to two hours. When that session expires, choose **Start reader**
again before the next queue. This is separate from the per-map limit: the
reader permits up to forty minutes from the original map-loading marker, while
MechLab, completed results and exact-MWO foreground checks still stop capture.
The timer does not renew itself as new frames or deployments arrive.

8v8 support requires visible roster geometry. Drop-deck TAB distinguishes current
friendly chassis and waiting-to-drop states; an incomplete 12v12 OCR list cannot
establish a smaller team. Four visible deployment icons and complete result-table
geometry support event Team Stats, per-team MVPs and session damage/share/rank.
Punch-up and damage/ton remain unavailable without a supported total deployment
weight. Preserve a normal in-game Team Stats screenshot for those events too.

The same saved installation supplies capture identity, ’mech validation, tonnage
and readable map names. Unknown game builds are refused by setup, rather than
silently using another build's catalogue. The game files are read, never changed.
Pause the reader before changing the installation. Closing C3i stops its owned
reader; separately started readers stay read-only.

Settings and recordings outside a development checkout live in
`%LOCALAPPDATA%\C3i`. No account login or MWO API key is needed. Published Jarl
percentiles use a separate public exact-name lookup; automatic lookup can be
disabled from **Ratings…**.

The weight-composition gauge and catalogue references are included through local
game-file reads. The private chassis-role table is not distributed. Consequently,
role-based estimates can remain unknown. **Import optional role estimates…** in
Game setup accepts an existing sourced `c3i_composition_roles_v1` file; importing
it does not establish fitted equipment or actual builds.

## Useful testing

For observed builds, set My Pilot before queueing and leave your own weapon panel
visible normally. After destruction, hold a named spectator view for roughly
8–10 seconds to allow two independent list reads. Check Build Type and select
that pilot for weapon counts/time. A partial list stays unknown; the unchanged
per-match acquisition budget means every spectator may not be read. Ordinary
match builds should survive TAB and camera changes. Multi-deployment events keep
earlier lists historical when the current deployment is unproven. Enemy target
weapon rows remain unpaired; chassis matching alone never assigns a build.

Name changes apply from the next observed frame. Replay before that setting or
weapon discovery does not gain a future identity/build. The setting is stored
locally under `preferences/pilot.json` and is not included automatically in beta
evidence packets.

Try a few matches with both Inner Sphere and Clan HUDs. Include the loading
screen, a brief TAB view, targeting, spectating, notifications and Team Stats.
Keep MWO focused on **Team Stats for at least fifteen seconds** after the match.
For multi-drop events, allow **about twenty seconds**, or wait for C3i's read
confirmation. OCR spellings remain provisional; unreadable rows/values stay unknown.
If Team Stats shows a disconnected pilot with missing values, C3i can still show
the corroborated rows. The completeness counter includes the missing cells.
Team awards and team-relative analytics wait for the values they require.
Enemy lance assignments come from the visible Team Stats labels. If a pilot's
assignment is still unconfirmed, the confirmed groups remain visible.

To fix a pilot's spelling, right-click the roster row and choose **Edit Pilot
Name…**, press **F2** with the row focused, or use the button under Pilot Details.
Enter the name as shown in MWO, including spaces and punctuation. The correction
is saved locally for that match once C3i has seen the pilot in a complete visible
team roster. Use **Restore OCR Name** in the same dialog to undo it.

Report actual game capture dimensions, window mode, HUD scale and field of view
where known. The monitor's advertised resolution may differ from the game's
rendering resolution. C3i's own monitor/display scaling is a separate setting.
Laptop/1080p, portrait and ultrawide cases are especially useful. Some strict
digit fallbacks currently require at least 1,400 pixels of capture height; lower
resolutions need their own real fixtures, not an assertion that scaling fixes OCR.

Try moving C3i by the title bar, dragging between monitors and using Windows Snap
to maximize/restore it. During a native drag the content keeps its current layout;
the final viewport is applied on release. This avoids repeated text reflow and
holds frontend refresh work until input settles. Backend capture policy and
cadence are unchanged. Note any remaining pauses and whether DPI changed.

## Updates

In an installed copy of beta.10 or later, open **Tools → Check for Updates**.
Choose **GitHub Releases** for published betas or **Local Test Feed** for
offline testing. C3i remembers the source. If you previously enabled startup
checks, they stay local until you switch. No GitHub login is needed. A private
repository or draft release is unavailable to the public updater.

In beta.11 and later, a successful check for a newer beta shows **Update
Available** beside the version in the lower-left corner. Select it to read
the release notes. On narrow windows the notice sits above the diagnostics.

**Check on startup** is optional and only checks release information. Review
the notes and compare the displayed SHA-256 with the full package entry in
`SHA256SUMS.txt`. This beta is unsigned. Choose **Install and Restart** only
between matches, outside the queue. If installation is deferred, wait for
MechLab or pause the reader and try again. Start the reader after C3i restarts.

## Support and feedback

Search [GitHub Issues](https://github.com/martaigne/C3i/issues) for known
problems and feature requests. To [open a new issue](https://github.com/martaigne/C3i/issues/new),
choose **Tools → About C3i → Report an Issue**. Include the version shown
there, your game resolution, steps to reproduce, what you expected and what
happened. Use fictional names to illustrate OCR errors.

Keep reports text-only. Omit pilot names and chat. Keep screenshots, logs and
evidence ZIPs private, including data-only exports.

## Save evidence locally

1. Use **Flag bad read…** when a field is wrong, choose its region and describe
   the expected text. During live play, return to foreground MWO within twenty
   seconds so the next normally permitted frame can supply the optional crop.
   A data-only flag is still useful. The action never captures the desktop.
2. Follow the current match, or open the desired saved match from **Recent
   matches…**. For a complete-match report, seek to its end.
3. Open **Tools… → Export beta evidence…**. It prepares the selected match only,
   through the displayed observation time. Review/deselect images, add expected
   corrections and optional game display settings, then acknowledge the review.
4. Choose **Save evidence ZIP…**. Keep the ZIP for your records. The packet
   ID identifies this export on your computer. Saving it does not open a
   GitHub issue.

The exporter does not upload, email or message anybody. There is no automatic
telemetry or report delivery. Keep the ZIP intact; its manifest contains hashes
for each selected file. Maximum uncompressed payload: 96 MiB. Data-only exports
are supported, and an existing packet is never overwritten.

Included: selected verified-MWO diagnostic PNGs, their crop geometry/OCR words,
scoped visible observations, related fingerprint-matched flags/notes and resource
samples. Pilot names and in-game chat can be visible. Notes are included as entered.
The current application's UI timing snapshot is labelled separately: it can
postdate the selected game observation and is not a game frame-time measurement.

Excluded from automatic collection: account credentials/API keys, game profiles,
raw game logs, installation paths, process IDs, machine names, rating caches,
other matches, research packet captures and unselected images. Image retention
is bounded; absence of a crop is reported rather than replaced by another window.

## Manage Diagnostics

The footer counts automatic images and manual flags for the current or last
reader session. These are historical counts. **Tools → Manage Diagnostics**
shows actual storage use across saved sessions, including automatic PNGs and
their JSON metadata. Pause the reader to save a quota from 1 to 65,536 MiB.
The default is 512 MiB. The next session applies the new quota in addition to
its 24-image and 96 MiB limits. If the next pair would exceed the available
space, automatic saves pause. This leaves match reading and manual flags available.

The cleanup preview shows the number of verified images and their combined
size with metadata. The default selection covers older stopped sessions.
Check **Include the latest stopped session** to include that session as well.
Review the confirmation before clearing. The manager keeps flag reports,
manual crops, structured match history and replays. No automatic deletion runs.

## Inspect an export

You can inspect a local export without starting the reader.

```powershell
.\C3i.exe --inspect-evidence 'C:\private\C3i-evidence-ID.zip'
```

The report defaults to C3i's private `evidence/inspection.json`. A developer can
provide `--report local-data/evidence-inspection.json`. Inspection checks schema,
inventory, hashes, decompression/file-count/size bounds, PNG dimensions, duplicate
paths and path traversal. It does not extract files, run anything from the ZIP,
query ratings or import observations into the live frontend.

A valid hash proves consistency with the included manifest, not sender identity
or capture authenticity. Treat submitted material as research evidence. Review
its images/notes before promoting manually transcribed cases to offline OCR
regression fixtures. Preserve the original ZIP and record its packet ID/hash.

## Remaining acceptance

This beta still needs real testing on different installations, resolutions and
display scaling. Instrumented offscreen native-window tests do not reproduce
Windows' visible Snap animation or establish game FPS. No publisher approval or
anti-cheat certification is implied. There is no memory reader, injection,
game-file modification, desktop fallback or gameplay-stream feed in this beta.
