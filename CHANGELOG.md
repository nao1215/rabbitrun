# Changelog

All notable changes to this project are documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Mutation testing runs gomagi instead of gremlins and mutates the game's rules whole on every pull request that changes Go code, not only the changed lines; the job no longer installs the Ebitengine headers or an X server, since the rules do not link Ebitengine.
- The end-to-end tests run on the latest atago release (v0.33.0 today) instead of a pinned v0.31.0.

## [0.3.2] - 2026-11-19

### Changed

- CI scans the repository with gosec and Trivy on every pull request (Trivy covers dependency vulnerabilities, committed secrets and misconfigurations, and also runs daily). Workflow actions are recorded in `.github/workflows/actions.lock`, which CI verifies against the pinned commits.
- Dependencies updated: `golang.org/x/image` 0.48.0, `golang.org/x/sync` 0.25.0, `golang.org/x/sys` 0.50.0 and `golang.org/x/text` 0.44.0. The Go minimum stays at 1.26.6.
- The end-to-end tests run on atago v0.26.3 (setup-atago v0.1.5), and govulncheck is v1.10.0. gitleaks skips Dependabot pull requests, whose read-only token cannot list the commits. A new push to a pull request cancels the run it supersedes.
- CI keeps the browser build's WebP pictures and the release snapshot's Go build cache between runs (saved from main only), so the Pages build no longer converts all 466 pictures on every pull request.
- The save data has property tests with rapid (20,000 inputs a night), and gremlins mutation testing covers the game's rules (`road/`, `internal/engine/`, `internal/save/`) weekly and on the lines a pull request changes (44.11% on the first full run). The release snapshot's Go cache is kept once per Go version and `go.sum` instead of once per commit, so it no longer pushes the other caches out. See doc/testing.md.

## [0.3.1] - 2026-11-09

### Changed
- spf13/pflag 1.1.0.

## [0.3.0] - 2026-10-28

### Added
- A browser version, published on GitHub Pages: a full-screen page for phones with a loading bar. It keeps the save in the browser's localStorage (a page without it plays on without saving), and its title has no EXIT, since closing the tab ends the game.
- Touch and mouse play. A drag is a stick that floats where the finger went down (left and right steer, up speeds up), a quick tap confirms, a double tap swings the hammer, and a tap on a menu item, a character's card or a gallery tile chooses it. Once the screen has been touched or clicked, a button in the top left corner goes back, pauses or resumes.
- The browser version's link shows the game's picture, title and description as a card on X, Slack and other sites.
- `?fps` on the browser version's address shows the ticks and frames a second and the longest update and draw of the last second in the bottom left corner, to tell whether a phone keeps up.

### Changed
- The browser version's pictures are smaller WebP copies decoded by the browser itself, so the download is about 39 MB instead of 238 MB and the screen no longer stalls while pictures come in.
- Ebitengine 2.10.5.

### Fixed
- The music no longer crackles in a browser when a frame is slow, as on a phone or while pictures come in on the character select.
- A slow swipe on a menu now moves one step. A finger held in a direction repeated like a held key, so a swipe on the character select ran on through the cards.

## [0.2.0] - 2026-10-05

### Added
- No-miss clear: running all sixteen courses of the regular or the extra side without a single miss earns that side's no-miss illustration of the character, shown by the ending in place of the usual picture with NO MISS! and listed in the gallery after that side's illustrations.

