* #### Cannot download from KissManga

Try to disable **Use Google DCP** option (Options -> Websites -> Options tab). _Sometimes enabling when disabled might work._

Also, check if Encryption keys have changed:
1.    Open kissmanga.com -> Open a manga chapter's first page.
2.    Right click -> inspect element -> choose "console"
3.    Type **chko** and hit enter. Copy and paste what has returned from that code to a blank text file. For example "mshsdf832nsdbash20asdm".
4.    Now type **CryptoJS.enc.Hex.stringify(iv)** and hit enter. Copy and paste what has returned from that code to a blank text file. For example "a5e8e2e9c2721be0a84ad660c472c1f3"
5.    Open FMD -> Go to "Settings -> Websites -> Options" tab. Paste those codes to **Key** and **Initialization Vector**.
6.    Save.
7.    Restart FMD.
8.    Check again.



* #### FMD loads only a few pages and then stops / FMD skips pages (MangaHere, MangaFox)

Try to decrease **Downloaded tasks at the same time** and **Downloaded files per task** option values (Options -> Connections tab)

* #### Cannot download from Mangago

They add some encryptions/scramblers to their code each time FMD fixes it. Either read online or change your favorites until it is fixed. But don't expect too much, it will be broken again.

* #### Fresh Install steps

If you are experiencing either empty chapter lists or some other problems, check if our ip isn't banned or your ISP hasn't blocked that site. After that, trying Fresh Install might be a solution for you. Here are the steps:
   1. Backup ``Works\favorites.db`` file. If you want to keep downloaded chapters etc, backup ``Works\downloadedchapters.db`` and ``Works\downloads.db`` files too.
   2. Backup ``Data`` folder. But if you are having problem with a site, backing up data files except that site might be a good choice. For example, delete ``Kissmanga.db`` before backing up, if you're having problem with that.
   3. Write down your settings (like download path etc.) to a Notepad page or a paper. Backing up ``Config\config.ini`` file is the fastest way, but, your problem's cause might be it.
   4. Backing up ``lua`` folder might be a wise choice. But a suggestion, try backing up except problematic lua module like database files. You can redownload that.