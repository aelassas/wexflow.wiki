// TODO intro

# .NET 9.0+

// TODO

# .NET 4.8

## Enable HTTPS for Wexflow Windows Service

1. Set `HTTPS` option to true in `C:\Program Files\Wexflow\Wexflow.Server.exe.config`

2. Restart Wexflow Windows Service

## Install the certificate

- Install `wexflow.crt` in **Trusted Root Certification Authorities** (Local Computer)  
- Install `wexflow.pfx` in **Personal** store (Local Computer)  
- Get the thumbprint of `wexflow.pfx`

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