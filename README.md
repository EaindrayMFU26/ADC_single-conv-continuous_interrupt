# ADC continuous mode with an interrupt

Runs the ADC in continuous mode and lets the end-of-conversion interrupt store each result, so the main loop
has nothing to do.

| | |
|---|---|
| Board | STM32F407G-DISC1 (STM32F407VG), 168 MHz |
| ADC | ADC1 channel 1, 10-bit, continuous conversion, 480-cycle sampling time, ADC interrupt enabled |
| Pin | PA1 (analog input, 0 to 3.3 V) |
| Tools | STM32CubeIDE, CubeMX 6.14, STM32Cube FW_F4 1.28.2 |

## How it works

`HAL_ADC_Start_IT()` is called once. After every conversion the HAL calls `HAL_ADC_ConvCpltCallback()`, which
saves the result in `adc_value`. The main loop is empty.

## Run it

1. In STM32CubeIDE: File › Import › Existing Projects into Workspace, and select this folder.
2. Connect a voltage between 0 and 3.3 V to PA1.
3. Build, debug, and add `adc_value` to Live Expressions (0 to 1023 for 0 to 3.3 V).

Previous step: [continuous mode with polling](https://github.com/EaindrayMFU26/ADC_single-conv-continuous-mode).
Next step: [three channels with DMA](https://github.com/EaindrayMFU26/ADC_single_continuous_conv_DMA).
