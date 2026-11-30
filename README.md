<p align="center">
  <img src="docs/banner.jpg" alt="DrumRitual: drum generator / drag the clips out" width="100%">
</p>

<h3 align="center">Pick a genre. Hit Generate. Your drums are done.</h3>

<p align="center">
  A free VST3 drum generator for Windows. Every press of GENERATE gives you a new drum loop:<br>
  drag the pattern you like into your project as audio or MIDI. Memphis, Phonk, Trap, Drill, Boom Bap and Lo-Fi.
</p>

<p align="center">
  <a href="https://github.com/BerTaDev/DrumRitual/releases/latest/download/DrumRitual-Setup.exe"><img src="docs/download-en.png" alt="Download DrumRitual for Windows" width="380"></a>
</p>

<p align="center">
  <a href="https://bertadev.com/drumritual"><b>Website</b></a> ·
  <a href="https://github.com/BerTaDev/DrumRitual/releases">All releases</a> ·
  <a href="README.tr.md">Türkçe</a>
</p>

<p align="center">
  <img src="docs/demo-en.gif" alt="DrumRitual demo: a genre is picked, GENERATE makes four patterns, one of them is dragged out" width="100%"><br>
  <sub>Hear the demo with its drums on <a href="https://bertadev.com/drumritual">the website</a>.</sub>
</p>

## How it works

1. Pick a genre and hit **GENERATE**.
2. Open the pattern you like; play with **Variation** or edit it by hand.
3. Grab the **WAV** or **MIDI** box and drag it into your project.

When you start a beat, the drums eat the most time: hunt for samples, place the kick, line up the hats, write a roll, hate it, start over. DrumRitual turns that into one button. You get four patterns at once, one main idea and its variations, playing at your project's tempo and in sync with it.

## Features

- **Six genres:** Memphis, Phonk, Trap, Drill, Boom Bap, Lo-Fi. Each has its own rules: where the snare lands, how the kick syncopates, hat rolls, cowbell melodies.
- **Different every time:** GENERATE renews both the pattern and the sounds. The sounds are synthesised inside the plugin; there is no sample pack.
- **Four patterns, chain mode:** every generation gives four patterns. With chain on they play 1, 2, 3, 4 in a row and export as one clip.
- **Variation and undo:** make a slightly different take with the same rules; switch back to the previous one with a click.
- **Drag and drop out:** each drum has a WAV (loop), MIDI and single-hit box. Separate WAV and MIDI boxes for the whole kit.
- **Your own drums:** drop a WAV, AIFF, FLAC or OGG file on a row; GENERATE leaves it alone.
- **Grid and piano roll:** a grid down to 1/64 and triplets, per-hit tuning (±12 semitones) and velocity.
- **Per-row control:** new pattern, new sound, mute, level.
- **Density, swing, dirt:** set how busy the pattern is, how it swings, and how much old-sampler grit it gets.
- **In sync with the project:** tempo comes from the project; while the project plays, the loop locks to its bars. Space plays and stops from inside the plugin.
- **5 languages:** Turkish, English, German, Spanish, French.

## Install

1. Download **[DrumRitual-Setup.exe](https://github.com/BerTaDev/DrumRitual/releases/latest/download/DrumRitual-Setup.exe)** from the latest release.
2. Close your DAW and run the installer. If Windows says *"Windows protected your PC"* (the installer isn't code-signed), click **More info → Run anyway**.
3. Press **Install**. The plugin goes into `C:\Program Files\Common Files\VST3\BerTaDEV`. No internet needed.
4. Open your DAW and rescan your plugins (FL Studio: *Options → Manage plugins → Find installed plugins*). DrumRitual shows up among the instruments, under BerTaDEV.

To update, download the newest installer and run it the same way.

## Supported DAWs

<p align="center"><img src="docs/daws-en.jpg" alt="Supported DAWs: FL Studio, Ableton Live, Cubase, Fender Studio Pro, REAPER, Bitwig Studio, Cakewalk, HyperION" width="100%"></p>

FL Studio, Ableton Live, Cubase, Fender Studio Pro, REAPER, Bitwig Studio, Cakewalk and HyperION. It works in other DAWs that load VST3 plugins too.

## Requirements

- Windows 10 or 11, 64-bit
- A DAW that supports VST3
- No internet needed

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/screens/en/01.jpg" alt="Main screen"><br><sub>Main screen</sub></td>
    <td width="50%"><img src="docs/screens/en/02.jpg" alt="Piano roll"><br><sub>Piano roll: tuning and velocity per hit</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screens/en/03.jpg" alt="Chain mode"><br><sub>Four patterns, chain mode</sub></td>
    <td><img src="docs/screens/en/04.jpg" alt="Your own drums"><br><sub>Your own drums on a row</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screens/en/05.jpg" alt="Trap"><br><sub>Trap</sub></td>
    <td><img src="docs/screens/en/06.jpg" alt="Setup"><br><sub>Setup</sub></td>
  </tr>
</table>

## Small print

A single drum's MIDI writes every hit on C5 (only the hits you tuned move), so it plays at the right pitch when you drop it on your own sample. How live MIDI out is routed to a target channel depends on the DAW. You are responsible for the rights to any samples you load; DrumRitual adds no rights to them.

## Credits

Built with [JUCE](https://juce.com). The DAW names and logos belong to their owners.

Found a bug or have an idea? [Open an issue](https://github.com/BerTaDev/DrumRitual/issues).

---

<p align="center">
  <a href="https://bertadev.com"><img src="docs/footer.png" alt="BerTaDEV" width="150"></a><br>
  <sub>DrumRitual is free. This repository holds the releases; the source code is not public.</sub>
</p>
