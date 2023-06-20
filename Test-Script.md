$UserDirectory = "$env:USERPROFILE"
$Folders = Get-ChildItem -Path $UserDirectory -Directory -Force

$FolderSizes = @()
$TotalSize = 0

foreach ($Folder in $Folders) {
    if ($Folder.Name -notlike "*OneDrive*") {
        $FolderName = $Folder.Name
        $FolderSize = Get-ChildItem -Path $Folder.FullName -Recurse -File -Force -ErrorAction SilentlyContinue |
            Measure-Object -Property Length -Sum | Select-Object -ExpandProperty Sum

        if ($null -ne $FolderSize) {
            $FolderInfo = [PSCustomObject]@{
                FolderName = $FolderName
                FolderSize = $FolderSize
            }
            $FolderSizes += $FolderInfo
            $TotalSize += $FolderSize
        }
        else {
            Write-Output "Access denied for folder: $FolderName"
        }
    }
}

$SortedFolders = $FolderSizes | Sort-Object -Property FolderSize -Descending

foreach ($Folder in $SortedFolders) {
    $FolderName = $Folder.FolderName
    $FormattedSize = "{0:N2} MB" -f ($Folder.FolderSize / 1MB)

    Write-Output "Folder Name: $FolderName, Size: $FormattedSize"
}

$FormattedTotalSize = "{0:N2} MB" -f ($TotalSize / 1MB)
Write-Output "Total Size: $FormattedTotalSize"
