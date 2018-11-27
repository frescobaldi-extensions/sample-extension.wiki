Writing extensions for *Frescobaldi* is simple and difficult at the same time. It is simple because the basic requirements are simply to write a Python package with two specific entry point classes, adhering to a few basic rules. Once that is in place the extension is seamlessly integrated in the *Frescobaldi* application and has access to all its resources, which makes extensions very powerful. However, this implies that developing extensions for *Frescobaldi* requires exactly the same knowledge of the code base as working on *Frescobaldi's* code itself.

## Environment

*Frescobaldi* is written in Python3 and runs on the PyQt5 platform, and extensions of course run on the same platform.