# Welcome to the Trust Platform Design Suite Wiki page!

The Trust Platform for CryptoAuthentication™ is a combination of multiple elements to simplify the addition of security to any embedded design.

It combines: A unique secure flow to easily protype various security use cases leveraging Microchip CryptoAuthentication™ device family (ATECC608A / ATSHA204A and future devices) and an optimized secure provisioning flow starting at very small minimum quantities: starting at 10 units!

This platform includes Hardware protyping tools along with a unique design suite to accelerate the prototyping of the most common use cases.

This wiki will guide you through the steps of installing the necessary software packages to get started as quickly as possible

# 1. Installation Instructions

There are two valid installation processes. In both cases, you will end up with the same packages and capabilities. The manual process is giving advanced users a more in depth control on how / where individual packages are installed while the full installer method is intended to users that do not want to get involved with the details.

# 2. Software pre-requisites

Trust Platform Design Suite requires an intel 64 bit platform running either Windows 10 (or newer) or Mac OS X Mojave or newer.

On Microsoft Windows, it also requires the installation of Google Chrome web browser. Internet Explorer and Edge are known to be not supported. On Mac OS X, Apple Safari or Google Chrome are both supported web browser options.

In addition, in order to proceed with the individual prototyping capabilities of the tool, you will need to install one of the Microchip Itegrated Design Environment:

1. [MPLAB X IDE](https://www.microchip.com/mplab/mplab-x-ide)

Also install the [ARM tool chain](https://www.microchip.com/mplab/avr-support/avr-and-arm-toolchains-c-compilers)

2. [Atmel Studio 7](https://www.microchip.com/mplab/avr-support/atmel-studio-7)

Atmel Studio 7 IDE already integrates the ARM tool chain. It does not require to download it separately.

# 3. [Manual installation steps](3.-Manual-Installation-Instructions)

Follow the instructions on the linked page for the manual installation option

# 4. [Full Installer instructions](4.-Installer-Instructions)

# 5. How to get started

The tool has installed a number of packages: html pages, python scripts and Jupyter Notebooks.
This section will provide you an overview on where to go next now that all packages have been installed.

## 5.1 From the packaged installer

In the Windows Start menu, navigate to the `Trust Platform` menu section and click on `Start Here`. it will open a web browser window describing the next steps to start prototyping with the Trust Platform devices. The tool is meant to provide a clear flow to:
1. Select the right device for your application needs
2. Prototype the target use case on actual hardware (through the usage of Jupyter Notebooks and the CryptoAuth Trust Platform development board)
3. Establish the necessary Secret Exchange packet to allow moving from prototyping to secure volume production through Microchip provisioning services.