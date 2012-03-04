The following command-line parameters may be passed to the game when starting it through a shortcut
or from the console:

Durch die folgenden Kommandozeilen-Parameter kann das Spiel beim Starten via Verknüpfung oder aus der Konsole beeinflusst werden.

### ConfigFile [Pfad\Datei]:

Benutzt [Pfad\Datei] als Konfigurations-Datei anstelle der Config.xml aus dem Hauptordber. Der Pfad muss existieren und muss ein absoluter Pfad sein. Wenn nur ein Dateiname angegeben ist wird die Datei im aktuellen Verzeichnis gesucht.

Beispiele:<br>
`Vocaluxe.exe -ConfigFile MyConfig.xml`<br>
`Vocaluxe.exe -ConfigFile C:\Vocaluxe\Configs\MyConfig.xml`

### ScoreFile [Pfad\Datei]:

Benutzt [Pfad\Datei] als Highscore-Datenbank anstelle von HighscoreDB.sqlite im Programmverzeichnis. Der Pfad muss existieren und muss ein absoluter Pfad sein. Wenn nur ein Dateiname angegeben ist wird die Datei im aktuellen Verzeichnis gesucht.

Beispiele:<br>
`Vocaluxe.exe -ScoreFile MyHighscoreDB.sqlite`<br>
`Vocaluxe.exe -Scorefile C:\Vocaluxe\Highscores\MyHighscoreDB.sqlite`

### SongFolder [Pfad]:

Benutzt [Pfad] als Song-Ordner. Der Pfad muss existieren und muss ein absoluter Pfad sein. Beachte, dass die Song-Ordner aus der Config.xml nun ignoriert werden. Es ist möglich diesen Parameter mehrfach anzugeben.

Beispiele:<br>
`Vocaluxe.exe -SongFolder D:\MeineSongSammlung`<br>
`Vocaluxe.exe -SongFolder D:\MeineSongSammlung -SongFolder E:\MehrSongs`
						  
### SongPath [Path]:

Siehe SongFolder [Path]. Dieser Parameter wurde zur besseren Kompabilität zwischen Ultrastar Deluxe und Vocaluxe eingerichtet.

### Komplettes Beispiel:
`Vocaluxe.exe -ConfigFile MeineConfig.xml -ScoreFile C:\Vocaluxe\Highscores\MeineHighscoreDB.sqlite -SongFolder D:\MeineSongSammlung`

[Back](https://github.com/Vocaluxe/Vocaluxe/wiki/Startseite)