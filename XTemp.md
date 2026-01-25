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