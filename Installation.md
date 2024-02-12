## 💻 Prerequisites
Before installing please check if your computer (desktop, notebook etc.) fullfill [minimum requirements](https://github.com/Vocaluxe/Vocaluxe/wiki/Prerequisites).

## ⚙️ How to install Vocaluxe on Windows PC

1. ⬇️ Download Vocaluxe from <a href="https://www.vocaluxe.org/#download" target="_blank">GitHub (linked on Vocaluxe Homepage)</a>.
2. 📦 Unrar the compressed file
3. 📋 Copy the **Vocaluxe v0.4.1 folder** into `C:\Program Files` directory or `C:\Program Files (x86)` if you have a Windows 64x version
4. 📂 Enter into the folder and find the `Vocaluxe.exe` file. Click right on it and `Send to > Desktop` or `add to taskbar`
5. 🎵 Create a new subfolder called "Songs" in Vocaluxe Folder and add your [songs](https://www.vocaluxe.org/#songs) (TXT files and MP3 files) into the song folder.
6. 📂 Make sure that the path of the song folder is mentioned properly in the `configuration file` called `config.xml`.<br>Open the XML-File and look out for: <br>`<!--SongFolder: SongFolder1, SongFolder2, SongFolder3, ...-->` <br> `<SongFolder1>C:\Program Files (x86)\Vocaluxe\Songs\</SongFolder1>`<br> Of course you can add more custom song folder path outside Vocaluxe folder like <br> `<SongFolder2>C:\My Files\Open Music Games\Songs\</SongFolder2>`
6. ⬇️ Download and install [Microsoft Visual C++ Redistributable 2010](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2010-vc-100-sp1-no-longer-supported) (x64 if you're unsure)
7. ⬇️ Download and install [Microsoft DirectX End-User Runtime](https://www.microsoft.com/en-gb/download/details.aspx?id=35)
8. 🚀 You can now play launching the game from the icon on your desktop.
9. 🎉 Have fun!


## ℹ️ Hints
* We provide portable versions of Vocaluxe for every release. There is no installer yet. We plan to have a good installer wizard or automatic update routine in future to make everything easier.
* As starter we recommend you to play the latest official release (stable) v0.4.1 from March 3th 2020 (nightly build contains latest features but is not completely tested).
* If you play the nightly build you need to install [Microsoft Visual C++ Redistributable 2015-2022](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#visual-studio-2015-2017-2019-and-2022).
* Do you have questions about adding or finding songs? Look here [FAQ about songs](https://www.open-music-games.org/help/frequently-asked-questions#songs)
* We recommend having a shared song folder outside the games folder cause every game of open music games organization use the same song files and you might wanna change games sometimes.

### ⬅️ [Go back](https://github.com/Vocaluxe/Vocaluxe/wiki/Home)