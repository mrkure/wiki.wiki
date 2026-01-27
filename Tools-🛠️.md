# 🔍 uv 
```python
# init project
uv init         #✅ askfslfsdkf
uv sync
uv sync -frozen # ignoruje pyproject, cte jen z locku
uv sync --extra dev --extra docs --extra test 
uv sync --all-extras
uv add
uvx git --init
uv tool run --with copier-template-extensions copier copy D:\tempate D:\xx --trust #✅ ekvivalent uvx
```
# 🔍 git
```shell
git --init
```
# 🔍 copier (templating)
example https://github.com/pawamoy/copier-pdm
```shell
uv tool run --with copier-template-extensions copier copy D:\tempate D:\xx --trust
```
use with poweshell to automatically generate even projectname directory
```shell
function New-CopierProject {
    param (
        [string]$TargetRoot = "D:\"
    )

    # 1. Generování náhodného dočasného názvu
    $TempName = "temp_project_" + (Get-Random -Minimum 1000 -Maximum 9999)
    $FullPath = Join-Path $TargetRoot $TempName

    # 2. Vytvoření a přesun do adresáře
    New-Item -ItemType Directory -Path $FullPath | Out-Null
    Set-Location $FullPath

    Write-Host "🚀 Generuji projekt v dočasné složce: $FullPath" -ForegroundColor Cyan

    # 3. Spuštění Copieru (do aktuální tečky)
    # Tady se tě Copier zeptá na project_name v dotazníku
    uvx --with copier-template-extensions copier copy https://github.com/aa/project_template.git . --trust

    # 4. Přečtení answers a přejmenování
    $AnswersFile = Join-Path $FullPath ".copier-answers.yml"
    
    if (Test-Path $AnswersFile) {
        # Vytáhneme hodnotu project_name ze souboru
        $ProjectName = (Get-Content $AnswersFile | Select-String "project_name:").ToString().Split(":")[1].Trim()
        
        if ($ProjectName) {
            $NewPath = Join-Path $TargetRoot $ProjectName
            
            # Návrat o úroveň výš, abychom mohli složku přejmenovat
            Set-Location $TargetRoot
            
            if (Test-Path $NewPath) {
                Write-Warning "⚠️ Složka $NewPath již existuje! Ponechávám název $TempName."
            } else {
                Rename-Item -Path $FullPath -NewName $ProjectName
                Write-Host "✅ Projekt úspěšně vytvořen v: $NewPath" -ForegroundColor Green
                Set-Location $NewPath
            }
        }
    } else {
        Write-Error "❌ Soubor .copier-answers.yml nebyl nalezen!"
    }
}
```
# 🔍 invoke
# 🔍 .env  
# 🔍 $PROFILE