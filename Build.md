**Instalation of Qt for Windows:**

- [Qt 5](https://www.qt.io/) 


**Instalation of Qt for Linux:**

- `sudo apt install qtcreator`
- `sudo apt install build-essential`
- `sudo apt install qt5-default`
- `sudo apt install qtmultimedia5-dev`

**Downloading project:**

From terminal:
- `git clone https://gitlab.com/matf-bg-ac-rs/course-rs/projects-2020-2021/06-timesweeper.git`

Or download directly from [this link](https://gitlab.com/matf-bg-ac-rs/course-rs/projects-2020-2021/06-timesweeper/-/archive/master/06-timesweeper-master.zip).

**Build/run from Qt:**

After installing Qt, open _timesweeper.pro_ or _CMakeLists.txt_ file, located in _timesweeper_ directory, in Qt and run project by clicking on green Run button.

**Build/run from terminal (Linux):**
- **qmake** - navigate to the _timesweeper_ folder and execute next commands: <br>
`mkdir build` <br>
`cd build/` <br>
`qmake ../timesweeper.pro` <br>
`make` <br>
`./timesweeper` <br>


- **CMake** - navigate to the _timesweeper_ folder and execute next commands: <br>
`mkdir build` <br>
`cd build/` <br>
`cmake ..` *<br>
`make` <br>
`./timesweeper` <br>
\* if error occures add:
 `-DCMAKE_PREFIX_PATH=path to the gcc_64`
for example: `-DCMAKE_PREFIX_PATH=/home/mina/Qt/5.15.2/gcc_64`


**Build/run from command prompt (Windows - MinGW):**
- **qmake** - navigate to the _timesweeper_ folder and execute next commands: <br>
`mkdir build` <br>
`cd build/` <br>
`qmake ../timesweeper.pro` <br>
`mingw32-make` <br>
`cd release` <br>
`.\timesweeper.exe` <br>


- **CMake** - [link](https://sumo.dlr.de/docs/Installing/Windows_CMake.html)