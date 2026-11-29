# Project Status — Gyasuke
## All My Translation Projects Overview 

**Last updated:** November 29, 2026  
**Gyasuke & Wakabayashy Workshop**

Hello everyone!

November has been a particularly busy month for my translation projects. Between new releases, improvements to older patches, technical breakthroughs and the feedback provided by our testers, there has been quite a lot of progress across several platforms.

Since I am working on multiple games at the same time, I wanted to put together a single overview of my projects, their current status, what has been accomplished, and what still needs to be done.

Some of these projects already have public patches, while others are still undergoing translation or technical testing. Please keep in mind that having a complete translated script does not necessarily mean that a game is fully tested or that every graphical element has been translated.

**Links:** [GitHub](https://github.com/gabalva98-hub) · [Workshop Discord](https://discord.gg/QNmzuBDRT4)

---

## Project overview

| Game | Platform | Language | Current status |
| :--- | :--- | :--- | :--- |
| Super Robot Wars K | Nintendo DS | English | 🟢 Public patch — v0.9.2; hotfix work ongoing |
| Super Robot Wars L | Nintendo DS | English | 🟢 Public patch — v0.9.0 |
| Super Robot Wars UX | Nintendo 3DS | EN / ES | 🟢 Public patch — ongoing review |
| Super Robot Wars BX | Nintendo 3DS | EN / ES | 🟡 Active development and playtesting |
| Labyrinth of Refrain: Coven of Dusk | PS Vita | English | 🟢 Public script port — graphical polish ongoing |
| Labyrinth of Galleria: The Moon Society | PS Vita | English | 🟢 Public script port — graphical polish ongoing |
| D+VINE [LUV] | Dreamcast | EN / ES | 🟢 Public beta — v0.7.0 |
| Super Hero Generation: Special Sound Edition | PS Vita | EN / ES | 🟢 Public beta — v0.7.1 |
| Lost Heroes 2: Premium Edition | Nintendo 3DS | EN / ES | 🟢 Public beta — v0.7.0 |
| Hero Senki: Project Olympus | SNES (within Lost Heroes 2) | EN / ES | 🟢 Optional translation; ongoing review |
| Lost Heroes | Nintendo 3DS | EN / ES | 🟡 Active development |
| Super Robo Gakuen | Nintendo DS | EN / ES | 🟡 Active translation |
| Super Robot Wars Alpha 2 (Retranslation) | PlayStation 2 | English | 🟡 Text translated; technical and graphical polish |


**EN** = English · **ES** = Latin American Spanish

- 🟢 **Public patch:** a downloadable version exists; it may still contain bugs or unfinished content.
- 🟡 **Active development:** translation, integration, testing or major fixes are still underway.
- 🔵 **Research:** early or experimental work, with no promised release date.

---

## 1. Super Robot Wars — Workshop projects

### Super Robot Wars K (Nintendo DS)

**Language:** English  
**Public release:** v0.9.2  
**Status:** Playtesting, graphical improvements and maintenance

K has received a considerable amount of attention recently. One of the most important fixes was the issue that caused Kira's portrait and name to appear incorrectly during certain support attacks involving Stargazer and King Gainer.

The move to native one-byte ASCII text and a variable-width font also allowed us to restore previously shortened dialogue and improve a large number of names and descriptions without unnecessarily increasing the size of the text data.

Other recent improvements include cleaner deployment menus, restored character spacing on the rename screen, more consistent terrain labels, better alignment throughout the interface, and revisions to battle dialogue and Spirit Command descriptions.

We have also started correcting certain graphical defects that were present even in the original Japanese game. An example is Solvrias Rex, where parts of an arm were incorrectly displayed over the chest. Further effects and activation graphics are being investigated.

The latest hotfix work is intended for v0.9.2F. I would like to continue improving the remaining graphical details rather than treating the project as finished simply because the game can be completed in English.

A special thanks to **FieryBlitz**, who recently joined as a tester. His attention to small graphical and interface details has already been very helpful. Thanks also to **Theoldnile, Maxcore, Rowlet3196, FeatheredFaye** and **Ziegfried**, who completed a full playthrough.

[Project repository and downloads](https://github.com/gabalva98-hub/Super-Robot-Wars-K-NDS-English-Translation---AI-Assisted)

### Super Robot Wars L (Nintendo DS)

**Language:** English  
**Public release:** v0.9.0  
**Status:** Playtesting and maintenance

L has benefited from many of the technical improvements developed for K, including native ASCII handling, a variable-width font, improved text layout and expanded names and descriptions.

Story and combat dialogue have received extensive review, and the latest release includes interface and unit-name improvements. The game has already been completed by one of our testers, although alternate routes and optional events still need more coverage.

Many thanks to **Harrier Du Bois** for completing a playthrough and testing combination attacks against the final boss, and to **Theoldnile** for additional feedback.

[Project repository and downloads](https://github.com/gabalva98-hub/-Super-Robot-Wars-L-Nds-English-Translation-AI-Assisted)

### Super Robot Wars UX (Nintendo 3DS)

**Languages:** English and Latin American Spanish  
**Status:** Public patch, editorial review and graphical improvements

UX is now at a stage where the focus is increasingly on finding remaining Japanese text, improving consistency and correcting smaller presentation issues. Story dialogue, battle dialogue, graphics and menus have all received substantial work. The shared system interface currently uses English.

There is also an ongoing contextual review of the battle dialogue in both languages, with particular attention to character personalities, terminology and the way each character speaks.

A full playthrough has been completed by **Marl**, and the patch has also been tested on real Nintendo 3DS hardware. Alternate routes, optional content and individual battle combinations still require further testing.

Remaining Japanese graphical indicators, clipped labels and other visual details are among the current priorities.

[Project repository and downloads](https://github.com/gabalva98-hub/Super-Robot-Wars-UX-3DS-English-Spanish-translation---AI-Assisted)

### Super Robot Wars BX (Nintendo 3DS)

**Languages:** English and Latin American Spanish  
**Status:** Active development, testing and DLC integration

BX is progressing steadily. **Jonan6923** and **Ziegfried** have been doing an excellent job testing the game and identifying issues that would otherwise be difficult to find without playing through it normally.

Recent work has focused on crashes, including issues involving Billbine and Ranvel, as well as battle dialogue, interface consistency and text that does not fit correctly inside its original dialogue boxes. Fixes have been made for specific reported crashes, but further testing is still important before considering them fully resolved across all situations.

Another major part of the current work is translating the DLC scenarios in both languages. The intention is to offer DLC translation as an optional part of the patcher. DLC-specific menus, remaining Japanese and dialogue wrapping are still being reviewed.

The goal is not just to provide translated text, but to make sure that players can actually enjoy the game without encountering avoidable crashes or broken events.

---

## 2. Personal translation and script-port projects

### Labyrinth of Refrain: Coven of Dusk (PS Vita)

**Language:** English  
**Status:** Public English script port; visual and technical polish

This project adapts the existing official English localization to the original Japanese PS Vita release, while keeping the Vita controls, interface conventions and gameplay differences intact.

Most of the work at this point involves improving presentation: font rendering, text spacing, dialogue pages, interface textures and other graphical details. Some textures still look blurrier than I would like, and the Pincer and Retreat formation graphics need further attention.

The aim is to make the experience feel as natural as possible on the Vita, rather than simply inserting text from another platform without considering the differences between the versions.

[Project repository and downloads](https://gitlab.com/gabalva98/labyrinth-of-refrain-ps-vita-official-english-script-port/-/tree/main)

### Labyrinth of Galleria: The Moon Society (PS Vita)

**Language:** English  
**Status:** Public English script port; ongoing polish

Like Refrain, this project brings the official English localization to the Japanese Vita version. The story, dungeon-related text, items, abilities and many other areas have been adapted.

One important improvement was allowing long dialogue to continue onto additional pages while avoiding repeated voice playback on those continuation pages. Font rendering, spacing and text layout have also received extensive work.

There are still some interface boxes, graphical elements and text resources that need additional review. Both Labyrinth projects will continue receiving improvements as issues are found.

[Project repository and downloads](https://github.com/gabalva98-hub/Labyrinth-of-Galleria-PS-Vita-Official-English-Script-Port)

### D+VINE [LUV] (Dreamcast)

**Languages:** English and Latin American Spanish  
**Public release:** v0.7.0  
**Status:** Experimental public beta

D+VINE [LUV] is one of my Dreamcast projects. The patch includes translated story dialogue, menus, items, equipment, magic and various graphics. Some graphics are shared in English between both language versions.

Recent work has concentrated on correcting word wrapping without breaking the game's original timing and script commands. Another area I want to improve is the opening sequence, particularly subtitle presentation.

There are still text-layout issues to investigate, so additional feedback from players is welcome.

[Project repository and downloads](https://github.com/gabalva98-hub/D-Vine-Luv-Dreamcast-English-and-Spanish-Translation---AI-Assisted)

### Super Hero Generation: Special Sound Edition (PS Vita)

**Languages:** English and Latin American Spanish  
**Public release:** v0.7.1  
**Status:** Public beta; graphical and linguistic review

The extracted story script and all 260 catalog biographies have been translated in both languages. Work has also covered the Hero Quests, unit and attack names, objectives, descriptions, menus and graphics.

The latest release includes further translated graphical labels and language-specific startup artwork. A standalone HTML patcher prepares the rePatch folder for the selected language using the player's own decrypted base-game files.

There are still graphical alignment issues, occasional untranslated text and text-spacing problems to address. The project has been tested on real PS Vita hardware, but the latest changes and all routes still need further gameplay verification.

[Project repository and downloads](https://github.com/gabalva98-hub/Super-Hero-Generation-Special-Sound-Edition-PS-Vita-English-Spanish-Translation-AI-Assisted)

### Lost Heroes 2: Premium Edition (Nintendo 3DS)

**Languages:** English and Latin American Spanish  
**Public release:** v0.7.0  
**Status:** Newly released public beta

This is one of the newer releases. The patch covers story dialogue, side missions, menus, skills, descriptions and a substantial number of graphical elements. Subtitles have also been added to some voiced content.

It comes with an offline patcher that allows players to choose their preferred language. The project is still undergoing review, particularly graphical text, map labels, interface layout and combat presentation.

The Premium Edition also includes Hero Senki: Project Olympus, which has received its own translation work as an optional part of the patch.

[Project repository and downloads](https://github.com/gabalva98-hub/Lost-Heroes-II-Premium-Edition-English-Spanish-Fan-Translation-AI-Assisted)

#### Hero Senki: Project Olympus (SNES)

**Languages:** English and Latin American Spanish  
**Status:** Optional patch within Lost Heroes 2: Premium Edition

Hero Senki required a different approach because it is a SNES game included within the Premium Edition. The work covers story dialogue, menus, fonts, descriptions and graphical buttons.

Recent improvements have focused on missing conversations, small-font readability and ensuring that dialogue and descriptions fit within their windows. The intention is to keep the translation functional in the original environment provided by Lost Heroes 2.

### Lost Heroes (Nintendo 3DS)

**Languages:** English and Latin American Spanish, with particular attention to the Spanish version  
**Status:** Active development

After working on Lost Heroes 2, I also started working on the first game for Nintendo 3DS. Some of the knowledge and tools developed for the sequel can be adapted here, although its story and game-specific resources require separate work.

The current focus is translation, menu and graphical adjustments, combat and reserve-action screens, and consistent character, enemy and attack terminology. I am also working on the game's music options and checking that names follow their established franchise terminology.

### Super Robo Gakuen (Nintendo DS)

**Languages:** English and Latin American Spanish  
**Status:** Active translation; experimental builds

Super Robo Gakuen is another project currently in development. The story and event dialogues are being translated in both languages, with contextual editorial review carried out alongside the translation itself.

There is still work to do on the game's native text system, dialogue layout and graphical interface. The intention is to eventually provide a single patcher with language selection, similar to UX and the other bilingual projects.

---

## 3. PlayStation 2 and experimental projects

### Super Robot Wars Alpha 2 (PlayStation 2)

**Language:** English  
**Status:** Advanced text work; graphical and technical improvements

The main text translation is in place, but Alpha 2 still requires attention to graphics, fonts and some of the limitations of its original text renderer.

Recent work has focused on chapter titles, terrain and map labels, default squad names, dialogue choices, battle text, and preventing long mecha names from breaking the squad interface. I am also reviewing punctuation compatibility throughout the story and battle scripts.

---

## 4. Testing and future updates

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

## 5. Thanks and closing words

I would like to thank **Wakabayashy**, my partner in the Workshop, and everyone who has been helping with testing, reporting bugs, checking terminology, or simply following the projects and providing feedback.

A particularly big thank you to the testers who have been willing to play through entire games and report even the smallest details. A lot of the improvements in these projects would not have been possible without their help.

All of my patches are intended to be free, unofficial, non-commercial fan projects. They are not affiliated with the original developers or publishers. No game copies are provided, and nobody is authorized to sell these patches or place them behind a paywall.

There is still plenty of work to do, but I hope these projects make it possible for more people to enjoy games that were never officially released in their language or on their preferred platform.

Thank you for your continued support!

**— Gyasuke **  
**Gyasuke & Wakabayashy Workshop**
