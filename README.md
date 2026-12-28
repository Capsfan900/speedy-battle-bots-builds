# Noon Goes Dark — Windows test builds

Playable Windows preview builds of vibegame1 and Gravitational Contention (before: Speedy Battle Bots), for friends and playtesters.
Download page: https://capsfan900.github.io/speedy-battle-bots-builds/
This repository hosts the download page and Windows builds. The source code of the games is private and is not here.

## vibegame1

Download the .zip, extract all of it, and run `vibegame1.exe`.

## Gravitational Contention

Download the .zip, extract all of it, and run `GravitationalContention.exe`.

Windows may say "Windows protected your PC", because these free previews are not code-signed.
Click **More info**, then **Run anyway**.

**Everyone playing together online must use the same build.**

Each release lists SHA-256 checksums for its files.

**About the "Source code (zip / tar.gz)" links on each release:** GitHub adds them to every release
automatically. For this repository they are archives of the download page files. The game's
source code is private and is not published anywhere.

## Update one build

1. In `index.html`, find the game’s `<!-- Build: … -->` comment and edit only through its closing `</section>`.
2. Replace the date, ZIP link, size and SHA-256 with the new build’s values. Check the executable name.
3. Open `index.html` in a browser and check the link, instructions and expandable checksum.
