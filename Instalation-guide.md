<p>1. After downloading project open it in visual studio. Press the solution item:
![](http://imageshack.com/a/img924/7589/T3qXTf.png)
<p>2. Open the SQL Server Management Studio, after connect to your server.
<p>Tip: If you don't have your server - connect to local database
<p>String for SQL SMS 2014: (localdb)\MSSQLLocalDB
<p>String for SQL SMS 2012: (localdb)\v11.0
![](http://imageshack.com/a/img924/2564/0dSYht.png)
<p>3. File -> Open -> File. Then choose these database scripts:
![](http://imageshack.com/a/img921/4797/Yb7Jd7.png)
<p>4.Run queries (By pressing F5 button) in such sequence: CreateDB ->  Procedures -> Insert Into
<p>You must get this as a result:
<p>![](http://imageshack.com/a/img922/6122/GXZrN8.png)
<p>5.Configue link to database. In Visual Studio -> Solution Explorer open MusicShop.DesktopUI, than open there App.config file:
<p>![](http://imageshack.com/a/img921/6016/vSoqnZ.png)
<p> Next write a connection string.
<p> Tip: Don't forget to write your server's address
![](http://imageshack.com/a/img922/3347/2k18qi.png)
<p>6. Build the project (Pressing ctrl-shift-b). After building go to the path -> MusicShop -> DesktopUI -> Bin -> Debug/Release.
<p>There is .exe file of the program.
<p>7. Run program as administrator.
<p>![](http://imageshack.com/a/img923/6232/lFoRVJ.png)
<p>8.1. Login: Gann, Password: 12345
<p>8.2. Login: Sins, Password: qwerty
