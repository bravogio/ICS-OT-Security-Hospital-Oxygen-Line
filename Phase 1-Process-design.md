**Building a Hospital Oxygen Supply PLC from Scratch (Days 1 and 2)**

I'm building a simulated controller for a hospital oxygen supply line using OpenPLC, an open source programmable logic controller. Everything runs in a VM, so this is a lab environment and not a real medical system.

**What's a PLC?**
A Programmable Logic Controller is a rugged industrial computer that automates electro-mechanical processes like assembly lines, traffic lights and elevators. It's the brain of an automated system. In this project the PLC will control a hospital's oxygen supply line.

**Day 1: Setup**

I set up an Ubuntu Server VM and cloned the OpenPLC v3 repo:

```
git clone https://github.com/thiagoralves/OpenPLC_v3.git
```

OpenPLC gives me a blank foundation to build on. Think of it as an industrial controller running on a VM. It comes with an editor for writing my own ladder logic and a runtime that executes it.

**Day 2: Install and the first problem**

```
cd OpenPLC_v3
./install.sh linux
```

The install failed right away:

```
CMake Error at CMakeLists.txt:1 (cmake_minimum_required):
  Compatibility with CMake < 3.5 has been removed from CMake.
```

(CMake is a build system generator. It takes a project's source files, works out the order they need to compile in, and generates the build instructions.)

Here's the problem. Some of the libraries bundled with OpenPLC declare an old minimum CMake version. That line was originally there to stop very old versions of CMake from trying to build the project. Newer CMake dropped support for anything below 3.5, so now it refuses any file that asks for an older version. The fix is to update that line so the newer CMake will accept it.

To find every file that sets a minimum version:

```
find ~/OpenPLC_v3 -name "CMakeLists.txt" | xargs grep -n "cmake_minimum_required" 2>/dev/null
```

Two files were the problem:

```
~/OpenPLC_v3/utils/dnp3_src/CMakeLists.txt
~/OpenPLC_v3/utils/glue_generator_src/CMakeLists.txt
```

Checking the first one:

```
head -5 ~/OpenPLC_v3/utils/dnp3_src/CMakeLists.txt
```
```
cmake_minimum_required (VERSION 2.8)

project (opendnp3)
set(OPENDNP3_MAJOR_VERSION 2)
set(OPENDNP3_MINOR_VERSION 2)
```

It asks for version 2.8, well below 3.5. The second file asked for 3.0.0. I bumped both to 3.5:

```
sed -i 's/cmake_minimum_required (VERSION 2.8)/cmake_minimum_required(VERSION 3.5)/' ~/OpenPLC_v3/utils/dnp3_src/CMakeLists.txt

sed -i 's/cmake_minimum_required(VERSION 3.0.0)/cmake_minimum_required(VERSION 3.5)/' ~/OpenPLC_v3/utils/glue_generator_src/CMakeLists.txt
```

I ran `head -5` on each file to confirm the change, then reran the installer:

```
./install.sh linux
```

The install completed, and the web dashboard is now up at `http://<VM-IP>:8080`. Next up: writing the ladder logic for the oxygen line.
