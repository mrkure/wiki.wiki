### clipboard remove comments
```python
import time
import pyperclip

last = None

def transform(text: str) -> str:
    out_lines = []

    for line in text.splitlines():
        stripped = line.lstrip()

        # celý řádek je comment
        if stripped.startswith("#"):
            continue

        # inline comment
        if "#" in line:
            line = line.split("#", 1)[0].rstrip()

        if line.strip():
            out_lines.append(line)

    return "\n".join(out_lines)


while True:
    try:
        current = pyperclip.paste()
        if current != last:
            new = transform(current)
            if new != current:
                pyperclip.copy(new)
            last = new
    except Exception:
        pass

    time.sleep(0.2)

```
### tasks.py
```python
from invoke import task, Collection
import os
import textwrap
from functools import wraps
from enum import Enum
import tempfile
class Shell(Enum):
    cmd = " && "
    ps = " ; "
    bash = " ; "


shell = Shell.cmd

def prepare_script(text, shell=shell):
    command = textwrap.dedent(text).strip()
    command = [c.strip() for c in command.splitlines() if not c.startswith("#") and c.strip()]
    command = shell.value.join(command)
    if shell.name == "ps":
        command = f"powershell -c {command}"
    print(command)
    return command

def prepare_script2(text, shell=Shell.ps):
    print("asfsdfs")
    command = textwrap.dedent(text).strip()
    # command = [c.strip() for c in command if not c.startswith("#") and c.strip()]
    # command = shell.value.join(command)
    if shell.name == "ps":
        command = f"powershell -c {command}"
    print("---------------------------------")
    print("Command: ",command)
    return command

def echo(c, message):
    result = c.run(message, hide=False, warn=False, shell=pwsh_path)

    print(f"{' exit   code ':-^40} {result.exited} {'-':-^10}")
    stderr_clean = result.stderr.strip().replace("\n", " ")[:100]
    print(f"{' stderr ':-^40} {stderr_clean} {'-':-^10}")
    print(f"{' stdout ':-^40}\n{result.stdout.strip()}")

def echoc(c, message):
    result = c.run(message, hide=False, warn=False)

    print(f"{' exit   code ':-^40} {result.exited} {'-':-^10}")
    stderr_clean = result.stderr.strip().replace("\n", " ")[:100]
    print(f"{' stderr ':-^40} {stderr_clean} {'-':-^10}")
    print(f"{' stdout ':-^40}\n{result.stdout.strip()}")

@task
def caz_git(c, message):
    """<message> str: message to commit"""
    script = prepare_script("""
        git --version
        git add .              
    """)
    result = c.run(f"{script}", hide=True, warn=True)

    with tempfile.NamedTemporaryFile(mode='w', encoding='utf-8', delete=False) as tf:
        tf.write(message)
        temp_path = tf.name
    try:
        result = c.run(f'git commit -F "{temp_path}"', hide=True, warn=True)  
    finally:
        if os.path.exists(temp_path):
            os.remove(temp_path)
    return result

import shutil
pwsh_path = shutil.which("powershell.exe")

@task
def commit(c, message):
    echoc(c, "git add .")
    echo(c, f'git commit --allow-empty -m ""{message}""')

@task
def commita(c, message):
    c.run("git add .")
    c.run(f'git commit --allow-empty -m ""{message}""', shell = pwsh_path)

@task
def caz_bump(c):
    """<message> str: message to commit"""
    script = prepare_script("""
        echo papapa                    
        # read latest tag and all commits after if contains feat:
        # if yes then update version in pyproject, commit new version
        uv build
        # copy new version
        # if remote exists push                                        
                            
    """)
    c.run(f"{script}", hide=False, warn=False)
    result = c.run(f"{script}", hide=False, warn=False)
    return result

@task
def caz_bumpx(c):
    """<message> str: message to commit"""
    script = prepare_script("""
        echo papapa                    
        # read latest tag and all commits after if contains feat:
        # if yes then update version in pyproject, commit new version
        uv build
        # copy new version
        # if remote exists push                                        
                            
    """)
    result = c.run(f"{script}", hide=True, warn=True)
    # result = c.run(f"{script}", hide=False, warn=False)
    return result

import re



def get_next_version(c):
    # 1. Získáme tagy seřazené podle verze (nejnovější první)
    res = c.run("git tag --sort=-v:refname", hide=True, warn=True)
    tags = res.stdout.splitlines()
    
    version_pattern = r"^(\d+)\.(\d+)\.(\d+)$"
    last_tag = None
    
    for tag in tags:
        if re.match(version_pattern, tag):
            last_tag = tag
            break

    # 2. Pokud není žádný tag, výchozí start je 0.1.0
    if not last_tag:
        return "0.1.0"

    # 3. Podíváme se na commity OD posledního tagu do teď
    log_res = c.run(f"git log {last_tag}..HEAD --format=%s", hide=True, warn=True)
    commits_since_tag = log_res.stdout.splitlines()

    # Pokud nejsou žádné nové commity, není co zvyšovat
    if not commits_since_tag:
        return None

    # 4. Hledáme "feat:" v nových commitech
    has_feat = any(commit.strip().startswith("feat:") for commit in commits_since_tag)

    if has_feat:
        major, minor, patch = map(int, last_tag.split('.'))
        minor += 1
        patch = 0
        return f"{major}.{minor}.{patch}"
    
    # Pokud jsou nové commity, ale žádný není "feat:", vracíme None
    return None
def update_pyproject_version(new_version):
    path = "pyproject.toml"
    if not os.path.exists(path):
        return False

    with open(path, "r", encoding="utf-8") as f:
        content = f.read()

    # Hledá: version = "libovolná_stará_verze"
    # Nahradí: version = "new_version"
    new_content = re.sub(
        r'version\s*=\s*"\d+\.\d+\.\d+"', 
        f'version = "{new_version}"', 
        content
    )

    with open(path, "w", encoding="utf-8") as f:
        f.write(new_content)
    return True

@task
def bump(c):
    new_ver = get_next_version(c)
    
    print(f"{' VERSION CHECK ':=^50}") 
    if new_ver:
        print(f"Nová verze k vydání: {new_ver}")
        update_pyproject_version(new_ver)
        c.run("git add .")
        c.run(f'git commit --allow-empty -m "{new_ver}"', hide=True)

        # 3. Vytvoření tagu
        print(f"Vytvářím tag {new_ver}...")
        c.run(f'git tag -a {new_ver} -m "Version {new_ver}"')

```