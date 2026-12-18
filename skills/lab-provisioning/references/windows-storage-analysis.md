# Windows Storage Analysis Commands

## Drive Capacity
```powershell
(Get-Volume C).Size / 1GB
(Get-Volume C).SizeRemaining / 1GB
```

## Find Large Files (>100MB)
```powershell
Get-ChildItem <path> -Recurse -ErrorAction SilentlyContinue |
  Where-Object { $_.Length -gt 100MB } |
  Select-Object FullName, @{Name='SizeMB';Expression={'{0:N2}' -f ($_.Length/1MB)}}, LastWriteTime |
  Sort-Object SizeMB -Descending |
  Select-Object -First 20
```

## Measure Temp/Cache Directories
```powershell
# Windows Temp
(Get-ChildItem 'C:\Windows\Temp' -Recurse -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1MB

# User Temp
(Get-ChildItem 'C:\Users\<user>\AppData\Local\Temp' -Recurse -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1MB

# Windows Update Cache
(Get-ChildItem 'C:\Windows\SoftwareDistribution\Download' -Recurse -ErrorAction SilentlyContinue | Measure-Object -Property Length -Sum).Sum / 1MB
```

## OneDrive Cloud-First Check
- Folder shows TB in Explorer but `(Get-ChildItem ... | Measure-Object -Property Length -Sum).Sum` returns local footprint only.
- Files with cloud icon = not locally stored.
- Right-click folder → "Free up space" to evict local copies.

## Performance Tuning Checklist
1. **Indexing Options** → Modify → Uncheck OneDrive folders → Rebuild
2. **Defender Exclusions** → Add OneDrive folder path
3. **Task Manager → Startup** → Disable: Lenovo Vantage, Teams, Edge updater, OneDrive (if not needed)
4. **Storage Sense** → ON → Temp weekly, Recycle Bin 30d, Downloads 60d
5. **cleanmgr** → `cleanmgr /sageset:1` → `cleanmgr /sagerun:1` monthly