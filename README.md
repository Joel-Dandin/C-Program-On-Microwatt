# C Programs on Microwatt

Run bare-metal C programs on [Microwatt](https://github.com/antonblanchard/microwatt), an open-source POWER softcore, in GHDL simulation or on an FPGA. Microwatt is a VHDL-2008 core that implements the POWER ISA 3.0. Anton Blanchard originally wrote it, and it supports Linux, MicroPython and Zephyr RTOS. It is also supported in FuseSoC for quick simulation and FPGA bring-up. This repository pins the three components the workflow needs as Git submodules: a [Microwatt fork](https://github.com/Joel-Dandin/microwatt) with extra C test programs, [GHDL](https://github.com/ghdl/ghdl) and [MicroPython](https://github.com/micropython/micropython). The steps below cross-compile a C program for POWER, load it into Microwatt's RAM and run it on the simulated core.

## Demo

<a href="https://asciinema.org/a/364414" target="_blank"><img src="https://asciinema.org/a/364414.svg" alt="asciinema recording of C programs running on Microwatt" /></a>

## Contents

| Path | Description |
| --- | --- |
| `microwatt/` | Submodule: [Joel-Dandin/microwatt](https://github.com/Joel-Dandin/microwatt), a fork of [antonblanchard/microwatt](https://github.com/antonblanchard/microwatt) |
| `microwatt/hello_world/` | Bare-metal C programs and a `Makefile1` that builds any of them with `make FILE=<name>` |
| `ghdl/` | Submodule: the GHDL VHDL simulator, built from source |
| `micropython/` | Submodule: MicroPython, whose `powerpc` port runs on Microwatt |
| `License.md` | GPL-3.0 license |

### Programs in the `hello_world/` folder of the Microwatt fork

| File | What it does |
| --- | --- |
| `hello_world.c` | The upstream Microwatt hello-world program. It prints the Microwatt logo and the HDL Git SHA, then echoes console input |
| `joel_test.c` | Prints the running sum of squares for 1 to 10 (1, 5, 14, …, 385), then a name |
| `siri.c` | Prints the running sum of 1 to 10, then a name |
| `joel.c` | Prints an ASCII-art logo, then echoes characters typed on the console |
| `joel_2.c` | Reads characters from the console and echoes them back |
| `sneha.c` | Calls `puts` to print a few strings |
| `joel_3.c` | Reads two numbers from the console and adds them |
| `joel_4.c` | Reads a number from the console and prints the Fibonacci sequence up to it |

## Tech stack

- C99 (freestanding), cross-compiled with the Bootlin `powerpc64le-power8` glibc toolchain
- VHDL-2008 (Microwatt) simulated with GHDL and its LLVM backend
- MicroPython (`ports/powerpc`)
- FuseSoC for FPGA builds (for example, Digilent Nexys A7)

## Getting started

These steps were written for Ubuntu (x86-64).

### 1. Clone the repository with its submodules

```sh
git clone --recursive https://github.com/Joel-Dandin/C-Program-On-Microwatt.git /home/$USER/uwatt
cd /home/$USER/uwatt
```

### 2. Install the PowerPC cross-toolchain

> **Note:** You can select `powerpc64le-power8` and `glibc` on [toolchains.bootlin.com](https://toolchains.bootlin.com), or download the stable release directly as shown here.

```sh
wget https://toolchains.bootlin.com/downloads/releases/toolchains/powerpc64le-power8/tarballs/powerpc64le-power8--glibc--stable-2020.02-2.tar.bz2
tar -xvf powerpc64le-power8--glibc--stable-2020.02-2.tar.bz2
export PATH=$PATH:/home/$USER/uwatt/powerpc64le-power8--glibc--stable-2020.02-2/bin
export CROSS_COMPILE=powerpc64le-linux-
```

### 3. Build MicroPython

```sh
cd micropython/ports/powerpc
sudo apt install make
make -j$(nproc)
cd ../../../
```

### 4. Build GHDL from source

Install the dependencies:

```sh
sudo apt install llvm clang gnat zlib1g-dev
```

Install the gnat-4.9 packages that GHDL requires:

```sh
wget http://archive.ubuntu.com/ubuntu/pool/universe/g/gnat-4.9/gnat-4.9-base_4.9.3-3ubuntu5_amd64.deb
wget http://archive.ubuntu.com/ubuntu/pool/universe/g/gnat-4.9/libgnat-4.9_4.9.3-3ubuntu5_amd64.deb
sudo dpkg -i ./gnat-4.9-base_4.9.3-3ubuntu5_amd64.deb
sudo dpkg -i ./libgnat-4.9_4.9.3-3ubuntu5_amd64.deb
```

> **Note:** GHDL v0.37 does not support LLVM 10. If you build v0.37, install an older LLVM version above. The master branch doesn't have this issue.

```sh
cd ghdl
mkdir -p /home/$USER/uwatt/ghdl_build
mkdir build && cd build
../configure --with-llvm-config --prefix=/home/$USER/uwatt/ghdl_build
make
make install
cd ../../
export PATH=$PATH:/home/$USER/uwatt/ghdl_build/bin
```

### 5. Build Microwatt and run MicroPython

```sh
cd microwatt
make
ln -s ../micropython/ports/powerpc/build/firmware.bin main_ram.bin
./core_tb > /dev/null
```

`core_tb` is the simulation test bench. The redirect sends the simulator's log output to `/dev/null`, so only the console output stays on screen.

### 6. Run bare-metal C code

Replace the default Makefile with `Makefile1`. It builds whichever program you pass in `FILE` and links the result as `main_ram.bin`:

```sh
cd hello_world
mv -f Makefile1 Makefile
make
cd ..
./core_tb > /dev/null
```

Run `joel_test.c`, which prints the sum of squares from 1 to 10:

```sh
cd hello_world
make clean
make FILE=joel_test
cd ..
./core_tb > /dev/null
```

Try the other programs in `hello_world/` the same way, for example:

```sh
cd hello_world
make clean
make FILE=sneha
cd ..
./core_tb > /dev/null
```

## Alternative: build the latest upstream versions

To use newer releases instead of the pinned submodules, follow the steps above with these changes:

- Use the 2022.08-1 toolchain:
  ```sh
  wget https://toolchains.bootlin.com/downloads/releases/toolchains/powerpc64le-power8/tarballs/powerpc64le-power8--glibc--stable-2022.08-1.tar.bz2
  tar -xvf powerpc64le-power8--glibc--stable-2022.08-1.tar.bz2
  export PATH=$PATH:/home/$USER/uwatt/powerpc64le-power8--glibc--stable-2022.08-1/bin
  export CROSS_COMPILE=powerpc64le-linux-
  ```
- Clone the repositories directly instead of using the submodules:
  ```sh
  git clone https://github.com/micropython/micropython.git
  git clone https://github.com/ghdl/ghdl.git
  git clone https://github.com/Joel-Dandin/microwatt.git
  ```

## Run on an FPGA

Build the program you want to run. This also produces a `.hex` file:

```sh
cd /home/$USER/uwatt/microwatt/hello_world
make clean
make FILE=joel_test
```

Synthesize and flash with FuseSoC. Point `--ram_init_file` at the `.hex` image you want to load, such as the MicroPython firmware or your program's `.hex`:

```sh
fusesoc run --target=nexys_a7 microwatt --ram_init_file=/home/$USER/uwatt/microwatt/hello_world/joel_test.hex
```

## Project structure

```
.
├── .gitmodules
├── ghdl/           # Submodule: GHDL simulator
├── micropython/    # Submodule: MicroPython (ports/powerpc)
├── microwatt/      # Submodule: Microwatt fork with hello_world/ C programs
├── License.md
└── README.md
```

## License

Released under the GNU General Public License v3.0. See [License.md](License.md). The submodules keep their own licenses.
