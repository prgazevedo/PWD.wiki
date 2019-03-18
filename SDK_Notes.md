# Notes on the setup of SDK for RAK5205

1. Run Zephyr configurations from here: https://docs.zephyrproject.org/1.13.0/getting_started/installation_mac.html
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
