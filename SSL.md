# Table Of Contents
1. [Introduction](#introduction)
1. [Installation Options](#installation-options)
   1. [.NET 4.8](#net-48)
   1. [.NET 9.0+](#net-90)
1. [Development Certificates (Self-Signed)](#development-certificates-self-signed)
1. [Backend](#backend)
1. [.NET 9.0+](#net-90-1)
   1. [Prerequisites](#prerequisites)
     1. [Windows](#windows)
     1. [Linux](#linux)
     1. [macOS](#macos)
     1. [Notes](#notes)
   1. [Wexflow Server (Windows)](#wexflow-server-windows)
   1. [Wexflow Server (Linux)](#wexflow-server-linux)
   1. [Wexflow Server (macOS)](#wexflow-server-macos)
1. [.NET 4.8](#net-48-1)
   1. [Enable HTTPS for Wexflow Windows Service](#enable-https-for-wexflow-windows-service)
   1. [Install the certificate](#install-the-certificate)
   1. [Get private key path](#get-private-key-path)
   1. [Grant permissions to Network Service and SYSTEM](#grant-permissions-to-network-service-and-system)
   1. [Bind the certificate to port 8000](#bind-the-certificate-to-port-8000)


# Introduction
HTTPS/SSL support is available in Wexflow starting from version 9.2. You can enable it for both the Windows Service version (.NET 4.8) and the Console App version (.NET 9.0+).

# Installation Options

You can find detailed installation instructions [here](https://github.com/aelassas/wexflow/wiki/Installing).

## .NET 4.8
You can install Wexflow as a Windows Service (targeting .NET Framework 4.8) using one of the following [installers](https://github.com/aelassas/wexflow/releases/latest):
* wexflow-x.x-windows-x64.exe (64-bit)
* wexflow-x.x-windows-x86.exe (32-bit)

## .NET 9.0+
You can install Wexflow as a cross-platform app/service on Windows, Linux, or macOS using one of the following [packages](https://github.com/aelassas/wexflow/releases/latest):
* wexflow-x.x-windows-netcore.zip
* wexflow-x.x-linux-netcore.zip
* wexflow-x.x-macos-netcore.zip

> **Note:**  
> Many of the operations in this guide — including installing services, managing certificates, and configuring firewalls or port bindings — require **Administrator (Windows)** or **root (Linux/macOS)** privileges.  
> Be sure to run your terminal or PowerShell with elevated permissions where applicable.

# Development Certificates (Self-Signed)

To generate a self-signed certificate for development:

- On **Windows**, use the [ssl.ps1](https://github.com/aelassas/wexflow/blob/main/src/netcore/Wexflow.Server/ssl.ps1) script  
- On **Linux**, use the [ssl.sh](https://github.com/aelassas/wexflow/blob/main/src/netcore/Wexflow.Server/ssl.sh) script

You can test with the following endpoint: https://localhost:8000/api/v1/hello

# Backend

Update Wexflow Service Uri in `Backend/js/settings.js` as follows:
```js
window.Settings = (function () {
    const hostname = (window.location.hostname === "" ? "localhost" : window.location.hostname);
    const port = 8000;

    return {
        Hostname: hostname,
        Port: port,
        Uri: "https://" + hostname + ":" + port + "/api/v1/"
    };
})();
```

> **Important:**  
> If your backend is using HTTPS (which is recommended in production), make sure to update the `Uri` value to use **`"https://"`** instead of `"http://"`.

If you installed Wexflow as a Windows Service, Backend is located here: `C:\Program Files\Wexflow\Backend\`

Otherwise:
* Windows: `Backend\js\settings.js`
* Linux: `/opt/wexflow/Backend/js/settings.js`
* macOS: `/Applications/wexflow/Backend/js/settings.js`

You need to install the backend on a web server (IIS for Windows, NGINX or APACHE for Linux) to use https.

# .NET 9.0+

## Prerequisites

Generate `.pfx` certificate file. 

### Windows
1. Install [Win64 OpenSSL](https://slproweb.com/products/Win32OpenSSL.html)
2. Add `C:\Program Files\OpenSSL-Win64\bin` to your `PATH` environment variable
3. Open a PowerShell and run the following command to export your certificate to PFX:
```powershell
$KEY = "C:\Wexflow-netcore\wexflow.key"
$CRT = "C:\Wexflow-netcore\wexflow.crt"
$PFX = "C:\Wexflow-netcore\wexflow.pfx"
$PASSWORD = "wexflow2018"
openssl pkcs12 -export -out $PFX -inkey $KEY -in $CRT -password pass:$PASSWORD
```

### Linux
```bash
KEY="/opt/wexflow/Wexflow/wexflow.key"
CRT="/opt/wexflow/Wexflow/wexflow.crt"
PFX="/opt/wexflow/Wexflow/wexflow.pfx"
PASSWORD="wexflow2018"
openssl pkcs12 -export -out "$PFX" -inkey "$KEY" -in "$CRT" -password pass:"$PASSWORD"
```

### macOS
```bash
KEY="/Applications/wexflow/Wexflow/wexflow.key"
CRT="/Applications/wexflow/Wexflow/wexflow.crt"
PFX="/Applications/wexflow/Wexflow/wexflow.pfx"
PASSWORD="wexflow2018"
openssl pkcs12 -export -out "$PFX" -inkey "$KEY" -in "$CRT" -password pass:"$PASSWORD"
```

### Notes

- **Self-signed certificate warning:**  
  If you're using a self-signed certificate, browsers will show a security warning unless the certificate is explicitly trusted on your system.  

## Wexflow Server (Windows)
Edit `.\Wexflow.Server\appsettings.json`:
```json
{
  "HTTPS": true,
  "PfxFile": "C:\\Wexflow-netcore\\wexflow.pfx",
  "PfxPassword": "wexflow2018"
}
```

Then restart the server.

## Wexflow Server (Linux)
Place your PXF in `/opt/wexflow/Wexflow/wexflow.pfx`.

Edit `/opt/Wexflow/Wexflow.Server/appsettings.json`:
```json
{
  "HTTPS": true,
  "PfxFile": "/opt/wexflow/Wexflow/wexflow.pfx",
  "PfxPassword": "wexflow2018"
}
```
Open Terminal and run the following command to restart `wexflow` service:
```bash
sudo systemctl restart wexflow
```

## Wexflow Server (macOS)
Place your PFX in `/Applications/wexflow/Wexflow/wexflow.pfx`.

Edit `/Applications/Wexflow/Wexflow.Server/appsettings.json`:
```json
{
  "HTTPS": true,
  "PfxFile": "/Applications/wexflow/Wexflow/wexflow.pfx",
  "PfxPassword": "wexflow2018"
}
```
Open Terminal and run:
```bash
cd /Applications/wexflow/Wexflow.Server
dotnet Wexflow.Server.dll
```

# .NET 4.8

## Enable HTTPS for Wexflow Windows Service

1. Set `HTTPS` option to `true` in `C:\Program Files\Wexflow\Wexflow.Server.exe.config`

2. Restart Wexflow Windows Service

## Install the certificate

- Open the **MMC** console (`Win + R`, then type `mmc`)
- Install `wexflow.crt` in **Trusted Root Certification Authorities** (Local Computer)  
- Install `wexflow.pfx` in **Personal** store (Local Computer)
- Locate your SSL certificate, double-click it
- Go to the **Details** tab, find **Thumbprint**
- Copy the thumbprint and **remove all spaces**

## Get private key path
```powershell
$thumb = "81d53a62964240b8d2cc77b40bf7e6c758554afc"
$cert = Get-ChildItem Cert:\LocalMachine\My | Where-Object { $_.Thumbprint -eq $thumb }
$keyName = $cert.PrivateKey.CspKeyContainerInfo.UniqueKeyContainerName
$keyPath = "C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\$keyName"
$keyPath
```
Example output:
```
C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\088395182206fa2acc494753b3099972_4ced353e-566d-4394-821c-bc9f487c4b5b
```


## Grant permissions to Network Service and SYSTEM
```powershell
icacls "C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\088395182206fa2acc494753b3099972_4ced353e-566d-4394-821c-bc9f487c4b5b" /grant *S-1-5-20:R
icacls "C:\ProgramData\Microsoft\Crypto\RSA\MachineKeys\088395182206fa2acc494753b3099972_4ced353e-566d-4394-821c-bc9f487c4b5b" /grant *S-1-5-18:R
```

## Bind the certificate to port 8000

- Generate a new GUID for appid in PowerShell:
```powershell
New-Guid
```
- Run the following command (replace the `certhash` and `appid` with your values):
```powershell
netsh http add sslcert ipport=0.0.0.0:8000 certhash=81d53a62964240b8d2cc77b40bf7e6c758554afc appid="{05e46c28-0ed2-4ac0-9473-e78190a425d4}"
```
- Verify the binding:
```powershell
netsh http show sslcert ipport=0.0.0.0:8000
```