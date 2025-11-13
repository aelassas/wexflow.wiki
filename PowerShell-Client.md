# Client Sample

Here is a sample PowerShell client `client.ps1`:
```powershell
# Login and get JWT token
$loginPayload = @{
    username      = 'admin'
    password      = 'wexflow2018'
    stayConnected = $false
} | ConvertTo-Json

$res = Invoke-WebRequest -Uri "http://localhost:8000/api/v1/login" -Method Post -Body $loginPayload -ContentType "application/json"
$token = ($res.Content | ConvertFrom-Json).access_token

# Build headers
$headers = @{
    Authorization = "Bearer $token"
    "Content-Type" = "application/json"
}

# Start workflow
$workflowId=1
$res = Invoke-WebRequest -Uri "http://localhost:8000/api/v1/start?w=$workflowId" -Method Post -Headers $headers

# Parse JSON response
$jobId = ($res.Content | ConvertFrom-Json)

Write-Host "Workflow $workflowId started successfully. Job ID: $jobId"
```

# Client Sending XML as rest variable
```powershell
$xmlFile = "C:\WexflowTesting\Xml\Products.xml"

# Explicitly read the file as plain text with no PowerShell object wrapping
$WorkflowXMLString = [System.IO.File]::ReadAllText($xmlFile)

# Build JSON payload
$xmlFile = "C:\WexflowTesting\Xml\Products.xml"

# Explicitly read the file as plain text with no PowerShell object wrapping
$WorkflowXMLString = [System.IO.File]::ReadAllText($xmlFile)

# Build JSON payload
$jsonPayload = @{
    WorkflowId = 138
    Variables = @(
        @{
            Name  = "xml"
            Value = $WorkflowXMLString
        }
    )
} | ConvertTo-Json

# Login and get JWT token
$loginPayload = @{
    username      = 'admin'
    password      = 'wexflow2018'
    stayConnected = $false
} | ConvertTo-Json

$res = Invoke-WebRequest -Uri "http://localhost:8000/api/v1/login" -Method Post -Body $loginPayload -ContentType "application/json"
$token = ($res.Content | ConvertFrom-Json).access_token

# Build headers
$headers = @{
    Authorization = "Bearer $token"
    "Content-Type" = "application/json"
}

# Start workflow with variables
$res = Invoke-WebRequest -Uri "http://localhost:8000/api/v1/start-with-variables" -Method Post -Headers $headers -Body $jsonPayload

# Parse JSON response
$jobId = ($res.Content | ConvertFrom-Json)

Write-Host "Workflow $workflowId started successfully. Job ID: $jobId"
```