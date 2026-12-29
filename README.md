<img align="right" src="docs/C3i-mark.png" width="80" height="80" alt="C3i">

# C3i for MechWarrior Online

Compare teams at drop prep, follow your lance during the fight, and review
your performance across a session. C3i runs alongside MWO on a landscape or
portrait monitor.

**Beta** · Windows x64 · English MWO client · Game build `1.4.344.0`

**[Download the Windows beta](https://github.com/martaigne/C3i/releases)** · [Beta usage terms](LICENSE.md) · [Report an issue](https://github.com/martaigne/C3i/issues)

Choose `C3iCompanion-win-x64-beta-Setup.exe` and `SHA256SUMS.txt` from the
same release. The installer is **unsigned**. [Check its checksum](#first-drop)
before opening it. GitHub's automatically generated source archives contain
the guides and artwork for this page. Use the installer to run C3i.

[First drop](#first-drop) · [Reading the board](#reading-the-board) · [Awards](#match-results-and-awards) · [Session review](#session-review) · [Feedback](#beta-feedback)

![C3i showing both teams, weight classes, pilot ratings, a Flea’s weapons and a selected pilot](docs/screenshots/match-board.png)

*The screenshots use fictional pilots, ratings and loadouts. During play,
C3i fills in the board as information appears in MWO.*

## First drop

> **This Windows beta is unsigned.** Windows may show “Unknown publisher”
> or a SmartScreen warning. Download the installer and `SHA256SUMS.txt` from
> the same [C3i GitHub release](https://github.com/martaigne/C3i/releases).
> **If the checksum is missing or doesn't match, don't run the installer.**

<details>
<summary>How to check the installer before opening it</summary>

Open PowerShell in the folder where you saved the installer and run

```powershell
(Get-FileHash -LiteralPath '.\C3iCompanion-win-x64-beta-Setup.exe' -Algorithm SHA256).Hash
```

Open `SHA256SUMS.txt` and compare the result with the line for
`C3iCompanion-win-x64-beta-Setup.exe`. All 64 characters should match,
ignoring uppercase and lowercase. A match confirms the file agrees with
the release checksum. It doesn't verify the publisher's identity.

</details>

1. After checking the download, run `C3iCompanion-win-x64-beta-Setup.exe`.
   If prompted, install the [.NET 10 Desktop Runtime for Windows x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
2. Open **Tools → Game Setup**. Select your MWO installation and its
   `Omicron.log`, then choose **Check and save setup**. If the log is
   missing, launch MWO once to create it.
3. In **Tools → My Pilot**, enter your exact pilot name, including spaces.
   This lets C3i associate your visible weapons with your roster row. You
   can leave it blank to keep that information in **Viewed ’Mech**.
4. Select **Start Reader** before you queue. It waits for the next map to
   load. Opening C3i alone leaves capture off.
5. After the match, open **Team Stats** in MWO and keep the game in focus
   for **at least 15 seconds**. Allow about 20 seconds for multi-drop
   events. Watch the confirmation count above the rosters.

The reader runs for up to two hours per session. Check the footer before
your next drop. The [beta guide](docs/BETA.md) covers setup, 8v8 events,
capture limits and troubleshooting. In beta.10 and later, choose **Tools →
Check for Updates → GitHub Releases** to find published betas. Review the
notes and install between matches, outside the queue.

## Reading the board

| On the board | What it tells you |
| --- | --- |
| **Team Composition** | The gauge shows weight classes and known tonnage. Switch to Alpha, Bravo or Charlie to inspect one lance. |
| **P90+** and **Avg MS** | A gold outline marks the 90th percentile or higher on The Jarl’s List. Published average match scores can include unranked pilots. Each average shows how many pilots contributed. |
| **Build Type** | **Est.** marks a chassis role from an optional reference. A confirmed build requires an identified weapon list. Hold a named spectator view for 8–10 seconds to help confirm it. |
| **Status** | TAB and visible notifications help track pilots. A disconnect and a destruction are separate events. |
| **Side panel** | Check lance health, your own or spectated weapons, and the selected target. A matching chassis alone cannot tie weapons to a pilot. |

Select a row for **Pilot Details**. Press **F2** to correct a misread name
for that match. **Compact** hides the side panel.

## Match results and awards

Team Stats supplies score, damage, kills, assists and enemy lance assignments.
If a disconnected pilot has missing stats, C3i keeps the confirmed rows
and evaluates each team’s awards independently.

![Compact results board with a gold percentile outline, three MVP colors and teal Punch-up markers](docs/screenshots/match-results.png)

**MVP 1, 2 and 3** use gold, silver and bronze backgrounds on each team.
The default weights are 50% match score, 30% damage, 15% kills and 5% assists.
C3i scales each stat against that team’s highest value. Use **Scoring** to
change the weights.

**Punch-up (PU)** goes to the best performance per ton on each team. In
the example, Pilot A09’s 35-ton Raven achieved **2.15×** the team’s rate.
Pilot B11 earned both MVP 3 and Punch-up. C3i waits for reliable weights
and skips this award when total deployment weight is unknown.

## Session review

Choose a friendly pilot in **Session Review**. Pilot A01 dealt 3,000 damage
over three confirmed matches, averaging **1,000 damage**. That includes the
zero-damage draw and excludes the two matches with missing readings.

![Five matches with a win, a loss, a draw, two unconfirmed results and per-match awards](docs/screenshots/session-review.png)

<details>
<summary>Compare performance by ’Mech, weight class, map or match type</summary>

The **Analytics** tab shows damage per ton, share of team damage and match
score. Each fraction shows how many matches supplied a usable value.

![Session analytics comparing average damage, damage per ton and match score for a Flea and a Timber Wolf](docs/screenshots/session-analytics.png)

</details>

Open **Recent Matches** to replay the board from saved observations.
Jump between event markers or drag the timeline to see what C3i knew
at that moment. C3i saves no gameplay video.

## Capture and privacy

C3i reads MWO’s normal log for match timing and uses optical character
recognition (OCR) on visible regions of the foreground MWO window.
It never falls back to desktop capture. It reads installed game files for
’Mech variants, tonnage and map names. No MWO login or API key is required.

By default, C3i sends observed pilot names to [The Jarl’s List](https://leaderboard.isengrim.org/)
for ratings. Turn this off under **Ratings → Automatic Jarl Lookup**.

Settings, match history and diagnostic images stay in `%LOCALAPPDATA%\C3i`.
Pause the reader and use **Tools → Manage Diagnostics** to set a storage limit or preview
old automatic images for cleanup. Flagged reads and match history are kept.

## Beta feedback

Use [GitHub Issues](https://github.com/martaigne/C3i/issues) for bug reports,
questions and feature requests. Search existing reports first. To
[open a new issue](https://github.com/martaigne/C3i/issues/new) from C3i,
choose **Tools → About C3i → Report an Issue**.

For bugs, include the C3i version, game resolution, steps to reproduce,
expected behavior and what happened. For a misread name, use a fictional
example that shows the same error.

**Keep reports text-only.** Leave out pilot names, chat, logs, screenshots
and evidence ZIPs. **Flag Bad Read** and **Tools → Export Beta Evidence**
save information locally. Neither action files an issue or uploads a report.

---

Developed by **Martaigne** as an independent MWO companion.
Built with .NET 10, WPF and Windows OCR.

[Beta guide](docs/BETA.md) · [Updates](docs/BETA.md#updates) · [Beta usage terms](LICENSE.md) · [Application notices](docs/BETA-NOTICES.txt) · [OCR notices](docs/OCR-NOTICES.txt)
