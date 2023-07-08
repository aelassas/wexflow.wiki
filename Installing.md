Wexflow is easy to install and needs zero configuration. It can be installed and configured in a few seconds.

This section shows how to install the .NET version on Windows, and how to install the .NET Core version on Windows, Linux or macOS.

# Windows (.NET)

1. Download the latest release of Wexflow
2. Right click on the installer, click on properties, check unblock then click OK.
3. Launch the installer and follow the instructions

After Wexflow is installed a Windows Service named Wexflow is installed and starts automatically.

The following menus are added in the start menu:

* The "Backend" menu opens the backend.
* The "Configuration" menu opens the configuration folder of Wexflow.
* The "Documentation" menu opens the documentation folder of Wexflow.
* The "Logs" menu opens the log file of the day.
* The "Manager" menu opens Wexflow Manager GUI.
* The "Install SQLite samples" menu installs SQLite workflow samples.
* The "Install MongoDB samples" menu installs MongoDB workflow samples.
* The "Install SQL Server samples" menu installs SQL Server workflow samples.
* The "Install PostgreSQL samples" menu installs PostgreSQL workflow samples.
* The "Install MySQL samples" menu installs MySQL workflow samples.
* The "Install LiteDB samples" menu installs LiteDB workflow samples.
* The "Install Oracle samples" menu installs Oracle workflow samples.

Here are the credentials to sign in from the backend or Wexflow Manager:

* **Username**: admin
* **Password**: wexflow2018

Once logged in, you can change the password from the backend.

You can host the backend on a web server if you want to.

You can choose from [7 persistence providers](https://github.com/aelassas/wexflow/wiki/Persistence-Providers):

* SQLite (Default)
* MongoDB
* SQLServer
* PostgreSQL
* MySQL
* LiteDB
* Oracle

See [configration page](https://github.com/aelassas/wexflow/wiki/Configuration#wexflowxml) to see how to change the persistence provider.

If you want to install MongoDB or SQL Server samples, you have to set the connection string:

* MongoDB: C:\Program Files\Wexflow\Wexflow.Scripts.MongoDB\Wexflow.Scripts.MongoDB.exe.config
* SQL Server: C:\Program Files\Wexflow\Wexflow.Scripts.SQLServer\Wexflow.Scripts.SQLServer.exe.config

And don't forget to restart Wexflow Windows Service if you install workflow samples.

If you want to use SQL Server *Trusted_Connection=true* in the connection string, you have to run Wexflow Windows Service as a user who has privileges to connect to SQL Server.

# Windows (.NET Core)

1. Download and install [ASP.NET Core 7.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
2. Download and extract [Wexflow's .NET Core package](https://github.com/aelassas/wexflow/releases/latest)
3. Double-click on "install.bat" to install the configuration files of Wexflow

That's it. Double-click on "run.bat" to start Wexflow workflow server

To open the backend, go to "Backend" folder and double-click on the file "index.html".

The credentials are the same listed in Windows .NET section.

# Linux (.NET Core)

1. Download and install [ASP.NET Core 7.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
2. Download and extract [Wexflow's .NET Core package](https://github.com/aelassas/wexflow/releases/latest) in /opt/
3. Add permissions:

```bash
sudo chown -R $USER:$USER /opt/wexflow
sudo chmod +x /opt/wexflow/install.sh
```

4. Install wexflow systemd service:

```bash
sudo /opt/wexflow/install.sh
```

That's it. Wexflow is installed. You can open the backend by opening /opt/wexflow/Backend/index.html on a browser.

The credentials are the same listed in Windows .NET section.

You can host the backend `/opt/wexflow/Backend/` on a web server if you want to.

If you want to update wexflow to a newer version, proceed as follows:

1. Backup `Wexflow` folder `/opt/wexflow/Wexflow`
2. Remove /opt/wexflow
3. Download and extract [Wexflow's .NET Core package](https://github.com/aelassas/wexflow/releases/latest) in /opt/
4. Copy `Wexflow` folder that you have saved in /opt/wexflow
5. Add permissions:

```bash
sudo chown -R $USER:$USER /opt/wexflow
sudo chmod +x /opt/wexflow/install.sh
```

6. Update and restart wexflow systemd service:

```bash
sudo /opt/wexflow/install.sh
```

That's it. Wexflow is updated. You can open the backend by opening /opt/wexflow/Backend/index.html on a browser.

# macOS (.NET Core)

1. Download and install [ASP.NET Core 7.0 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
2. Download and extract the [Wexflow's .NET Core package](https://github.com/aelassas/wexflow/releases/latest) in /Applications/

That's it. You can run Wexflow as follows:

```bash
cd /Applications/wexflow/Wexflow.Server
dotnet Wexflow.Server.dll
```

You can open the backend by opening /Applications/wexflow/Backend/index.html on a browser.

The credentials are the same listed in Windows .NET section.