### Fixed
- A retry now puts back exactly the road that was on the screen ten rows before the miss. On the first course it came back one row short with other macarons, so some she had already taken were there again and others were gone, and on the courses after a bonus feast or a vault in the same stage the lines of macarons and the hammer had moved.
- A miss on the last walls of the last course no longer sends the retry further back than ten rows: it showed the end of the last course again with an extra row of walls that had never been there, and the open road to the ending started over.
- The gyal girl's hammer hall on course 15 of the regular side and course 4 of the extra side now has its hammer before the first hall of walls. The road came to the theme too late for the row the hammer lies on (a bonus feast first, a block in the rows before the theme), and the hall came without one.
- Pressing the hammer on the frame she slides into a wall no longer uses up a hammer: the miss stopped the road, the hammer was gone from the stock with nothing to show for it, and its cut-in played after the retry over walls that were still there.
- On a gamepad, pressing Start again on the pause menu now resumes the run whichever item is chosen; with RESET or TITLE chosen it threw the run away, since Start is also a confirm button.
- RETRY after a game over now opens the new run on the game over pose she was down in. It picked one at random, so she changed pose as the run began, and a pose shown only there stayed locked in the gallery.
- A course's illustration is now earned when she runs the course to its end. It was saved as soon as the course's last row came in at the top of the road, so a miss on the last rows of the course (a game over, or a retry back into it) still left it open in the gallery.
- A switch turned off on the command line (such as `--reset-save=false` or `--record-extra=false`) is no longer taken as asked for: `--reset-save=false --capture DIR` was refused as two jobs at once, and `--record-extra=false` without `--record-demo` was refused too.
- A save file the game cannot read is no longer lost: one it cannot make sense of (a stray character after the data) is kept as `save.json.broken` before the next save, and one it cannot open is left as it is. The game started on empty progress and its first save replaced the file for good.
- Holding up (the speed-up) into the miss, the game over or the pause menu no longer runs the choice up and down by key repeat: letting go left it anywhere, so after a miss with up held a press of Enter could GIVE UP the run. A held key now counts again once it has come up.
- A direction let go of and pressed again while the road waits (on the pause menu, during READY, after a miss) now starts her slide slow, as every new press does. It went on from the frames held before, so a little tap after the pause slid her at full speed.
- RETRY after a miss now gets her back up in her comeback pose as the road starts again. The crying of the miss still counted as showing, so the comeback was turned away and the READY pose came instead.
- The walls a hammer smashes now stand while its cut-in plays and then break row by row. They vanished as the hammer was swung and came back whole when the breaking began.
- Alt+Enter now only switches the window to fullscreen and back. Enter is also the confirm key and the press went on to the screen: on EXIT it closed the game, on RESET it threw the run away, and in play it swung a hammer.
- A crash on the last life now plays the game over jingle once. The crash and the game over each played it on the same frame, two at once and twice as loud.
- The gallery_cg screenshot of `--capture` on a fresh save now shows an illustration enlarged. The gallery opened on the first character, who had earned none in the scripted run, so it showed the grid.
- A sweet put in a dent in the wall on a course with a theme now has the dent open on the row after it too, as on the other courses, so she has two rows to dart in for it and out again. The dent was one row deep there and the next row walled it off, a notch that an extra life or a hammer (which go to the dents twice as often) could hardly be taken from without a miss. It is one cell more of road on most courses of every run; the rest of each road is the same, except on course 7 of the gyal girl's extra side, where a few of the blocks that follow the dent come in other places.
- The words that pop up over the road (FROM 2-1 after a retry, 1UP, STAGE 2, BONUS!) now wait with the road while the game is paused. Their time ran on behind the pause menu, so after a pause during READY the retry no longer told where it started.
- A sweet lying on the cell a retry puts her on is now hers at once, as a sweet that comes into her row where she stands. Nothing took it until she moved, so standing still let it go by and broke the streak of sweets.
- A sweet that has just gone by her row can still be taken while it is beside her body, until the next row is halfway down onto her, as a wall there still stops her from the side. It was let go of as soon as its row left hers, so sliding into a sweet drawn right beside her took nothing and broke the streak of sweets.
- The title and title_group screenshots of `--capture` now show the title even when the save has a secret character's arrival or the secret word still to tell. They showed the arrival instead.
- The candy jar courses now have their macaron in the middle of the patch of sweets after each neck. The patch is laid every other cell and its middle row never covered the middle, so a jar only ever held plain candy (the cute girl's courses 7 and 15 of the regular side and 5 and 12 of the extra side, and the gyal girl's course 2 of the regular side and 12 of the extra side; nothing else on those roads changes).
- The music now stops at a miss, as at a game over, and a retry starts it again once its READY is over. It played on under the jingle, the miss screen and READY, and was then cut off to start over from its beginning.
- Her beat bounce in a cheerful pose now stops while the music is paused or stopped. Behind the pause menu it went on to a beat no one could hear.

## [0.1.0] - 2026-10-04

