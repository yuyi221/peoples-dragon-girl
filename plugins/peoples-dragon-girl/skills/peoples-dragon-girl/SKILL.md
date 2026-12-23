---
name: peoples-dragon-girl
description: Check and configure the Standard Edition of The People's Dragon Girl (人民的龙娘普通版) on Windows. Check the desktop pet and diagnose missing wallpaper, preview fading, animation volume, tray controls and farewell timing.
---

# 人民的龙娘 · 星庭助手

Answer in the user's language. This is a local diagnostic companion for the public Windows launcher, version 1.2.0. Installing this skill alone adds no overlay. It does not require any credentials.

## Inspect the selected installation

For usage questions, respond from the guidance below. For an inspection, use the user's specified local extraction folder containing the bilingual EXE and the 程序 directory. Ask for the folder if it is unknown. Do not scan other project folders. If the Windows package is absent, explain that the user needs the Standard Windows x64 ZIP from the author's peoples-dragon-girl GitHub release.

On Windows, run `scripts/Inspect.ps1` relative to this skill with Windows PowerShell 5.1. Pass the selected folder as a literal argument to `-Folder`. Do not execute scripts or binaries from the inspected folder. Never bypass execution policy. If blocked, give manual checks. No administration is required.

Report the edition, mismatched or missing files, .NET 8 Desktop x64 availability, OpenAI.Codex desktop availability and relevant settings. Hashes refer to version 1.2.0. A different version may explain mismatches. Treat unknown fields as inconclusive. Never post logs or environment values to a service. Do not change files, handle passwords, launch applications or alter system settings.

## Personalize the wallpaper

Right-click the silver-haired tray icon to change intensity, sidebar width, trim and automatic fading. Suggest 36 or 52 for lighter portraits and 68 or 82 for stronger ones. Double-click to pause and resume. Use a light chat theme. Both portraits fade out during right-pane file, folder or image previews. Close the preview before troubleshooting a missing portrait.

Opening and farewell INI settings are independent. Explain Enabled and Fullscreen as 0 or 1, and Volume as 0 to 100. Offer exact settings for the user's requested look or sound. The script only reports settings and never modifies them.

## Session behavior

The bilingual launcher starts the animations and overlay. Opening the desktop app from another shortcut skips them. Fully quit existing ChatGPT instances from the system tray before switching editions. The ending waits about 1.65 seconds after the last ChatGPT process exits. Minimizing to the tray leaves it running. Click the animation or press Esc, Space or Enter to skip it.

## Desktop pet

The Windows launcher includes DragonPet.exe and the dragon girl's final sprite sheet. The Codex companion only inspects these files. Explain the Pet result. Enabled controls automatic launch, and Scale is 50, 75 or 100 percent. The user can click to jump, drag to reposition, and right-click to wave, pause, resize or disable Show on launch. A standalone pet can be opened from the 桌宠 folder. To avoid two pets, disable automatic launch and select Quit pet if a native ChatGPT companion is already visible. Never change account settings.