# #01 Python
First things first are, you need python 3, I used python 3.9.4 to make this program but any python 3 and up **_Should_** work.

[Python Download](https://www.python.org/downloads/) <--- This link will take you to the Python download page and will download the most recent version of python.

&nbsp;

# #02 Python Dependencies
I have added a bat file that once python is installed it will updated pip _(Python's module downloader)_, download and install the needed modules.

this may become redundant in the future if I find a way to package the dependencies together with my save tool.

&nbsp;

# #03 Game pacific scripts
By default, there will be no game scripts, but there is `NewGame.py` witch will ask for 5 variables and make a `.py` file.

`as of right now you need to make your own scripts for the game you want to use with this tool.`
`however, I made it very easy to do and all you the user needs to do is fill out 5 variables that are easy to understand.`

&nbsp;

## #03.1 Bass Code V2.py
This is the code for the game pacific saving and loading. what you need to do is make a copy of `Bass Code V2.py` and rename it to the game you want to manage.

It does not need to be exactly the name of the game, you can abbreviate it or have a completely different name, but the name is important for organisation and execution.

The name of the new .py file should have "_" (Underscores) instead of " " (Spaces). **It is not mandatory** but **recommended**.

Examples of valid names: `Avatar_Of_The_Wolf.py` `Psy High.py` `Cog-Rent-a-Vice.py` `My_Fav_Cog_game.py` The last method is not recommended though.

&nbsp;

## #03.2 User variables
there are 5 things the user must change for the new file to work.


### `RootDir = r"D:/VSCode Workplace/CoG Save manager"`

Witch is the Dir where the save states will be added, the directory that is there is just a demo of where you can put save games.

Just replace `D:/VSCode Workplace/CoG Save manager` with where you want your saves to go.

I'm not sure yet if this only takes 'absolute directorys' or if it can support "Wild Card Directorys' (e.g. ./Game/Save). will find out in the future.

&nbsp;

### `Game_Name = r"Game Name"`

Is the name of the game, unlike the `Bass Code V2.py` copy this **NEED'S TO BE THE REAL NAME** with spaces.

**(NO UNDERSCOR'S DASH'S OR SLASHE'S)**

&nbsp;

### `steamID3 = 123456789`

This is your steam ID 3, for example yous might look like [U:1:123456789] you need the last set of numbers, not the 'U:1:'
or the [], so take out the [U:1:] and leave the other numbers and put them in the steamID3 tag.

Use this website to get your steamID3: https://steamid.io or https://steamidfinder.com

&nbsp;

### `Appid = 123456789`

The Cog App ID of the game you want to manage.

Check this link for the games id's for all of Cog games: https://steamdb.info/search/?a=app_keynames&type=-1&keyname=23&operator=3&keyvalue=Choice+of+Games

&nbsp;

### `OS_32_or_64 = 0`

Put here whether your os is 32bit or 64bit, put either 32 or 64 as just numbers, leave out the "bit".

**ONLY THESE EXAMPLES WILL WORK** `OS_32_or_64 = 32` `OS_32_or_64 = 64`