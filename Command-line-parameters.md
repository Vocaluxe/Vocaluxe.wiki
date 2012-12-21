The following command-line parameters may be passed to the game when starting it through a shortcut
or from the console:

### ConfigFile [Path\File]:

Use [Path\File] as configuration file instead of Config.xml in the main folder. The path to the file has to exist and needs to be an absolute path. If only a filename is specified, the file is assumed to be in the current directory.

Examples:<br>
`Vocaluxe.exe -ConfigFile MyConfig.xml`<br>
`Vocaluxe.exe -ConfigFile C:\Vocaluxe\Configs\MyConfig.xml`

### ScoreFile [Path\File]:

Use [File] as score database instead of HighscoreDB.sqlite in the application's main folder. The path to the file has to exist and needs to be an absolute path. If only a filename is specified, the file is assumed to be in the current directory.

Examples:<br>
`Vocaluxe.exe -ScoreFile MyHighscoreDB.sqlite`<br>
`Vocaluxe.exe -Scorefile C:\Vocaluxe\Highscores\MyHighscoreDB.sqlite`

### PlaylistFolder [Path]:

Use [Path] as playlist folder. The path needs to be an absolute path. Vocaluxe will load playlist from this path.

Example:<br>
`Vocaluxe.exe -PlaylistFolder D:\MyPlaylists`

### SongFolder [Path]:

Use [Path] as song folder. The path has to exist and needs to be an absolute path. Note that any song folders set in the config file will be ignored. This parameter may be used multiple times to use different song folders.

Examples:<br>
`Vocaluxe.exe -SongFolder D:\MySongCollection`<br>
`Vocaluxe.exe -SongFolder D:\MySongCollection -SongFolder E:\MoreSongs`
						  
### SongPath [Path]:

Deprecated, see SongFolder [Path]. This alias is provided for convenience.

### Complete example:
`Vocaluxe.exe -ConfigFile MyConfig.xml -ScoreFile C:\Vocaluxe\Highscores\MyHighscoreDB.sqlite -SongFolder D:\MySongCollection -PlaylistFolder D:\MyPlaylists`

[Back](https://github.com/Vocaluxe/Vocaluxe/wiki/Home)