Day 1
## My path overview

1. python basic syntax
2. python data analysis package
3. machine learning
4. deep learning
5. Django web service project

## remote desktop tool

<https://remotedesktop.google.com/support>

## [04] cx_freeze for EXE (like a batch file)

### 1. <http://cx-freeze.sourceforge.net>
### 2. install

  ```bash
  pip install cx_freeze
  ```

### 3. script

  ```python
  # /reexam/Setup.py
  # -*- coding: utf-8 -*-
  import sys
  from cx_Freeze import setup, Executable

  setup(name = "Pyperclip",
        version = "1.0",
        description = "Pyperclip phone email filter",
        author = "dev",
        executables = [Executable("re09.py")])
        # executables = [Executable("re09.py", base="Win32GUI")])
  ```

### 4. how to execute

  ```bash
  setup.py build
  build/exe.win-amd64-3.6/re09.exe
  ```
  
 execute
