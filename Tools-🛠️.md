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
To set up global invoke - create isolated venv using uv
Create following globaltasks.py script
```python
from invoke import task, Collection, Program
import textwrap
from functools import wraps
from enum import Enum


class Shell(Enum):
    cmd = " && "
    ps = " ; "
    bash = " ; "

shell = Shell.cmd

def prepare_script(text, shell=shell):
    command  = textwrap.dedent(text).strip()
    command = [c for c in command.splitlines() if not c.startswith("#") and c.strip()] 
    command = shell.value.join(command)
    if shell.name == "ps": 
        command = f"powershell -c {command}"
    print(command)
    return command

def log_result(f):
    @wraps(f)
    def wrapper(c, *args, **kwargs):
        result = f(c, *args, **kwargs)

        print(f"{' exit code ':-^40} {result.exited} {'-':-^10}")
        stderr_clean = result.stderr.strip().replace("\n", " ")[:100]
        print(f"{' stderr ':-^40} {stderr_clean} {'-':-^10}")
        print(f"{' stdout ':-^40}\n{result.stdout.strip()}")
        return result
    return wrapper


@task
@log_result
def git(c, message):
    script = prepare_script(f"""

        git --version
        # git add .
                            

        git commit -m {message}
        echo param je {message} hezky den
    """)
    return c.run(f'{script}', hide = True, warn = True)

@task
def hello(c):
    print("Ahoj světe 👋")

ns = Collection(hello, git)


if __name__ == "__main__":
    # Toto udělá z tvého souboru samostatnou CLI aplikaci
    Program(namespace=ns).run()
```
create shell function in $profile
```bash
function ginvoke{
    $python = "D:\abcd\.venv\scripts\python.exe"
    $script = "b:\globaltasks.py" # nebo "D:\abcd\tasks.py" podle toho, kde přesně je
    
    if (Test-Path $script) {
        & $python $script $args
    } else {
        Write-Host "Chyba: Soubor s úkoly nebyl nalezen na cestě $script" -ForegroundColor Red
    }
}
```
then run any function with
```bash
ginvoke hello
```
# 🔍 .env  
# 🔍 $PROFILE