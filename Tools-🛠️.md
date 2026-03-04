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
```shell
function profile {
 # open $profile in notepad
 Start-Process notepad.exe -ArgumentList $PROFILE -WindowStyle Maximized 
}
function profilec {
 # open $profile in vscode
 Start-Process code -ArgumentList $PROFILE -WindowStyle Maximized 
}
function avenv {# activate .venv
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
 . .\.venv\Scripts\Activate.ps1 # fixed path here for main env
}
}
function caz_set_proxies {
 # set tool proxies for pxx
 $env:http_proxy = "http://127.0.0.1:3129" 
 $env:https_proxy = "http://127.0.0.1:3129" 
 Write-Output $env:http_proxy 
 Write-Output $env:https_proxy 
}
function caz_set_uv_cache_dirs {
 # set cache and python binaries dirs 
 $env:UV_PYTHON_INSTALL_DIR = "c:\_data\uv_cache_binary\"; 
 $env:UV_CACHE_DIR = "c:\_data\uv_cache_packages\" 
}
function caz_sanitize_path {
 # sanitize $PATH ";" symbols
	<# replace c:\ with ;c:\ then replace ;; with ; then strip first ;#>
	$env:PATH = $env:PATH -replace '(?<=.)([a-zA-Z]:\\)', ';$1'
	$env:PATH = $env:PATH -replace ';;', ';'	
	$env:PATH = $env:PATH.TrimStart(';')
}
function caz_set_execution_policy{
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
}
caz_set_execution_policy
```