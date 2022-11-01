# Installation

Wexflow is easy to install and needs effortless configuration. It can be installed and configured in seconds.

This section shows how to install the .NET version of Wexflow on a Windows system, and how to install the .NET Core version of Wexflow on a Windows system, a Linux system or a macOS system.

## Windows (.NET)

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

Here are the credentials to sign in from the backend or Wexflow Manager:

* **Username**: admin
* **Password**: wexflow2018

Once logged in, you can change the password from the backend.

You can host the backend on a web server if you want to.

## Windows (.NET Core)

1. Download and install ASP.NET Core 6.0 Runtime
2. Download and extract Wexflow's .NET Core package
3. Double-click on "install.bat" to install the configuration files of Wexflow

That's it. Double-click on "run.bat" to start Wexflow workflow server

To open the backend, go to "Backend" folder and double-click on the file "index.html".

The credentials are the same listed in Windows .NET section.

## Linux (.NET Core)

1. Download and install ASP.NET Core 6.0 Runtime
2. Download and extract the Wexflow's .NET Core package in /opt/
3. Add permissions:

```bash
sudo chown -R $USER:$USER /opt/wexflow
```

That's it. You can run Wexflow as follows:

```bash
cd /opt/wexflow/Wexflow.Server
dotnet Wexflow.Server.dll
```

You can open the backend by opening /opt/wexflow/Backend/index.html on a browser.

The credentials are the same listed in Windows .NET section.

## macOS (.NET Core)

1. Download and install ASP.NET Core 6.0 Runtime
2. Download and extract the Wexflow's .NET Core package in /Applications/

That's it. You can run Wexflow as follows:

```bash
cd /Applications/wexflow/Wexflow.Server
dotnet Wexflow.Server.dll
```

You can open the backend by opening /Applications/wexflow/Backend/index.html on a browser.

The credentials are the same listed in Windows .NET section.





