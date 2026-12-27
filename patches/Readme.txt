BS NINTENDO HP 5-31 - ENGLISH TRANSLATION v1.0
==============================================

A fan patch that puts the whole 5/31 issue (1998) of BS Nintendo HP, a
magazine for the Satellaview (Super Famicom), into American English.


WHAT YOU NEED
-------------
1. The original Japanese magazine (a .bs file).
2. Your own BS-X BIOS (Satellaview). Magazines cannot start without it.
3. An emulator that supports the Satellaview, such as Mesen.

This patch is ONLY for the magazine. It does not contain, change or
translate the BIOS. Neither the BIOS nor the magazine is included.


HOW TO PATCH
------------
Apply "BS Nintendo HP 5-31 (English) v1.0.bps" to the original magazine
with Floating IPS (flips), beat or Rom Patcher JS. Do not apply it to the
BIOS. Keep the .bs extension on the patched file.


HOW TO READ IT
--------------
1. Put your BIOS where your emulator looks for it. In RetroArch that is the
   "system" folder, with the name BS-X.bin.
2. Open the patched .bs file. The BIOS starts first.
3. In the BIOS, choose Load Stored Data and then "Nintendo HP 5/31".
Do not load save states made with the Japanese magazine or a test version.

D-pad: move the hand and scroll    A: open a link    B: go back
X (hold): show the controls        Y: quit


FILE DATA
---------
Before (original Japanese)
  Name:   BS Nintendo HP - 5-31 Gou (Japan) (Magazine).bs
  Size:   1,048,576 bytes, no copier header
  CRC32:  A95AF89E
  MD5:    32f1be6835618cc5f787cff8a517e6e6
  SHA-1:  18245217bee4cbbe5889420ff4735b935de660b1

After (English)
  Name:   BS Nintendo HP - 5-31 (English).bs
  Size:   1,048,576 bytes
  CRC32:  99539EE4
  MD5:    9cad2b0a6a367329d359ae03b906ab04
  SHA-1:  60bbe20fe0b02cdda42b4cd7f2b56353e70f8e7d

Patch format: BPS


KNOWN LIMITS
------------
- Words inside the game screenshots, and in the Heisei Shin Onigashima
  picture, are still Japanese.
- Tested in emulators only (Mesen and the Mesen-S core of RetroArch), with
  a BIOS that was already translated into English. Not tested on a real
  console.
- No Japanese speaker has checked the translation.


CREDITS
-------
Ivan Ferrel: idea, direction and playtesting.
Made with the help of AI (Claude, by Anthropic): translation, hacking and
tools.

https://github.com/IvanFerrel/satellaview-magazines-english


LEGAL NOTICE
------------
This is an unofficial fan project, free and non-commercial. It has no
relation with Nintendo or St.GIGA. All names and trademarks belong to their
owners. You need your own copy of the magazine and of the BIOS. Please do
not sell this patch, and do not share files that are already patched.
It comes with no guarantee. Use it at your own risk, on a copy.
