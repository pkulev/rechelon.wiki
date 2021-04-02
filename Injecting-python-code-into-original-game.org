** Abstract

There is [[Modules][Modules]] directory full of python 2.2 files that we can edit.

Python stdlib placed in =Python/Dlls= and =Python/Lib= directories and is limited to modules that are in use.

** Extend stdlib

*** Download [[https://www.python.org/downloads/release/python-220/][Python 2.2]] from official site (for example into =C:\\python22=
*** Copy contents of =C:\\python22\\DLLs= and =C:\\python22\\Lib= into game's Python library.

** Inject code

   For now it's obvious that main menu logic written in python using C++ engine API.
   =Modules/Menu15/Main.py::Presentation.update()= called in loop many many times. You can place there
   some code to be called frequently. I'll write little REPL using socket.py to ease exploration.