PLs i am sorry but i just can't fit the project in the repo
so here is the download link

https://storage.to/c/WAx7Cx2CW

also here is the orignal readme.md

# Scanner Engine

Lightweight Windows process and system metadata scanner for later AI analysis. This is not an antivirus and does not classify malware.

## Folder Structure

```text
scanner/
  __init__.py
  hashing.py
  heuristics.py
  main.py
  metadata.py
  process_scanner.py
  utils.py
  windows_processes.json
requirements.txt
example_output.json
```

## Installation

Using the provided virtual environment:

```powershell
"c:\Users\DELL\Desktop\ai agine\.venv\Scripts\python.exe" -m pip install -r requirements.txt
```

If you are using a different Python installation:

```powershell
python -m pip install -r requirements.txt
```

## Run Locally on Windows

File output only:

```powershell
& ".venv\Scripts\python.exe" -m scanner.main --output scan_result.json
```

Show JSON in the console:

```powershell
& ".venv\Scripts\python.exe" -m scanner.main --stdout --pretty
```

Optional flags:

```powershell
& ".venv\Scripts\python.exe" -m scanner.main --no-hash
& ".venv\Scripts\python.exe" -m scanner.main --no-signature
```

## JSON Output

The scanner returns JSON with a scan summary and a process list. The shape is designed so later AI systems can consume it directly.

See [example_output.json](example_output.json) for a sample.

## Notes

- SHA256 and signature checks are best effort and skip inaccessible executables safely.
- Heuristics only collect indicators such as suspicious names, temp/AppData paths, and simple resource flags.
- The current phase does not perform malware classification.

## One-Command Pipeline

Run scanner -> detection -> local AI in one command:

```powershell
& ".venv\Scripts\python.exe" run_pipeline.py --pretty --no-hash --no-signature
```

Outputs:

- [scan_result.json](scan_result.json)
- [detection_result.json](detection_result.json)
- [local_ai_report.json](local_ai_report.json)

Optional local AI model settings:

```powershell
& ".venv\Scripts\python.exe" run_pipeline.py --model phi3:mini --fallback-models phi3:mini qwen2.5:3b tinyllama
```
