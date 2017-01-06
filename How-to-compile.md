GNU/Linux
---------
Execute:

```
mkdir _build; cd _build; cmake -DCMAKE_INSTALL_PREFIX:PATH=/usr ..
make && sudo make install
```

Microsoft Windows
-----------------

1. Install Windows version of cmake
2. Run `cmake-gui.exe`
3. Press `configure`
3. Generate appropriate project files (you may have to modify some cmake variables to point to SDL2 and SDL2_image)
4. Load the project files in your IDE and build the project

