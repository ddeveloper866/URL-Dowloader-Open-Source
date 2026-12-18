# URL-Dowloader-Open-Source
software designed for downloading your favorite videos—your cherished moments and the funniest clips from across the internet—without any restrictions.
URL Downloader — Desktop Version 1.0 (Windows and macOS Intel)
Download audio and video from a URL in MP3, MP4, or WAV format. Runs directly on your computer—no installation required.
Open Source. This project is open source (MIT license; see `LICENSE`) and is intended solely for educational or personal home use. It was designed entirely by artificial intelligence and reviewed by a human.
The interface includes a language selector (PT/EN) at the top (Portuguese is the default; your selection is saved). There is also an "About" tab containing this notice in both languages, a PayPal QR code for voluntary contributions to `ddeveloper866`, and a technical support email address (`ddeveloper866@gmail.com`).
How to use (Windows)
Double-click `URLDownloader-1.0-Windows.exe`.
The program window will open immediately—it is a native window that runs without a console or a web browser. To exit the program, simply close the window.
(The window utilizes the Microsoft Edge WebView2 Runtime, which is included by default in Windows 11 and in Windows 10 installations that have Edge installed. If it is missing, the program will display a notification explaining how to install it, rather than simply opening a blank window.)
How to use (macOS Intel)
Double-click the `URL downloader` application (found inside the .dmg file).
(A Terminal window will also open—this acts as the program's server. Do not close it while using the application; to exit the program, close the Terminal window.)
Your web browser will open automatically to the program's interface. First use: the app is not signed, so macOS will block it from
opening ("cannot verify that the app is free from
malware"). To authorize it: right-click the file and
select Open (then confirm by clicking Open again), or go to
System Settings → Privacy & Security and click
Open Anyway next to the warning. Once authorized,
it will open normally with a double-click.
Subsequent use is the same as on Windows, starting from step 3 below.
Paste the URL of the video, playlist, or album and click Analyze.
Single video: displays the title, channel, duration, and thumbnail.
YouTube / YouTube Music playlist: shows the tracklist
with titles and durations. You can download everything at once using the
Download All button, or download individual tracks using the
Download button next to each one (see step 5).
Spotify album, track, or playlist: displays the tracks along with their cover art
and a notice that Spotify does not allow direct downloads (due to DRM) —
the app locates each track on YouTube and downloads it from there.
Instagram, Facebook, X, and OK.ru: public videos from these
platforms can also be downloaded (no login required). Instagram and X can be
unstable without a login — some Reels/posts may fail; the app will
automatically retry. Long videos from OK.ru may only be available
within the size limit at a low resolution (e.g., 108p). Choose the format:
MP3 — 320, 192, or 128 kbps, with the video thumbnail embedded as the file's cover art.
MP4 — displays all quality options actually available for the video
(144p, 240p, 360p, 480p, 720p, 1080p, 1440p, 2160p/4K, where
applicable), as well as "Best quality" and "Smallest size" options,
with estimated file sizes provided whenever the source site
supplies this information. Facebook videos available only in SD
can be downloaded as usual. These files also include the video
thumbnail embedded as cover art.
WAV — lossless audio (uncompressed). Since the WAV format does
not support embedded cover art (it is rejected by yt-dlp), these
files are downloaded without the image—a detail noted in the
format selector.
Click "Download" and monitor the progress bar—for batch
downloads, it will display "Track X of Y." Once complete, the
filename appears alongside a prominent "Save file" button.
Tapping this button downloads the file directly to your device's
Downloads folder with the correct filename (in the Windows
version of the app, the program copies the file to the user's
Downloads folder, and the interface confirms this). "Save" always
means "download"—it does not mean "share." For batch
downloads, each file has its own "Save <name>" button, which
functions in the same way.
Once finished, an "Also download as:" option appears, providing
buttons for the other two formats (e.g., if you downloaded a WAV
file, you will see options for MP4 and MP3). This allows you to
download the same link—or the same tracks from a batch—in a
different format without needing to paste the URL or re-analyze
the content. Playlists and albums (download all or track by track): with the tracklist
open, select the format and use one of two methods:
Download all: the large button changes to "Download all (N tracks)" and
downloads the entire list in the chosen format, displaying the progress
for each individual track as well as the overall progress ("Track X of N").
The "Cancel" button stops the queue; the track currently being
downloaded is interrupted, while those already downloaded remain
saved, each with its own "Save" button.
If the list contains more than 80 tracks, the app downloads them in
batches of 80, one after another, until finished—the limit of 80
tracks per batch still applies.
Track by track: each track has its own "Download" button.
The track displays its own progress and includes a "Cancel"
button (which does not affect any other tracks); once the download
is complete, a "Save" button appears for that specific track.
