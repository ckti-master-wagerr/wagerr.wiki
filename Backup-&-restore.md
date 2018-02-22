## Data directory
### Windows

Go to Start -> Run (or press WinKey+R) and run this:

```
%APPDATA%\Wagerr
```

Wagerr's data folder will open. For most users, this is the following locations:

```
C:\Documents and Settings\YourUserName\Application data\Wagerr (XP)

C:\Users\YourUserName\Appdata\Roaming\Wagerr (Vista and 7)
```

"AppData" and "Application data" are hidden by default.

You can also store Wagerr data files in any other drive or folder.

If you have already downloaded the data then you will have to move the data to the new folder. If you want to store them in D:\WagerrData then click on "Properties" of a shortcut to wagerr-qt.exe and add -datadir=D:\WagerrData at the end as an example:

```
"C:\Program Files (x86)\Wagerr\wagerr-qt.exe" -datadir=d:\WagerrData
```

Start Wagerr, now you will see all the files are created in the new data directory.

### Linux

By default Wagerr will put its data here:

```
~/.wagerr/
```

You need to do a "ls -a" to see directories that start with a dot.

If that's not it, you can do a search like this:

```
find / -name wallet.dat -print 2>/dev/null
```

### Mac

By default Wagerr will put its data here:

```
~/Library/Application Support/Wagerr/
```