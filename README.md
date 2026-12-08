# LyricsChatbox

A small Windows app that follows Apple Music or Spotify Desktop playback, finds synchronized lyrics, and sends the current line to the VRChat OSC Chatbox. Built with C# / .NET 10 / WPF. No accounts, telemetry, player credentials or backend.

If you use LyricsChatbox and would like to support its development, you can [leave a tip on Ko-fi](https://ko-fi.com/teyocesu).

## v1.0.1

About → Community & contact now has a Ko-fi link for anyone who wants to support LyricsChatbox.

## v1.0.0

Home, Display, Settings and About are redesigned with a new logo and visual system. Decorations add a Recent view and more symbols. Report issue opens a short guide that copies a ready-to-paste report; diagnostics are included only if you choose. Settings → VRChat OSC shows where output goes and how that address was chosen, and **Send test** sends one test message under the normal output rules. Native Chatbox Protection (experimental, off by default) can hold automatic output while you type in VRChat's own Chatbox.

Floating stays temporarily unavailable with saved preferences kept. Manual Chatbox messaging and Quick Messages are removed; manual lyrics matching remains. Existing settings and profiles carry over.

## v0.7.0

Display now groups profile, composition, lyric context, presentation and preview controls. Custom composition offers insertable token buttons. Status messages appear when the composition uses `{message}`; Lyric Context stays visible and explains when the composition cannot use it.

The Decorations menu provides searchable symbols, text art, kaomoji, dividers, frames, hearts, music and status snippets for Custom composition and Rotating Messages. Save favorites or add your own items locally. The picker previews whether an insertion fits the editor and current Chatbox limit.

Profiles can rotate up to 16 messages sequentially through `{message}` at a chosen interval. Rotation pauses while automatic output is unavailable and resumes without catching up on missed messages. Existing single status messages migrate without starting rotation.

About now contains version, author links, update controls, diagnostics, data-folder access and third-party notices. The status bar shows Output On/Off separately from a temporary pause. Spotify Desktop support has been verified with the Microsoft Store version on Windows.

If you return to v0.6.2, back up `%LocalAppData%\LyricsChatbox` first, or avoid editing and saving profiles in v0.6.2 before returning to v0.7.0. The older version can discard rotating-message settings when it saves a profile.

## v0.6.0

This update adds Spotify Desktop support alongside Apple Music, with an Apple Music / Spotify / Automatic source selector. New installations default to Automatic, which follows whichever supported player is playing and stays undecided when both play; an explicitly saved choice is always kept. Spotify Desktop support has been verified with the Microsoft Store version on Windows.

Output can now be paused for 5, 15 or 30 minutes, until the next track, or until resumed, independently from turning output off. Window size, position and open section restore more reliably, and playback transitions, pauses, resumes and reconnections are handled more robustly.

Existing settings, profiles, saved lyrics, manual matches and corrections carry over when updating.

## v0.5.4

This maintenance update keeps local data cleaner and fixes a few small inconsistencies.

- Old LyricsChatbox installer downloads are cleaned up automatically.
- Expired lyric cache files no longer accumulate unnecessarily.
- Resetting song-specific corrections, manual lyric choices or ignored-lyrics preferences no longer leaves unused local files behind.
- LyricsChatbox reports its current version consistently when contacting supported online services.

## v0.5.3

This update reduces unnecessary interface work while LyricsChatbox is running. Apple Music status handling, Windows sleep and resume, VRChat automatic discovery and volume adjustments now avoid repeated work when nothing has changed.

Restoring LyricsChatbox from the tray or by launching it again preserves whether the window was normal or maximized.

## v0.5.2

This update makes Adaptive lyric context respond more intelligently to the available VRChat message space. Recovery options appear only when useful, Apple Music connection states are clearer, and empty Chatbox previews now show when there is nothing to send.

Long tracks display hours correctly. Update notes are converted to readable plain text inside LyricsChatbox. Lyric Context help is attached to the context selector, Compact/Floating has its own explanation, and duplicate recovery actions have been removed.

## v0.5.1

This maintenance update improves recording identification, VRChat retry behavior, saved manual lyric choices and song timing preferences. Imported LRC files remain prioritized, and old error messages clear after a successful operation. Existing v0.5.0 data migrates automatically.

## v0.5.0

The WPF interface now has a larger Now Playing area, saved profile cards, lyric context controls and a secondary Lyrics Details panel.

**Settings → Appearance** changes the whole interface immediately. Choose Rose (default), Purple, Blue, Cyan, Green, Orange, Red or a custom `#RRGGBB` color, with a Windows color picker available. Very dark accents derive readable control colors. Midnight (default), Pure Dark, Graphite and Tinted control the dark surfaces. **Tint Now Playing from album artwork**, off by default, adds a subtle tint using only the current Windows media artwork. It keeps the global accent, samples on artwork changes and discards old-track results.

**Profiles** save display layout/template, custom status, lyric context, Compact/Floating and Custom/Status alignment. Select a profile on Home or manage profiles in Display: create, rename, duplicate and delete user profiles. Presentation edits save automatically. Lyrics, Minimal, Music Info and Custom are editable starter profiles protected from deletion. Existing settings migrate to an equivalent profile or **My display**. Appearance, timing, manual typing/live edit and OSC settings stay global.

**Playback controls** use the selected player's session for pause/resume and previous/next. Shuffle and repeat remain disabled when Windows does not expose them. The volume slider supports clicking its track, dragging and keyboard input, and changes only the selected player's unambiguous audio session. The song progress bar is read-only: the tested Apple Music version ignores Windows seek commands.

Home has no page scrolling. Narrower windows show one section at a time through a section selector, and sections scroll on their own while the current song, lyric and playback controls stay in view.

**Lyric context** offers Current only, Current + next, Previous + current + next and Adaptive. The profile defines the base content and context only adds nearby lyrics: the current line is mandatory, then previous + current + next, current + next, previous + current, or current only — whichever fits first without removing fixed profile content such as song title and artist. Custom templates support context through their `{lyrics}` line; templates without one (including Status / Time) say so instead of offering modes that do nothing. With a previous line present, `›` marks the current one. Instrumental gaps do not send future lyrics alone. All output retains the 144-unit, nine-line, whole-grapheme limits and the two-unit compact reserve.

**Lyrics Details** shows source, cache/match state, Apple Music/candidate durations, global/saved/effective offsets, manual association and ignore state. Recovery offers retry, alternatives and LRC import when relevant. **Ignore lyrics for this recording** saves an exact-recording decision and pauses all lyric sources for it, including imported LRC. Imports and cache are kept. **Resume lyrics for this recording** reverses the decision without affecting another version of the song.

**Settings → VRChat OSC** can discover local VRChat through OSCQuery. New/default-localhost configurations enable this convenience; migrated custom/LAN destinations remain manual. It validates the advertised Chatbox endpoint and falls back to your saved manual destination when discovery fails. Advanced destination → Apply explicitly selects manual mode. Discovery never proves message delivery, and the app does not advertise a server.

**About → Updates → Check now** shows stable-release notes. An available official installer can be downloaded explicitly; the app checks its SHA256, then offers a separate **Open verified installer…** action that checks the file again. Failed, cancelled or mismatched downloads never launch. Skip this version suppresses automatic notifications only; Check now still reveals the release. Automatic checks remain off by default. The app and installer are currently unsigned; see the [Windows signing investigation](docs/WINDOWS-SIGNING.md) for requirements, costs and CI options.

## Existing daily-use features

v0.4 adds a per-user Inno Setup installer alongside the portable ZIP, with a Start Menu shortcut and optional desktop shortcut. No administrator rights are required. Uninstall preserves settings, imported lyrics, cache and corrections.

**Settings → Application behavior** controls Start with Windows, Start minimized, Minimize to system tray and Close window to system tray. All four default **off**, including migration from v0.3. Tray Open, Output and Exit act on the same application; its Compact/Floating item shows the saved preference and stays disabled while Floating is unavailable. Launching a second copy restores the first. Start minimized uses the taskbar unless Minimize to tray is also enabled. Startup points to the current executable; enable it again after moving a portable copy. The installer never enables background preferences.

**About → Updates → Check now** checks the project's latest stable GitHub release. Checks at startup default **off**. Downloads and installer launch each require a deliberate action. Failed checks do not interrupt playback.

The offset slider shows the effective value. Adjustments are temporary until **Save for this song** or **Use globally** is selected. Song values override the global value for the exact title/artist/album/duration identity, within ±5 seconds. **Use globally** clears the current song override; **Reset song** restores the global preference. Positive values delay lyrics; no audio analysis is performed.

When automatic matching fails, **Choose another match…** searches up to five candidates, showing recording metadata instead of lyrics. An explicit choice is saved only after verifying timed lyrics. Imported local LRC remains first and blocks remote selection until its file is deliberately removed, followed by validated cache/saved association, then normal strict matching. Missing or changed saved candidates fall back safely. **Forget manual match** removes the association.

Home displays the Windows media thumbnail from the selected player, with no separate artwork service or disk history. **About → Support and maintenance** copies or exports current playback/provider/output state and up to 100 recent status events. No lyric bodies, drafts, custom messages or credentials are included; review metadata before sharing. Nothing is uploaded automatically.

Windows CI restores using the repository's SDK/lock files, builds Release and runs offline tests on pushes and pull requests. To build the installer after publishing, run `scripts/Build-Installer.ps1 -Compiler <path-to-ISCC.exe>` with Inno Setup installed. Build artifacts live under the selected version's directory in `artifacts`.

## Run

Download the installer or Windows x64 ZIP from [GitHub Releases](https://github.com/Teyocesu/LyricsChatbox/releases). Run the installer, or extract the ZIP and launch `win-x64/LyricsChatbox.exe`. Both are self-contained and do not require a separate .NET installation. Windows 10 version 2004 or newer is required; development validation uses Windows 11.

1. Open Apple Music for Windows or Spotify Desktop (Microsoft Store version tested) and play a song.
2. In VRChat, enable **OSC** from the Action Menu. Make your own Chatbox visible to check output. Stop other apps that send Chatbox messages to avoid competing output.
3. Open LyricsChatbox and enable **Output** in the status bar. The first launch starts with sending off; this setting is remembered. **Lyrics Only** is the default, with no forced song title or prefix.

The **Settings → VRChat OSC → Advanced destination** section contains the manual OSC destination. Default: `127.0.0.1:9000`. **Apply** accepts an IP address (IPv4/IPv6) or `localhost`, and a port from 1 to 65535, and selects manual mode. UDP has no delivery acknowledgement; “sent” does not prove that VRChat displayed a message. No inbound server is needed.

## Synchronization and lyrics

The app explicitly selects the chosen player's Windows media session. Windows position anchors remain authoritative; interpolation only bridges short gaps and stops when observations become stale. Pause, seek, restart and track changes are re-evaluated automatically. Results from an old track are discarded.

Lyrics are resolved in this order: an imported local LRC for the recording, a valid local cache, [LRCLIB direct lookup and conservative search](https://lrclib.net/docs), then NetEase as a best-effort fallback. Track title, artist, album and duration are sent over HTTPS to LRCLIB. If no usable confident result is available, title and artist are sent to NetEase; returned metadata must pass the same strict title/artist/version/duration checks. Plain lyrics are never treated as synchronized. Incompatible or ambiguous recordings fail closed; unavailable lyrics and instrumental tracks are normal states. The app respects provider cooldowns and retries temporary failures without blocking playback monitoring.

**Settings → Import local LRC…** associates a UTF-8 `.lrc` file with the currently detected recording. Common minute/second timestamps, fractional seconds, repeated timestamp tags and LRC offset metadata are supported. The app clears its current line after a 10-second hold or an explicit blank LRC line. This can end an unusually long sung line early.

The **Lyric offset** control is optional and ranges from −5 to +5 seconds in 0.1-second steps. Positive means *later*: +1.0 s delays the displayed lyrics by one second. The playback clock automatically corrects its own anchors; it does not analyze audio or automatically repair inaccurate timestamps supplied by a lyrics file.

## Display

The **Display** page offers **Lyrics Only**, **Song + Lyrics**, **Status / Time** and **Custom** presets. Custom templates support `{lyrics}`, `{title}`, `{artist}`, `{album}`, `{time}`, `{message}`, `{elapsed}` and `{duration}`. The clock uses local 24-hour time; playback times use minutes and seconds (hours when needed). `{message}` uses the active profile message, or a rotating message when enabled. Missing fields and unknown tokens are omitted; text inserted through a token is never interpreted as another template. Templates and messages accept up to 512 characters.

To write your own messages, use VRChat's Chatbox. **Settings → Native Chatbox Protection (Experimental)**, off by default, can hold automatic output while that Chatbox is open. It reads local VRChat diagnostic events, is unofficial and best-effort, and a VRChat update can stop it working.

**Floating Chatbox** is temporarily unavailable following a rendering change in the current VRChat client. Each profile's saved preference is preserved, and the Display setting remains visible but disabled. While unavailable, automatic output uses normal Chatbox formatting with up to 144 visible UTF-16 units. Live Preview shows the intended visible text and its budget; it cannot guarantee delivery or VRChat's bubble appearance. Empty clears remain empty, and truncation preserves whole Unicode grapheme clusters.

## Message formatting and Decorations

Custom/Status messages have **Left**, **Center** and **Right** choices. Center and Right insert ordinary spaces over an approximate 24–48-column block. VRChat's font and wrapping can render this differently; OSC does not provide an exact alignment or rich-text styling command. The layout preview uses a monospaced font to make the transmitted spaces visible, not to promise the same font in VRChat.

**Decorations menu** inserts the selected item at the current caret or replaces the selection in Custom composition or a rotating message. Search, Favorites, Recent and My items help find reusable snippets; **Only show items that fit** filters out items that would exceed editor space or truncate the current output. Custom templates can still contain the eight display tokens. Intentional indentation and internal blank lines are preserved; ordinary Lyrics Only / Song + Lyrics formatting stays unchanged. Spaces count toward the 144-unit payload limit. The final formatter preserves complete graphemes and at most nine explicit lines; the manual counter marks trimmed content. Whitespace-only messages still clear the Chatbox.

## Secondary lyrics source

A primary hit, local LRC, cache hit or instrumental result never calls the fallback. LRCLIB keeps its direct lookup, broad search and optional album-narrowed search at the 20-result cap. It has a five-second total deadline; NetEase has a separate six-second total deadline, including pacing and at most three candidate lyric downloads. The UI displays “Searching another source…” during fallback. Transient errors retry later, independent provider cooldowns respect Retry-After, and old-track progress/results are discarded.

The NetEase adapter uses community-documented HTTPS REST endpoints, with no login, cookies, shared secret, encrypted endpoint emulation or HTML scraping. It is **not an official supported developer integration**. It can stop working, be blocked by region or change without notice. Public endpoint access does not establish a lyric redistribution license; no permission or service guarantee is asserted. Full current service-terms review remains unverified because the official terms page was blocked by browser site-safety during this evaluation. No provider lyric bodies are shipped in this repository or release archive. Local LRC remains available.

Fallback availability depends on the external service and network. The app keeps strict metadata checks and may report unavailable or ambiguous lyrics instead of guessing; local LRC import remains available.

## Desktop layout

**Home** shows the current song, synchronized lyric, source and playback controls, plus the Chatbox preview, profiles, Lyric Context, lyrics details and lyrics tools. **Display** provides profiles, composition, contextual lyric controls, presentation and preview. **Settings** contains configurable behavior, lyrics and network controls; **About** contains updates, support and notices. The status bar output switch stays visible, and the final formatted preview stays on Home, Display and Settings. The preview labels floating mode and omits its control suffix; it is not a replica of VRChat's renderer. The dark native WPF theme uses Windows fonts/icons and adds no UI framework dependency.

## Local data and privacy

Settings, profiles and their rotating messages, decoration favorites and My items, exact-recording ignore decisions, imported lyrics and a simple successful-lookup cache live in `%LocalAppData%\LyricsChatbox`. Quick messages saved by earlier versions stay in `quick-messages.json`, unused. **About → Open data folder** opens that directory. Imported files use a hash of recording metadata; choose them through the app instead of guessing filenames. Cache entries expire after 30 days and retain their source. Existing v0.2 cache entries are read as LRCLIB; existing preferences migrate unchanged. Broken cache/settings files are ignored; writes are atomic where supported by the filesystem. Normal listening does not persist lyric history or diagnostics. Uninstall preserves this local data.

**Retry lyrics** checks local files/cache again and repeats lookup if needed. It cannot bypass either source's rate limit. A successful cached recording is reused during normal replay.

## Limitations and validation

- Apple Music's observed Windows timeline uses whole seconds. Subsecond precision is limited by the source; a lyrics file can also have imperfect timing.
- This Apple Music version puts `artist — album` in its artist field and leaves the album field empty. LyricsChatbox handles an unambiguous occurrence of that format and preserves raw observations internally.
- Recording matching is intentionally cautious. Different feature credits or missing version information can result in no match. Local LRC import is the explicit fallback.
- Only the newest line is kept when output is faster than the 1.05-second send interval. Text is limited to 144 UTF-16 units without splitting Unicode grapheme clusters, with at most nine explicit lines. VRChat's own word wrapping can further limit display.
- Disabling stops new output immediately. An already displayed VRChat message is owned by the client and may remain until cleared or expired.
- VRChat process restarts reset output deduplication for the current line. Arbitrary remote receiver restarts cannot be detected through UDP.
- No system-audio capture, automatic transcription/alignment or player UI scraping. Only Apple Music and Spotify Desktop are supported music sources.

For troubleshooting, verify that VRChat OSC is enabled and that no other application is competing for the Chatbox destination.

## Build and test

Install the .NET 10 SDK (the repository pins the 10.0.400 feature band) on Windows:

```powershell
dotnet restore LyricsChatbox.slnx
dotnet build LyricsChatbox.slnx -c Release --no-restore
dotnet test tests/LyricsChatbox.Tests -c Release --no-build
dotnet run --project src/LyricsChatbox
.\scripts\Publish.ps1
```

The publish script produces `artifacts/v<version>/win-x64`, a ZIP and SHA256 file, including documentation and third-party license texts. The regression suite covers timeline boundaries, offsets/gaps, pause/resume/seeks, stale lookup epochs, conservative matching, provider failures/cancellation/rate limiting, local persistence corruption and migration, composer tokens, diagnostics, artwork, corrections, matching recovery, themes, profiles, context, ignored recordings, OSC route status and Send test, Native Chatbox Protection, OSCQuery boundaries and verified downloads. Normal tests do not access Apple Music, live lyrics providers or VRChat.

For explicit physical diagnostics:

```powershell
dotnet run --project spikes/AppleMusicPlaybackSpike -- 60
dotnet run --project src/LyricsChatbox -- --osc-test
dotnet run --project src/LyricsChatbox -- --osc-burst
```

The playback spike reads metadata/timing/events and compares the production clock to Windows. Its optional `--exercise` flag changes playback through public GSMTC controls; on the tested Apple Music version, seek calls reported success without actually seeking. Use native player controls for real seek validation.

OSC diagnostics send synthetic visible messages to localhost port 9000. The full sequence tests ASCII/Japanese/emoji/long text, then a coalesced A/B/C burst and clear; the short sequence tests only the burst and clear. Only these canned diagnostic sends are recorded in `%LocalAppData%\LyricsChatbox\osc-test.json` for checking what was emitted.

No MagicChatBox implementation was copied. The fixed OSC message encoder is independently implemented from the [OSC message format](https://opensoundcontrol.stanford.edu/spec-1_0.html) and [VRChat's Chatbox contract](https://docs.vrchat.com/docs/osc-as-input-controller).
