# RGBW I²C Driver

A C99 driver for an RGBW LED controller. It initializes the controller, sets color and brightness, and enables or disables individual channels. The driver core uses a separate I²C interface so the logic can be tested on a host with a mock bus.

The project includes CMake targets for host tests and for the driver library used in Cortex-M0 builds. The host tests use [Check](https://libcheck.github.io/check/) and run in [GitHub Actions](https://github.com/samfrompizza/rgbw-driver-i2c/actions).

## Host tests

Install GCC, CMake, `pkg-config` and the Check development library. Then run:

```sh
cmake -S . -B build -DBUILD_HOST_TESTS=ON -DBUILD_CORTEX_M0=OFF
cmake --build build
ctest --test-dir build --output-on-failure
```

## Layout

```text
.
├── .github/workflows     # CI
├── driver/               # RGBW driver core
├── i2c-api/              # I2C interface
├── tests/                # unit tests and mock bus
├── CMakeLists.txt        # build configuration
└── README.md
```

## Cortex-M0 target

Use your ARM toolchain file when building for the target hardware. Supply the board-specific I²C implementation when linking the library into an application.

```sh
cmake -S . -B build-m0 -DCMAKE_TOOLCHAIN_FILE=/path/to/arm-toolchain.cmake \
  -DBUILD_HOST_TESTS=OFF -DBUILD_CORTEX_M0=ON
cmake --build build-m0 --target rgbw_driver_cortex_m0
```

## Example

```c
#include "driver/rgbw-driver.h"

int main(void)
{
    I2C_Error_t status;

    status = RGBW_Init(I2C_CH1);
    if (status != I2C_ERR_SUCCESS) {
        return -1;
    }

    status = RGBW_SetRGB(255, 0, 0);
    if (status != I2C_ERR_SUCCESS) {
        return -1;
    }

    status = RGBW_SetChannelEnable(RGBW_CH_RED, 1);
    if (status != I2C_ERR_SUCCESS) {
        return -1;
    }

    return 0;
}
```