### Added
- Rabbit Run: a portrait (720x900) road runner built with Ebitengine. A bunny hops up a road of gummy blocks; slide her left and right, pick up macarons and stay off the walls. A run is four stages of four courses, about three minutes.
- Course themes: every course has one of thirty-one themes (a winding narrow road, wide swings from side to side, slaloms, gates, pillars that step across the road, lanes, a checkerboard, a funnel and more). Each character runs roads of her own, the same every time, and a long straight run ends with a block to dodge.
- Macarons that add up to extra lives (every 100), some laid in lines along the way, and vaults with an extra life that only the hammer opens.
- Bonus courses: one course in each stage after the first is walled with blocks of every candy color, with a wider road, twice the sweets and a feast of macarons.
- The hammer: a squeaky toy hammer that smashes every wall on the screen, with a cut-in of the character.
- On the first stage of the regular side, a road that would let her stand still for more than half a screen puts one block in her way, with a step around it; the other courses are the roads they were.
- Holding up speeds the road up until a miss; the music follows the speed of the road.
- Misses on a wall from the front or the side; a retry uses a life and goes back ten rows on the same road, without the sweets already taken.
- Illustrations: each course cleared unlocks one and shows it behind the road; fifteen per character, fifteen more on the extra stages, and an ending picture for each.
- Extra stages, opened by typing `RABBITRUN` (in capitals) on the title screen: tighter, faster courses and another set of illustrations.
- Five characters whose full-body portraits react to the run (about twenty situations, several poses each). The fifth is a secret character, brought in on the title screen once the first four have cleared the game.
- Vivaldi's Four Seasons as drum and bass, one season per screen.
- Character select screen with a fanned hand of large cards, and a gallery of every portrait and illustration.
- Keyboard (arrows, WASD or the vi keys HJKL) and gamepad support.
- `--reset-save` to delete the save data and exit (the old one is kept as `save.json.bak`), `--debug` to unlock everything without touching the save data, and `--record-demo` to record a run played by itself (`--record-extra` records it on the extra stages).
- Command-line mistakes (an unknown option, a stray argument, two jobs such as `--bgm-wav` and `--reset-save` at once, a `--record-*` option without `--record-demo`, a stage outside 1 to 4, an unknown character, an empty directory) exit with status 2 before the game opens, with the error first and a pointer to `--help`. `--record-demo` checks for ffmpeg before opening a window, `--bgm-wav` stops with status 1 at the first file it cannot write, `--capture` and `--record-demo` never change the save data, and `--reset-save` says so when there is no save to reset.
- End-to-end tests of the built binary with [atago](https://github.com/nao1215/atago) (`make e2e`), run by CI on Linux, macOS and Windows.
- Release archives and Linux packages for Linux, macOS and Windows (amd64 and arm64), with a cosign-signed checksum file, an SBOM per archive, GitHub build provenance and the license texts of the linked Go modules under `THIRD_PARTY_LICENSES/`.
- A Homebrew cask in nao1215/tap (`brew install --cask nao1215/tap/rabbitrun`).
- Eight course themes built around one idea each that can be read well ahead, with their macarons, hammers and extra lives laid as part of the design (one of them a fork whose hard lane pays off), spread over every character's runs.
- Two more course themes: a side lane beside a safe one that gets harder and pays more the deeper she goes, with ways back out, and a lesson that shows three moves one at a time before stringing them into a phrase and mirroring it.
- Difficulty and fun scores for every course, measured on the road itself (narrow rows, sideways slides, rests, blocks to aim past, speed, help; sweets, items, rewards off the easy line, feasts, how much the road repeats), with tests that keep the runs harder from left to right on the character select screen, the extra side harder than the regular side course by course, every run harder stage by stage, every stage fun enough and no theme twice in a row.

### Changed
- The characters' courses were retuned to those scores: the cool girl's runs are now the easiest and the bunny girl's the hardest, and the checkerboards stay where they were.
- Every character's road runs at the same speed (only the extra stages are faster), so the controls feel the same whoever runs; the order of difficulty comes from the courses alone.
- The comb leaves out one tooth where its teeth change walls, and scattered blocks keep clear of a block of the two rows before, so neither asks for a dash of two cells on a fast road.

### Fixed
- `--debug` no longer writes the save data: a run with it saved the secret character as announced, so when the four regular characters later cleared for real the title never brought her in. Saves already marked that way by `--debug` show her arrival once she is earned.
- The bunny no longer drops back from a wall she slides into from the side: the road kept scrolling for the frame of the miss and could jump back a row.
- The checkerboard courses (the cool girl's, the gyaru's and the bunny girl's) leave out a block now and then, so there is a spot to stand still in instead of a step aside for every row of blocks, and each lays a hammer as its checker rows begin and an extra life halfway through.
- The cool girl, the one to start with, finds one more hammer on her road early in the first stage.
- Closing the window in the middle of a run (playing, paused or after a miss) records the stage reached and the time played, as quitting through the pause menu does; they were lost.
- A save that fails to write (a full disk, a folder without write permission) is tried again on the next frame and when the game exits, and the failure is logged once; the change was dropped, so the save stayed behind until something else changed.
- `--record-demo` exits with status 1 when ffmpeg fails or stops reading the frames, and `--capture` stops with status 1 at the first screenshot it cannot save; both were only logged, and the game exited 0 without the video or with screens missing.
- A second retry right after the first no longer brings back the macarons, hammers and extra lives already taken: it goes back further than the screen, and the rows built again as the road came on were not cleared of them.
