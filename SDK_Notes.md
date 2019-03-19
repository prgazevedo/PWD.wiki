# Notes on the setup of open source SDK for RAK5205

1. Run Zephyr configurations from here: https://docs.zephyrproject.org/1.13.0/getting_started/installation_mac.html and https://docs.zephyrproject.org/latest/getting_started/toolchain_3rd_party_x_compilers.html
2. Had to install some additional packages:
  1. brew install cmake ninja gperf ccache dfu-util qemu dtc python3
  1.  pip3 install west
  2. west init zephyrproject
  3. cd zephyrproject/
  4. west update
  5. source zephyr-env.sh
  6. brew install npm
  7. sudo npm install --global xpm
  8. xpm install --global @gnu-mcu-eclipse/arm-none-eabi-gcc
  Ok now gcc for arm is installed
2. Download eclipse mcu from: https://github.com/gnu-mcu-eclipse/org.eclipse.epp.packages/releases
3. TODO: make it work: https://gnu-mcu-eclipse.github.io/tutorials/hello-arm/
4. Run a c program for a arm cortex: https://jacobmossberg.se/posts/2018/08/11/run-c-program-bare-metal-on-arm-cortex-m3.html#building

# Notes on the setup of proprietary SDK for RAK5205
```
CoIDE is no longer supported and does not compile the code so we must use Keil MDK

```
1. Install Keil Microvision MDK: http://www.keil.com/products/arm/mdk.asp
2. Install gitDesktop for windows https://desktop.github.com/
2. Clone or Download: https://github.com/RAKWireless/RAK5205-WisTrio-LoRa.git
2. Open Keil project file at: https://github.com/RAKWireless/RAK5205-WisTrio-LoRa/tree/master/demo/Keil/RAK811/RAK811.uvprojx
3. Build for RAK5205_HF (HF is High Frequency: EU868) - build should show no errors
