Powershell

Get-NetTCPConnection -State Listen 

Select-Object LocalAddress,LocalPort,OwningProcess


Get-NetTCPConnection -State Listen | 
ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        LocalAddress = $_.LocalAddress
        Port         = $_.LocalPort
        ProcessName  = $proc.ProcessName
        PID          = $_.OwningProcess
    }
}


Get-NetTCPConnection -State Listen |
ForEach-Object {
    $proc = Get-Process -Id $_.OwningProcess -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        LocalAddress = $_.LocalAddress
        Port         = $_.LocalPort
        ProcessName  = $proc.ProcessName
        PID          = $_.OwningProcess
    }
} | Export-Csv "C:\OpenPorts.csv" -NoTypeInformation
