# Comake Pi D1Pro Quick Start Guide

## 1. Platform Overview

### 1.1 Comake

[Comake](https://www.comake.online) is a one-stop edge-side AI development service platform providing end-to-end support from selection to mass production. "Comake Pi" is Comake's self-developed physical AI development board series, covering the scenarios from lightweight smart AIoT (1 TOPS) to video edge computing (8 TOPS).

### 1.2 Git Web

[Git Web](https://git.sigmastar.com.cn:9090/user/login) is the code hosting platform provided externally by Sigmastar.

**Platform positioning:**

- **Code distribution**: Publishes SDKs, sample code, tools, and more for users to download and use
- **Issue feedback**: Users can submit problems, suggestions, or technical inquiries through the issue feature

**Account system:**

The [Git Web](https://git.sigmastar.com.cn:9090/user/login) platform's accounts are integrated with the Sigmastar Comake community (`https://www.comake.online`). Users must first register a Comake community account before they can log in to Git Web.

> [!NOTE]
> **Note**: This platform is read-only for external users and **does not support creating personal repositories or directly committing code**.

### 1.3 Comake Pi D1Pro

Comake Pi D1Pro is a development board built around the SigmaStar SSD2366G main control chip. The SoC features a 4-core ARM Cortex-A53 CPU plus a RISC-V co-processor, with 8Gbit DDR4-3200 memory and 64GB eMMC 5.1 onboard. Detailed hardware specifications are listed below.

#### 1.3.1 Development Board Interface Module Diagram

![Comake Pi D1Pro development board interface module diagram](mymedia/demoboard_front.png)

#### 1.3.2 Interface Overview

| Interface (Module) | Name | Specification | Purpose (Peripherals) |
| --- | --- | --- | --- |
| SSD2366G | Main SoC | 4-core ARM Cortex-A53 + RISC-V co-processor, Core/CPU voltage dynamically adjustable | Provides core compute and control capability for the device |
| DDR4 | Memory | 8Gbit DDR4-3200 (Nanya NT5AD512M16C4-JR) | Provides high-speed runtime memory for the SSD2366G SoC |
| eMMC | Storage | 64GB eMMC 5.1 (8bit HS400, 1.8V) | Onboard system and data storage, supports eMMC boot |
| CON1 DC 12V | Power Connector | DC 12V power input | DC power input for the development board (DC 12V power adapter) |
| SW1 | DC Power Switch | Rocker switch | Connects/disconnects the adapter input; all onboard power rails are enabled only after S5 (POC) is pressed |
| S5 POC | POC Power-On Button | Connected to RTC_IO3 | Short press to power on; long press for about 8 seconds to force power off |
| S6 RST | Reset Button | Connected to PM_RESET | Resets the SoC through R125/R129 |
| S7 | Boot Selection DIP Switch | 6-position DIP switch | Selects boot/upgrade mode; for eMMC 8bit boot, position 4 ON (M[3:0]=1010), all others OFF; for forced USB flashing, positions 3 and 4 ON (M[3:0]=1000) |
| CON8 ARM | CPU Debug UART Interface | ARM debug serial port, TTL level, baud rate 1500000 | Standard debug serial port for low-level firmware flashing, debugging, and logging (SGS Debug Tool board, Windows PC) |
| CON9 RISC-V | RISC-V Debug UART Interface | RISC-V debug serial port | RISC-V core debugging and log output |
| J3 JTAG | JTAG Interface | ARM EJ JTAG | ARM core debugging |
| CONG1 | Gigabit Ethernet Port | RJ45 interface, supports 10 / 100 / 1000Mbps auto-negotiation | Connects to the network, supports network communication and TFTP upgrade (Ethernet cable) |
| CONR1 | Fast Ethernet Port | RJ45 interface | Connects to the network, supports 100Mbps network communication (Ethernet cable) |
| CONU1 | USB2.0 Type-C Interface | Type-C 16P, connected to SoC USB2.0 P0 | Device mode for firmware flashing, or Host mode for a USB drive (USB cable, USB drive); Device mode by default |
| CONU2 | USB3.0 Type-C Interface | Type-C 24P, connected to USB2.0 P1 and the USB3.0 SuperSpeed pair | Connects high-speed USB peripherals (USB cable); Host mode by default |
| CONP1 PCIe | PCIe Interface | PCIe x4 physical slot (x1 in practice) | Connects PCIe devices for high-speed peripheral expansion (PCIe expansion card) |
| M5 | 80P Socket | 80-pin expansion socket, routes MIPI TX, PM_I2C, reset, and 1.8V / 3.3V / 5V_PERI | Reserved for a MIPI-to-HDMI daughter board |
| M6 HSPB | Expansion Socket | 40P expansion socket, routes HSPB (GPIOG_00~25), 1.8V level | Routes signals such as GPIO for peripheral expansion (expansion module) |
| M7 HSADB | Expansion Socket | 40P expansion socket, routes HSADB (GPIOF_01~20), 3.3V level | Routes signals such as GPIO for peripheral expansion (expansion module) |
| CON4 MIPI | MIPI Panel Interface | 40-pin FPC (0.5mm, top contact) | Connects a MIPI panel for display output (FPC flat cable, MIPI panel) |
| CON5 | Touch Screen Interface | 6-pin FPC touch screen interface | Connects a touch screen for touch input and UI interaction (FPC flat cable, touch screen) |
| J1 MIPI Sensor | MIPI Sensor Interface | 36-pin FPC (0.5mm, bottom contact), supports 2-lane MIPI RX | Connects a camera for image capture (FPC flat cable, camera) |
| MIC1 | Microphone Interface | 2.0mm 2-pin analog microphone interface | Captures audio signals into the system (microphone) |
| SPK_R1 | Speaker Interface | 2.0mm 2-pin speaker interface, 4Ω recommended, driven by CS8138S (UA1) amplifier | Outputs audio to drive the speaker (speaker) |
| CON10~CON13 | CAN Interfaces | 4x isolated CAN, TPT71044 transceivers, 3-pin terminal: 1=H, 2=L, 3=GNDI | Industrial CAN bus communication |
| CON14/CON15 | RS485 Interfaces | 2x isolated RS485, TPT7481 transceivers, 3-pin terminal: 1=A, 2=B, 3=GNDI, direction controlled by RTS | Industrial RS485 bus communication |
| CON19 RS232 | RS232 Interface | DB9 male: 2=RXD, 3=TXD, 5=GND, converted by TPT3232, non-isolated | Serial communication |
| CON16~CON18 | DAC Output Interfaces | DAC8760 (16bit), isolated by TPT7641; CON16 is 4-20mA current output, CON17 is HART, CON18 is voltage output | Analog output (industrial control) |
| JP1/JP3 GND | Test Pin Headers | GND test points | Testing and debugging |

---

## 2. Preparation

### 2.1 Install Docker

**Step 1: Install dependencies**

    sudo apt-get update && sudo apt-get install -y qemu-user-static binfmt-support docker.io

**Step 2: Verify aarch64 cross-architecture support**

    update-binfmts --display | grep "aarch64"

Expected output:

    qemu-aarch64 (enabled):
     interpreter = /usr/libexec/qemu-binfmt/aarch64-binfmt-P

If not enabled, run:

    sudo update-binfmts --enable

**Step 3: Configure Docker user permissions (root users can skip)**

Add the current user to the `docker` group so `sudo` is not required for every `docker` command:

    sudo usermod -aG docker $USER

> **Note**: After running the command above, log in again or run `newgrp docker` for the change to take effect.

### 2.2 Obtain Git Download Credentials

After registering an account on the [Comake community](https://www.comake.online), visit the [Comake User Center](https://www.comake.online/account) and note the following information for Git authentication:

- Email: the email used to register your Comake account

    ![Register email](mymedia/login_en.png)

- Token: generated by clicking the "Get Download Credentials" button on the "HTTP Credentials" page

    ![Get download credentials](mymedia/git-key_en.png)

### 2.3 Configure the Git Environment

1. Write the Git download credentials into your local `.netrc` file (so Git authenticates automatically without entering a username and password each time):

        echo "machine git.sigmastar.com.cn login <email> password <Token>" >> ~/.netrc
        chmod 600 ~/.netrc

    Example:

    ![Example of writing download credentials to the local .netrc file](mymedia/gitweb-key-example.png)

2. Install the `repo` multi-repository management tool (the download script uses it to fetch the SDK source code):

        sudo wget https://mirrors.tuna.tsinghua.edu.cn/git/git-repo -O /usr/bin/repo
        sudo chmod a+x /usr/bin/repo

3. Set the Git global username and email:

        git config --global user.name "your username"
        git config --global user.email "your email"

---

## 3. Download the SDK

### 3.1 Clone the Download Script

```bash
git clone -b D1Pro https://git.sigmastar.com.cn:9090/sigmastar/download_scripts.git
cd download_scripts
```

### 3.2 Linux SDK

The Linux SDK provides a streamlined 64-bit Linux system (no desktop), suitable for productization deployment, resource-constrained scenarios, or cases where a graphical interface is not needed. The Linux SDK also supports directly downloading precompiled firmware images, with no local compilation required.

**Quick start:**

```bash
# One-click download of all resources (Docker image, toolchain, SDK, toolset, etc.)
bash D1Pro_linux_setup.sh all
```

Directory structure after running `all`:

```
.
├── D1Pro_linux_setup.sh
├── docker_versions.yaml
├── docs/                # Documentation
├── hw_ref_design/       # Hardware reference design
├── image/               # Precompiled firmware image (images.tar.gz)
├── sgs_model_zoo/       # Algorithm model library
├── SourceCode/          # SDK source code (see Chapter 4)
│   ├── ipl/
│   ├── boot/
│   ├── tf-a/
│   ├── optee/
│   ├── kernel/
│   ├── sdk/
│   ├── project/
│   ├── rtos/
│   └── riscv/
└── tools/               # SDK toolset
    ├── BWLATool/
    ├── CalibrationTool/
    ├── EmmcTool/
    ├── FlashTool/
    ├── GenScalerTbl/
    ├── MakeBin/
    ├── PQTool/
    ├── SystemTool/
    ├── ToolChain/        # Cross-compilation toolchain
    ├── UsbDevelopTool/
    └── ...
```

**Command reference:**

| Command | Description |
|---------|-------------|
| `bash D1Pro_linux_setup.sh list_version` | View available release version numbers |
| `bash D1Pro_linux_setup.sh all` | Download all resources of the latest release version in one step |
| `bash D1Pro_linux_setup.sh all <version>` | Download all resources of a specified release version in one step |
| `bash D1Pro_linux_setup.sh docker` | Download the latest release version of the Docker image |
| `bash D1Pro_linux_setup.sh docker <version>` | Download a specified release version of the Docker image |
| `bash D1Pro_linux_setup.sh sdk_toolchains` | Download the cross-compilation toolchain |
| `bash D1Pro_linux_setup.sh sdk` | Download the latest release version of the SDK source code |
| `bash D1Pro_linux_setup.sh sdk <version>` | Download a specified release version of the SDK source code |
| `bash D1Pro_linux_setup.sh image` | Download the latest release version of the flashing firmware |
| `bash D1Pro_linux_setup.sh image <version>` | Download a specified release version of the flashing firmware |
| `bash D1Pro_linux_setup.sh list_tools` | View the list of available tools |
| `bash D1Pro_linux_setup.sh tools` | Download all tools |
| `bash D1Pro_linux_setup.sh tools <tool_name>` | Download a single tool |
| `bash D1Pro_linux_setup.sh model_zoo` | Download the latest release version of the algorithm model library |
| `bash D1Pro_linux_setup.sh model_zoo <version>` | Download a specified release version of the algorithm model library |
| `bash D1Pro_linux_setup.sh docs` | Download the latest release version of the documentation |
| `bash D1Pro_linux_setup.sh docs <version>` | Download a specified release version of the documentation |
| `bash D1Pro_linux_setup.sh hw_ref_design` | Download hardware reference design materials |
| `bash D1Pro_linux_setup.sh build_image` | Build the system image using the Docker image of the corresponding SDK release version |
| `bash D1Pro_linux_setup.sh build_image <version>` | Build the system image using the Docker image of a specified SDK release version |

**Using the `latest` Parameter:**

Pass `latest` as `<version>` to fetch the latest code under development instead of a pinned release version:

| Command | `latest` behavior |
|---------|-------------------|
| `bash D1Pro_linux_setup.sh all latest` | Download all of the latest resources in one step |
| `bash D1Pro_linux_setup.sh docker latest` | Download the latest Docker image |
| `bash D1Pro_linux_setup.sh sdk latest` | Download the latest SDK source code |
| `bash D1Pro_linux_setup.sh image latest` | Download the latest release version of the flashing firmware (equivalent to omitting `<version>`) |
| `bash D1Pro_linux_setup.sh model_zoo latest` | Download the latest algorithm model library |
| `bash D1Pro_linux_setup.sh docs latest` | Download the latest release version of the documentation (equivalent to omitting `<version>`) |
| `bash D1Pro_linux_setup.sh build_image latest` | Build the system image using the latest Docker image |

---

## 4. SDK Directory Structure

After the download completes, the `SourceCode/` directory structure is as follows:

```
SourceCode/
├── ipl/                 # IPL first-stage bootloader
│   ├── arch/            #   Boot code for each chip
│   ├── common/          #   Common functionality code
│   ├── configs/         #   Project configuration files
│   ├── drivers/         #   Peripheral drivers
│   └── include/         #   Header files
│
├── boot/                # U-Boot bootloader
│   ├── arch/            #   Architecture-related code (ARM)
│   ├── board/           #   Board support (SigmaStar platform)
│   ├── cmd/             #   U-Boot command implementations (including the estar system upgrade command)
│   ├── configs/         #   Board default configuration files (pceres_comake_d1pro_emmc_arm64_defconfig)
│   ├── drivers/         #   Peripheral drivers (USB, MMC, NET, etc.)
│   ├── dts/             #   Device tree source files
│   ├── include/         #   Header files
│   ├── tools/           #   Helper tools
│   └── Makefile         #   U-Boot build entry point
│
├── tf-a/                # ARM Trusted Firmware, secure boot firmware
│   ├── bl1/bl2/bl31/bl32/  #   Firmware for each boot stage
│   ├── common/          #   Common code
│   ├── drivers/         #   Drivers
│   ├── fdts/            #   Device trees
│   └── include/         #   Header files
│
├── optee/               # OP-TEE secure execution environment
│   ├── optee_os/        #   Trusted OS kernel
│   ├── optee_client/    #   Client library
│   ├── optee_examples/  #   Sample TA applications
│   └── optee_test/      #   Test suite
│
├── kernel/              # Linux kernel
│   ├── arch/arm64/      #   ARM64 architecture code (dts/sgs/pceres-comake-d1pro.dts)
│   ├── drivers/         #   Kernel drivers
│   ├── include/         #   Kernel header files
│   ├── net/             #   Network protocol stack
│   ├── sound/           #   Audio subsystem
│   └── Makefile         #   Kernel build entry point
│
├── sdk/                 # Core media SDK
│   ├── driver/          #   Multimedia drivers and SensorDriver
│   ├── linux/           #   User-space libraries (Linux-related code of the MI SDK)
│   └── verify/          #   Sample code and test programs
│       ├── common/          #   Common components for sample_code
│       ├── prebuild_libs/   #   Third-party libraries required by some sample_code
│       ├── sample_code/     #   Demo code
│       └── release_feature/ #   Release feature demos (dla, etc.)
│
├── project/             # Build project entry point
│   ├── board/           #   Board configuration (pceres)
│   ├── configs/         #   defconfig configuration files
│   ├── image/           #   Image packaging scripts and output
│   ├── kbuild/          #   Kernel build integration
│   ├── release/         #   Release output (SDK libraries and header files)
│   ├── scripts/         #   Project scripts
│   ├── tools/           #   Debugging tools (iqtool, etc.)
│   └── makefile         #   Top-level Makefile (build entry point)
│
├── rtos/                # RTOS system source code (RISC-V core, normal mode)
│   └── proj/            #   Project (sc: application/driver/middleware/system)
│
└── riscv/               # RISC-V core TCM mode system source code
    └── pm_riscv/        #   Power management firmware (Makefile/make/source)
```

---

## 5. Building Firmware

After the download completes, use the script to build with one click:

### 5.1 Linux SDK

```bash
# Build the 64-bit Linux system image
bash D1Pro_linux_setup.sh build_image

# Build the 32-bit Linux system image
bash D1Pro_linux_setup.sh build_image --arch arm32
```

The `USB_UPGRADE_UFU.bin` generated in the `SourceCode/project/image/output/images` directory is the USB upgrade package. See [Firmware Upgrade](#6-firmware-upgrade) for how to create and use it.

---

## 6. Firmware Upgrade

### 6.1 Hardware Wiring

![Development board hardware wiring diagram](mymedia/Peripheral.jpg)

1. Connect the board's CON1 DC 12V power connector to a DC 12V power adapter.
2. Connect one end of the USB cable to the board's CONU1 USB2.0 Type-C port and the other end to the PC (CONU1 corresponds to USB2.0 P0 and supports Device-mode flashing).
3. Connect the MIPI panel FPC flat cable to the board's CON4 MIPI panel interface.
4. Connect a network cable to the board's CONG1 Gigabit Ethernet port, making sure the board and the PC are on the same subnet.

### 6.2 Serial Connection

The serial port is the basic debugging method for embedded development. It can be used when there is no network or when the system has not yet booted. The example below uses MobaXterm:

1. Connect the board's CON8 CPU Debug UART interface to the SGS Debug Tool board, and connect the board's Type-A USB port to Windows.

    ![Serial connection diagram](mymedia/connection.jpg)

2. Open MobaXterm, click Session and then Serial. Choose the Serial Port according to the Device Manager (e.g., COM5), set Speed (bps) to 1500000, and click OK to open the serial connection.

    ![MobaXterm serial configuration](mymedia/mobaxterm.png)

> **Note**: The D1Pro debug serial port baud rate is 1500000. Select the appropriate value accordingly; the screenshot above is for reference only.

### 6.3 Enter USB Upgrade Mode

Depending on the current state of the eMMC, choose the corresponding method to put the board into USB upgrade mode:

- **Blank-chip upgrade**: The eMMC is in its factory-blank state, or firmware such as U-Boot has been completely erased. The board is in USB upgrade mode by default; simply connect the USB cable to the CONU1 USB2.0 Type-C port (blank-chip upgrade supports port0 only), and the PC will recognize a USB storage device.

- **Non-blank-chip upgrade**: A runnable U-Boot already exists on the eMMC.

    1. Open the serial console and connect the SGS Debug Tool board to the board's CON8 CPU Debug UART interface (baud rate 1500000).
    2. Power on the board, enter U-Boot, and type `ufu` to enter USB upgrade mode.

- **Forced upgrade**: Set positions 3 and 4 of the S7 boot selection DIP switch to ON (M[3:0]=1000). After power-on, the board is forced into USB flashing mode, which can be used for forced upgrade and recovery in abnormal states. After the upgrade completes, set position 4 of S7 back to ON (M[3:0]=1010) and power-cycle the board before normal use.

### 6.4 Full Firmware Package Upgrade

The USB upgrade package must be generated in the `SourceCode/project` directory: first run `make image` and make sure it compiles successfully, then generate the package with `make image-usb-factory` or the script `./image/makefiletools/script/make_usb_factory_sgs.sh -f`. The output is `SourceCode/project/image/output/images/Usb_Ufu_Upgrade/USB_UPGRADE_UFU.bin`.

Open "USB Factory Tool.exe", select `USB_UPGRADE_UFU.bin`, wait until all connected devices are recognized, and click "start" to perform the full package upgrade.

![Full firmware package upgrade](mymedia/usb-5.png)

### 6.5 Single-Partition Upgrade

1. Do not pass the `-f` parameter when creating the upgrade package (or enter N at the `Full or Optional Upgrade ? (Y/N)` prompt when running the script), and select the partitions to upgrade as prompted.

2. Open "USB Factory Tool.exe", select the upgrade package, and click "start" to upgrade the selected partitions.

3. To upgrade only specific devices in a multi-device scenario, switch the upgrade mode to **Manual**, select the devices, and then click "start".

    ![Single-partition upgrade](mymedia/usb-7.png)

### 6.6 Verification

**Linux SDK:** After the upgrade completes, keep the serial terminal connected (baud rate 1500000) and power-cycle or reset the board. The serial output shows the U-Boot and Kernel logs in sequence and finally enters Linux user space, indicating the upgrade succeeded.

> At this point, you have successfully run through the complete development workflow of the Comake Pi D1Pro.

---

## 7. Git Web Platform Usage Guide

### 7.1 Log In to Git Web

1. Open a browser and visit [Git Web](https://git.sigmastar.com.cn:9090/user/login)

2. Enter your login credentials

    ![Git Web login](mymedia/gitweb-login_en.png)

    - **Username**: the email used to register your Comake account
    - **Password**: your Comake community account password

3. Click the "Log In" button

> If login fails, confirm that your Comake community account is activated and that the username and password are entered correctly.

### 7.2 Browse Repositories

After logging in, click "Explore" in the top navigation bar to view all publicly available repositories. You can also search for a repository name directly in the search bar.

On the repository page you can view:

- File directory and contents
- Commit history
- Tags and Releases
- Branch list

### 7.3 Clone a Repository

On the repository page, click the "Copy URL" button to copy the HTTPS address:

```bash
git clone https://git.sigmastar.com.cn:9090/<namespace>/<repo-name>.git
```

After running it, enter your login credentials:

- **Username**: your Comake community registration email
- **Password**: your Comake community account password

### 7.4 Download an Archive

If you prefer not to use the Git command line, you can download the code archive directly: go to the repository page, click "...", then choose Download ZIP or Download TAR.GZ.

![Download source archive](mymedia/gitweb-download_en.png)

### 7.5 Update Local Code

When a repository on the platform is updated, run the following in your local repository directory:

```bash
git pull
```

### 7.6 Submit Feedback (Issues)

Issues are your channel for reporting problems to the Sigmastar technical team. You can submit via issues:

- **Bug reports**: Errors in code or documentation
- **Feature suggestions**: Features you would like added or improved
- **Technical inquiries**: Technical problems encountered during use

#### 7.6.1 Create an Issue

1. Log in and go to the target repository
2. Click the "Issues" tab at the top
3. Click "New Issue"

    ![Create an issue](mymedia/gitweb-issue-1_en.png)

4. Fill in the issue

    - **Title**: A brief summary of the problem (e.g., "XXX sample fails to compile on Linux")
    - **Description**: A detailed description of the problem (refer to the template below)

5. Click the "Create Issue" confirmation button

    ![Fill in the issue](mymedia/gitweb-issue-2_en.png)

#### 7.6.2 Issue Description Template

We recommend filling in the following template so the technical team can quickly locate and address the problem:

```markdown
### Issue Type
<!-- Please choose: Bug report / Feature suggestion / Technical inquiry -->

### Environment Information
- Operating system:
- Code version / Tag:
- Toolchain version (if applicable):

### Problem Description
<!-- Please describe the problem you encountered in detail -->

### Steps to Reproduce (required for Bugs)
1.
2.
3.

### Expected Behavior
<!-- Describe the correct behavior you expect -->

### Actual Behavior
<!-- Describe the behavior you actually observed -->

### Additional Information
<!-- You may attach logs, screenshots, command-line output, etc. -->
```

#### 7.6.3 Tracking Issue Progress

After submitting an issue, you can:

- Communicate with Sigmastar technical staff via comments on the issue page
- When the issue is marked "Closed," it means the problem has been resolved
