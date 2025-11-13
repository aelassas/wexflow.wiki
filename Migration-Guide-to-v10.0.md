To migrate from Wexflow 9.0 and below to v10.0, follow these instructions.

# .NET 4.8
1. Backup the folder `C:\Wexflow`
1. Download the installer wexflow-10.0-windows-x64.exe
1. Run the installer
1. Login to http://localhost:8000
   * Username: `admin`
   * Password: `wexflow2018`

# .NET 10.0
## Windows
1. Backup the folder `C:\Wexflow-netcore`
1. Download the package wexflow-10.0-windows-netcore.zip
1. Unzip the package
1. Run `install.bat`
1. Run `run.bat`
1. Login to http://localhost:8000
   * Username: `admin`
   * Password: `wexflow2018`

## Linux
1. Backup the folder `/opt/wexflow/Wexflow`
1. Install ASP.NET Core Runtime 10.0
1. Remove `/opt/wexflow`
1. Download the package wexflow-10.0-linux-netcore.zip
1. Unzip the package in `/opt/`
1. Remove `/opt/wexflow/Wexflow`
1. Copy the backup `/opt/wexflow/Wexflow` in `/opt/wexflow/`
1. Add permissions:
   ```bash
   sudo chown -R $USER:$USER /opt/wexflow
   sudo chmod +x /opt/wexflow/install.sh
   ```
1. Install wexflow systemd service:
   ```bash
   sudo /opt/wexflow/install.sh
   ```
1. Login to http://localhost:8000
   * Username: `admin`
   * Password: `wexflow2018`

## macOS
1. Backup the folder `/Applications/wexflow/Wexflow`
1. Install ASP.NET Core Runtime 10.0
1. Remove `/Applications/wexflow`
1. Download the package wexflow-10.0-macos-netcore.zip
1. Unzip the package in `/Applications/`
1. Remove `/Applications/wexflow/Wexflow`
1. Copy the backup `/Applications/wexflow/Wexflow` in `/Applications/wexflow/`
1. Run Wexflow:
   ```bash
   cd /Applications/wexflow/Wexflow.Server
   dotnet Wexflow.Server.dll
   ```
1. Login to http://localhost:8000
   * Username: `admin`
   * Password: `wexflow2018`

# Wexflow API
The authentication has changed to JWT. You need to update all your previous client to use JWT:
* [Authentication](https://github.com/aelassas/wexflow/wiki/RESTful-API#authentication)
* [Sample Clients](https://github.com/aelassas/wexflow/wiki/RESTful-API#sample-clients)