Notes on the project:

Useful links and references:
[discord.py documentation](https://discordpy.readthedocs.io/en/stable/index.html)
[yt-dlp (current youtube downloader)](https://github.com/yt-dlp/yt-dlp)
[PEP 8 Style guide](https://peps.python.org/pep-0008/)

2023-04-30 Version 1.0.0

Common Error Messages:
 - Nonetype on async functions -> functions that are async need to return something, since they are blocking (to my knowledge)
 - ffmpeg not found -> ffmpeg can be added to repl packages in the repl.nix file with `pkgs.ffmpeg` ([source](https://replit.com/talk/ask/Installing-FFmpeg/28721))
 - asyncio loop already running -> pretty sure replit error can be solved with `import nest_asyncio` and `nest_asyncio.apply()` [source](https://replit.com/talk/ask/Fixed-with-nest-asyncio-packagehttp/146186/562792)

2024-01-20 
Pytest mocking https://www.youtube.com/watch?v=ClAdw7ZJf5E This video was helpful in understanding where to mock and how to mock the return value

