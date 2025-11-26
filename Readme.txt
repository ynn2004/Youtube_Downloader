Plan 8 milestones
Î/** Project setup & environment (virtualenv, repo, requirements).
    Create a clean project folder, a Python virtual environment,
    install yt-dlp, and create the basic repo scaffold.
    *Create a Python virtual environment and activate it
        python3 -m venv .venv
        source .venv/bin/activate
    * install yt-dlp:
        pip install -r yt-dlp
/**Basic CLI downloader (single video).

Improve options (quality, output template, progress).

Playlist & batch downloads, error handling, retries.

Audio extraction & conversion to MP3.

Packaging code into modules and tests.

Optional GUI (Tkinter) or web UI (Flask/FastAPI).

Extras: scheduling, concurrency, logging, distribution.