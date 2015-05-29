# program:realeyes-hog-opencl
## program.species:hog

Validated compilation by the community:
* Ubuntu 14.04 32/Ubuntu 14.04 32/ARM-MALI/GCC 4.9 (Samsung Chromebook 2)
* Linux 32 / Linux 32/ARM-MALI/GCC 4.9 (Odroid)
* Windows 7 64/Windows 7 64/Intel GPU 4400/Microsoft Visual Studio compiler 18.00
* Windows 7 64/Windows 7 64/Intel/Intel compiler 2015

Failed to compile:
* Ubuntu 14.04 64/Ubuntu 14.04 64/Intel-GPU OpenCV/GCC 4.9 (Lenovo x240)
* Ubuntu 14.04 64/Ubuntu 14.04 64/Intel-GPU OpenCV/LLVM 3.6.0 (Lenovo x240)
* Windows 7 64/Windows 7 64/Intel-4400/LLVM 3.6.0 (Lenovo x240) (does not yet support various try/catch)

Experienced some issues installing OpenCV drivers for Android and on Win/Linux platform for cross-compiling
Should use C++11 standard. Flag is -std=c+11

Uses TBB

Any CK jpeg dataset can be used with this program
