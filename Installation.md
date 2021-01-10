Start by installing __Raspberry Pi OS Lite__ onto your Raspberry Pi, you can get this from [here](https://www.raspberrypi.org/software/operating-systems/).

SSH into your Raspberry Pi.

Start by installing the required programs you need to build and install OpenJVS.

```bash
sudo apt update
sudo apt install -y git build-essential evtest cmake
```

Clone and install OpenJVS.

```bash
git clone https://github.com/OpenJVS/OpenJVS
```