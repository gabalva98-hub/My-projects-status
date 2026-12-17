# Project Status — Gyasuke
## All My Translation Projects Overview 

**English** · [Español](README_ES.md)

**Last updated:** December 16, 2026  
**Gyasuke & Wakabayashy Workshop**

Hello everyone!

Super Robot Wars K 0.9.3 is available in English and Latin American Spanish. The bilingual edition of Super Robot Wars L is still in testing. I've also updated UX, BX and Lost Heroes 2, and Lost Heroes 1 v0.7.0 has now been publicly released. Supa Robo Gakuen is complete and awaiting closed beta.

Since I am working on multiple games at the same time, I wanted to put together a single overview of my projects, their current status, what has been accomplished, and what still needs to be done.

Some of these projects already have public patches, while others are still undergoing translation or technical testing. Please keep in mind that having a complete translated script does not necessarily mean that a game is fully tested or that every graphical element has been translated.

**Links:** [GitHub](https://github.com/gabalva98-hub) · [Workshop Discord](https://discord.gg/QNmzuBDRT4)

---

**IMPORTANT — Browser compatibility:** The HTML patchers may not work correctly in some browsers, such as **Brave**. To avoid patching issues, the latest version of **Microsoft Edge or Google Chrome** is strongly recommended.

## Project overview

| Game | Platform | Language | Current status |
| :--- | :--- | :--- | :--- |
| [Super Robot Wars K](https://github.com/gabalva98-hub/Super-Robot-Wars-K-NDS-English-Spanish-Translation---AI-Assisted) | Nintendo DS | EN / ES | :green_circle: Public patch — v0.9.3 |
| [Super Robot Wars L](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted) | Nintendo DS | EN / ES | :green_circle: English v0.9.0 available · EN / ES build P55 in testing |
| [Super Robot Wars UX](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted) | Nintendo 3DS | EN / ES | :green_circle: Public patch — v0.9.0; review ongoing |
| [Super Robot Wars BX](https://github.com/gabalva98-hub/Super-Robot-Wars-BX-3DS-English-Spanish-Translation-AI-Assisted) | Nintendo 3DS | EN / ES | :green_circle: Public patch — v0.9.0-DLC4 |
| Supa Robo Gakuen | Nintendo DS | EN / ES | :yellow_circle: Complete — awaiting closed beta |
| [Labyrinth of Refrain: Coven of Dusk](https://github.com/gabalva98-hub/Labyrinth-of-Refrain-PS-Vita-Official-English-Script-Port) | PS Vita | English | :green_circle: Public script port — R24 |
| [Labyrinth of Galleria: The Moon Society](https://github.com/gabalva98-hub/Labyrinth-of-Galleria-PS-Vita-Official-English-Script-Port) | PS Vita | English | :green_circle: Public script port — V71 |
| [D+VINE [LUV]](https://github.com/gabalva98-hub/D-Vine-Luv-Dreamcast-English-and-Spanish-Translation---AI-Assisted) | Dreamcast | EN / ES | :green_circle: Public beta — v0.7.0 |
| [Super Hero Generation: Special Sound Edition](https://github.com/gabalva98-hub/Super-Hero-Generation-Special-Sound-Edition-PS-Vita-English-Spanish-Translation-AI-Assisted) | PS Vita | EN / ES | :green_circle: Public beta — v0.7.1 |
| [Lost Heroes 2: Premium Edition](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted) | Nintendo 3DS | EN / ES | :green_circle: Public beta — v0.7.1-D14 |
| [Hero Senki: Project Olympus](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted) | SNES (within Lost Heroes 2) | EN / ES | :green_circle: Included bonus translation; experimental |
| [Lost Heroes](https://github.com/gabalva98-hub/Lost-Heroes-3DS-English-Spanish-Translation) | Nintendo 3DS | EN / ES | :green_circle: Public patch — [v0.7.0](https://github.com/gabalva98-hub/Lost-Heroes-3DS-English-Spanish-Translation/releases/tag/v0.7.0) |
| [Shounen Sunday & Shounen Magazine - White Comic](https://github.com/gabalva98-hub/Shounen-Sunday-Shounen-Magazine-White-Comic-English-Spanish-Fan-Translation-AI-) | Nintendo DS | EN / ES | :green_circle: Public patch — v0.7.1 |
| SD Gundam G Generation DS | Nintendo DS | EN / ES | :yellow_circle: Editorial review and playtesting |
| SD Gundam G Generation Cross Drive | Nintendo DS | EN / ES | :yellow_circle: Translation in progress |


**EN** = English · **ES** = Latin American Spanish

- :green_circle: **Public patch:** a downloadable version exists; it may still contain bugs or unfinished content.
- :yellow_circle: **Active development:** translation, integration, testing or major fixes are still underway.
- :blue_circle: **Research:** early or experimental work, with no promised release date.

---

## 1. Workshop projects

### Super Robot Wars K (Nintendo DS)

**Languages:** English and Latin American Spanish  
**Public release:** [v0.9.3](https://github.com/gabalva98-hub/Super-Robot-Wars-K-NDS-English-Spanish-Translation---AI-Assisted/releases/tag/0.9.3) · [Project repository](https://github.com/gabalva98-hub/Super-Robot-Wars-K-NDS-English-Spanish-Translation---AI-Assisted)  
**Status:** Playtesting, graphical improvements and maintenance

Version 0.9.3 includes the complete story and battle dialogue in both languages. Menus and commands remain in English. You can choose the patcher language separately from the game translation.

Two experimental options are available in either language. You can import custom battle music from MP3, WAV or a prepared KBGM ZIP. You can also hold A to speed up battle animations without changing the music speed. Both options are off by default.

The move to native one-byte ASCII text and a variable-width font also allowed us to restore previously shortened dialogue and improve a large number of names and descriptions without unnecessarily increasing the size of the text data.

Other recent improvements include cleaner deployment menus, restored character spacing on the rename screen, more consistent terrain labels, better alignment throughout the interface, and revisions to battle dialogue and Spirit Command descriptions.

We have also started correcting certain graphical defects that were present even in the original Japanese game. An example is Solvrias Rex, where parts of an arm were incorrectly displayed over the chest. Further effects and activation graphics are being investigated.

The patch also fixes the incorrect appearance of Kira's portrait and name during certain support attacks involving Stargazer and King Gainer.

A special thanks to **FieryBlitz**, who recently joined as a tester. His attention to small graphical and interface details has already been very helpful. Thanks also to **Theoldnile, Maxcore, Rowlet3196, FeatheredFaye** and **Ziegfried**, who completed a full playthrough.

### Super Robot Wars L (Nintendo DS)

**Public release:** v0.9.0 in English · [Project repository](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted)  
**In testing:** P55 in English and Latin American Spanish

The development build includes story and battle dialogue in both languages, with English menus. It also supports optional custom battle music. These changes are still in testing and have no public release number yet.

L has benefited from many of the technical improvements developed for K, including native ASCII handling, a variable-width font, improved text layout and expanded names and descriptions.

Story and combat dialogue have received extensive review, and the latest release includes interface and unit-name improvements. The game has already been completed by one of our testers, although alternate routes and optional events still need more coverage.

Many thanks to **Harrier Du Bois** for completing a playthrough and testing combination attacks against the final boss, and to **Theoldnile** for additional feedback.

### Super Robot Wars UX (Nintendo 3DS)

**Languages:** English and Latin American Spanish  
**Public release:** [v0.9.0](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted/releases/tag/0.9.0) · [Project repository](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted)  
**Status:** Public patch under review

You can now replace any of 31 songs by selecting individual BCSTM files or a ZIP. The patcher updates the sound archive from your own copy of UX and keeps the original music for every track you skip. The repository includes a conversion guide and a list of filenames.

The optional DLC tool handles different mission orders and checks the files inside the decrypted CIA. Both game languages use English menus, DLC catalog entries and mission objectives.

**Marl** completed an earlier playthrough. The current build passed full CIA reconstruction tests in both languages. Music playback and DLC gameplay still need testing on hardware.

### Super Robot Wars BX (Nintendo 3DS)

**Languages:** English and Latin American Spanish  
**Public release:** [v0.9.0-DLC4](https://github.com/gabalva98-hub/Super-Robot-Wars-BX-3DS-English-Spanish-Translation-AI-Assisted/releases/tag/0.9.0-DLC4) · [Project repository](https://github.com/gabalva98-hub/Super-Robot-Wars-BX-3DS-English-Spanish-Translation-AI-Assisted)  
**Status:** Public patch with optional custom music and experimental DLC translation

**Ziegfried** completed the game on a New Nintendo 3DS and reached the normal ending. **Jonan6923** has been testing the alternate routes with the secret ending as the goal.

The latest patcher checks the internal files of decrypted DLC packages and fixes the Spanish battle dialogue patch that prevented some users from rebuilding the game.

### Supa Robo Gakuen (Nintendo DS)

**Languages:** English and Latin American Spanish  
**Status:** Complete — awaiting closed beta

The translation is complete in both languages. Closed beta testing has yet to begin. Once it starts, testers will check dialogue in context, interface layout and graphics during regular play.

---

## 2. Personal translation and script-port projects

### Labyrinth of Refrain: Coven of Dusk (PS Vita)

**Language:** English  
**Public release:** [R24](https://github.com/gabalva98-hub/Labyrinth-of-Refrain-PS-Vita-Official-English-Script-Port/releases/tag/R24) · [Project repository](https://github.com/gabalva98-hub/Labyrinth-of-Refrain-PS-Vita-Official-English-Script-Port)  
**Status:** Public English script port; visual and technical polish

This project adapts the existing official English localization to the original Japanese PS Vita release, while keeping the Vita controls, interface conventions and gameplay differences intact.

Most of the work at this point involves improving presentation: font rendering, text spacing, dialogue pages, interface textures and other graphical details. Recent builds address Japanese portrait action labels, blurry textures and the Pincer and Retreat formation graphics. Patcher performance has also received attention. These changes still need further verification on real hardware.

The aim is to make the experience feel as natural as possible on the Vita, rather than simply inserting text from another platform without considering the differences between the versions.

### Labyrinth of Galleria: The Moon Society (PS Vita)

**Language:** English  
**Public release:** V71 · [Project repository](https://github.com/gabalva98-hub/Labyrinth-of-Galleria-PS-Vita-Official-English-Script-Port)  
**Status:** Public English script port; ongoing polish

Like Refrain, this project brings the official English localization to the Japanese Vita version. The story, dungeon-related text, items, abilities and many other areas have been adapted.

One important improvement was allowing long dialogue to continue onto additional pages while avoiding repeated voice playback on those continuation pages. Font rendering, spacing and text layout have also received extensive work.

There are still some interface boxes, graphical elements and text resources that need additional review. Both Labyrinth projects will continue receiving improvements as issues are found.

### D+VINE [LUV] (Dreamcast)

**Languages:** English and Latin American Spanish  
**Public release:** v0.7.0 · [Project repository](https://github.com/gabalva98-hub/D-Vine-Luv-Dreamcast-English-and-Spanish-Translation---AI-Assisted)  
**Status:** Experimental public beta

D+VINE [LUV] is one of my Dreamcast projects. The patch includes translated story dialogue, menus, items, equipment, magic and various graphics. Some graphics are shared in English between both language versions.

Recent work has concentrated on correcting word wrapping without breaking the game's original timing and script commands. Another area I want to improve is the opening sequence, particularly subtitle presentation.

There are still text-layout issues to investigate, so additional feedback from players is welcome.

### Super Hero Generation: Special Sound Edition (PS Vita)

**Languages:** English and Latin American Spanish  
**Public release:** [v0.7.1](https://github.com/gabalva98-hub/Super-Hero-Generation-Special-Sound-Edition-PS-Vita-English-Spanish-Translation-AI-Assisted/releases/tag/0.7.1) · [Project repository](https://github.com/gabalva98-hub/Super-Hero-Generation-Special-Sound-Edition-PS-Vita-English-Spanish-Translation-AI-Assisted)  
**Status:** Public beta; graphical and linguistic review

The extracted story script and all 260 catalog biographies have been translated in both languages. Work has also covered the Hero Quests, unit and attack names, objectives, descriptions, menus and graphics.

The latest release includes further translated graphical labels and language-specific startup artwork. A standalone HTML patcher prepares the rePatch folder for the selected language using the player's own decrypted base-game files.

There are still graphical alignment issues, occasional untranslated text and text-spacing problems to address, including map graphics and text that does not fit within its allotted space. The project has been tested on real PS Vita hardware, but the latest changes and all routes still need further gameplay verification.

### Lost Heroes 2: Premium Edition (Nintendo 3DS)

**Languages:** English and Latin American Spanish  
**Public release:** [v0.7.1-D14](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted/releases/tag/0.7.1-D14) · [Project repository](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted)  
**Status:** Public beta; ongoing review

The D14 patcher adds a separate DLC option. You can choose English or Spanish for the DLC independently of the base game. Both languages passed reconstruction tests with two decrypted DLC copies. In-game DLC testing is still pending.

The patch covers story dialogue, side missions, menus, skills, descriptions and a substantial number of graphical elements. Subtitles have also been added to some voiced content.

It comes with an offline patcher that allows players to choose their preferred language. The project is still undergoing review, particularly graphical text, map labels, interface layout and combat presentation.

The Premium Edition also includes Hero Senki: Project Olympus, which has received its own translation work as an included experimental translation in both patcher modes. Version 0.7.1 has been tested successfully in Azahar and on real Nintendo 3DS hardware, although a reported graphical issue requires further investigation.

#### Hero Senki: Project Olympus (SNES)

[Lost Heroes 2 repository](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted)

**Languages:** English and Latin American Spanish  
**Status:** Included experimental translation within Lost Heroes 2: Premium Edition

Hero Senki required a different approach because it is a SNES game included within the Premium Edition. The work covers story dialogue, menus, fonts, descriptions and graphical buttons.

Recent improvements have focused on missing conversations, small-font readability, dialogue and description layout, and translation of the title-screen logo. The title screen and entry from Lost Heroes 2 have been tested successfully in Azahar. The intention is to keep the translation functional in the original environment provided by Lost Heroes 2.

### Lost Heroes (Nintendo 3DS)

**Languages:** English and Latin American Spanish  
**Public release:** [v0.7.0](https://github.com/gabalva98-hub/Lost-Heroes-3DS-English-Spanish-Translation/releases/tag/v0.7.0) · [Project repository](https://github.com/gabalva98-hub/Lost-Heroes-3DS-English-Spanish-Translation)  
**Status:** Initial public patch (V67-F3); maintenance and gameplay review ongoing

Lost Heroes 1 is now publicly available in English and Latin American Spanish through a single offline HTML patcher. It supports the original game and Lost Heroes Bonus Edition (recommended), with optional custom music (P02). Vocal music has played successfully in testing; the combat and reserve-action screens, graphics and terminology remain under review.

**Downloads:** [Patcher EN/ES](https://github.com/gabalva98-hub/Lost-Heroes-3DS-English-Spanish-Translation/releases/download/v0.7.0/Lost_Heroes_0.7.0_Patcher_EN_ES.zip) · [Installation documentation EN/ES](https://github.com/gabalva98-hub/Lost-Heroes-3DS-English-Spanish-Translation/releases/download/v0.7.0/Lost_Heroes_0.7.0_Documentation.zip). Supply your own original Japanese game files and music; neither is distributed with the patch.


### Shounen Sunday & Shounen Magazine - White Comic (Nintendo DS)

**Languages:** English and Latin American Spanish  
**Public release:** [v0.7.1](https://github.com/gabalva98-hub/Shounen-Sunday-Shounen-Magazine-White-Comic-English-Spanish-Fan-Translation-AI-/releases/tag/0.7.1) · [Project repository](https://github.com/gabalva98-hub/Shounen-Sunday-Shounen-Magazine-White-Comic-English-Spanish-Fan-Translation-AI-)  
**Status:** Public patch; ongoing quality review

White Comic is a large crossover and has taken Gakuen's place in my active translation workflow. The text translation stage is complete in both languages, using a continuously updated glossary to keep terminology consistent across the many series represented in the game.

The public patch includes translated interface graphics, revised fonts, battle dialogue layout, and a localized Nintendo DS banner. The 0.7.1 maintenance update improves five glyphs in three font sizes. Binary checks passed; visual confirmation in the affected emulator and wider gameplay review remain pending.

The original game was designed for stylus input. The patch adds D-pad running, R + D-pad walking, and A for available interactions and dialogue advancement. The original stylus controls remain available and take priority; combat and menus remain primarily touch-based. Both language builds reached the title screen in melonDS 1.1.


### SD Gundam G Generation DS (Nintendo DS)

**Languages:** English and Latin American Spanish  
**Status:** Editorial review and playtesting — no public patch yet

The English and Spanish translations are nearing release. I'm reviewing story and battle dialogue in context, including who is speaking and whether the wording fits the scene. The latest combat review led to 26 corrections across both languages.

The patcher also supports custom music. The latest test build supports 32 kHz stereo audio and adjusts the output size to fit the tracks you select.

### SD Gundam G Generation Cross Drive (Nintendo DS)

**Languages:** English and Latin American Spanish  
**Status:** Translation in progress — no public patch yet

I've integrated 4,323 lines of story dialogue in each language. That includes 1,835 longer lines that previously exceeded the space available in the original game.

I tested the new page breaks in an early conversation between Amuro and Char in melonDS. Narration, lists and dialogue choices still need separate checks because the game handles them differently.

---

## 3. Testing and future updates

My main priority going forward is to improve the quality and stability of the projects that are already available while continuing work on the games that are still in development.

For the released patches, the next steps include:

- Correcting crashes and other reproducible gameplay issues.
- Finding untranslated text and graphical assets.
- Improving dialogue wrapping, font rendering and interface alignment.
- Reviewing character voices, terminology and translation consistency.
- Testing alternate routes, optional events, DLC and different hardware configurations.
- Continuing to improve the patchers and their installation instructions.

If you find an issue in any of my projects, please include the game, patch version, selected language, chapter or affected screen, and the steps required to reproduce it. Screenshots, short videos and relevant save files are particularly helpful. Please do not send original game dumps.

Most of these projects use AI-assisted translation and technical workflows, followed by editing, contextual review and playtesting. The Labyrinth projects are adaptations of existing official English localizations. I want to be clear that neither translated coverage nor automated validation replaces actual gameplay testing.

## 4. Thanks and closing words

I would like to thank **Wakabayashy**, my partner in the Workshop, and everyone who has been helping with testing, reporting bugs, checking terminology, or simply following the projects and providing feedback.

A particularly big thank you to the testers who have been willing to play through entire games and report even the smallest details. A lot of the improvements in these projects would not have been possible without their help.

All of my patches are intended to be free, unofficial, non-commercial fan projects. They are not affiliated with the original developers or publishers. No game copies are provided, and nobody is authorized to sell these patches or place them behind a paywall.

There is still plenty of work to do, but I hope these projects make it possible for more people to enjoy games that were never officially released in their language or on their preferred platform.

Thank you for your continued support!

**— Gyasuke **  
**Gyasuke & Wakabayashy Workshop**
