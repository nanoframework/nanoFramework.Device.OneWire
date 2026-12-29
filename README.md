[![.NET nanoFramework, supported by the .NET Foundation](https://raw.githubusercontent.com/nanoframework/.github/main/nf-readme-header.png)](https://nanoframework.net/?ref=readme)

# nanoFramework.Device.OneWire

Talk to 1-Wire® devices from a .NET nanoFramework device using one of its UARTs.

[![Quality Gate](https://sonarcloud.io/api/project_badges/measure?project=nanoframework_nanoFramework.Device.OneWire&metric=alert_status)](https://sonarcloud.io/dashboard?id=nanoframework_nanoFramework.Device.OneWire) [![Reliability](https://sonarcloud.io/api/project_badges/measure?project=nanoframework_nanoFramework.Device.OneWire&metric=reliability_rating)](https://sonarcloud.io/dashboard?id=nanoframework_nanoFramework.Device.OneWire) [![NuGet downloads](https://img.shields.io/nuget/dt/nanoFramework.Device.OneWire?label=downloads)](https://www.nuget.org/packages/nanoFramework.Device.OneWire/) [![Discord](https://img.shields.io/discord/478725473862549535?logo=discord&logoColor=white&label=discord&color=7289DA)](https://discord.gg/gCyBu8T)

**[Documentation](https://docs.nanoframework.net/)** · [Report an issue](https://github.com/nanoframework/Home/issues/new/choose)

## Packages

| Package | What it's for | Stable (main) | Preview (develop) |
|:--|:--|:--|:--|
| [nanoFramework.Device.OneWire](https://www.nuget.org/packages/nanoFramework.Device.OneWire/) | 1-Wire bus host | [![NuGet](https://img.shields.io/nuget/v/nanoFramework.Device.OneWire?label=)](https://www.nuget.org/packages/nanoFramework.Device.OneWire/) [![Build](https://dev.azure.com/nanoframework/nanoFramework.Device.OneWire/_apis/build/status/nanoFramework.Device.OneWire?repoName=nanoframework%2FnanoFramework.Device.OneWire&branchName=main)](https://dev.azure.com/nanoframework/nanoFramework.Device.OneWire/_build/latest?definitionId=15&repoName=nanoframework%2FnanoFramework.Device.OneWire&branchName=main) | [![NuGet](https://img.shields.io/nuget/vpre/nanoFramework.Device.OneWire?label=&color=orange)](https://www.nuget.org/packages/nanoFramework.Device.OneWire/absoluteLatest) [![Build](https://dev.azure.com/nanoframework/nanoFramework.Device.OneWire/_apis/build/status/nanoFramework.Device.OneWire?repoName=nanoframework%2FnanoFramework.Device.OneWire&branchName=develop)](https://dev.azure.com/nanoframework/nanoFramework.Device.OneWire/_build/latest?definitionId=15&repoName=nanoframework%2FnanoFramework.Device.OneWire&branchName=develop) |

> **Firmware:** this library needs a firmware image built with 1-Wire support.

## Quick start

> **ESP32:** configure the UART2 pins before running this code. See ESP32 pin configuration, under Usage.

List the serial numbers of the devices on the bus:

```csharp
using System;
using System.Threading;
using nanoFramework.Device.OneWire;

public class Program
{
    public static void Main()
    {
        using OneWireHost oneWire = new OneWireHost();

        foreach (byte[] device in oneWire.FindAllDevices())
        {
            string serial = "";

            foreach (byte b in device)
            {
                serial += b.ToString("X2");
            }

            Console.WriteLine(serial);
        }

        Thread.Sleep(Timeout.Infinite);
    }
}
```

## Usage

### Wiring and UART

1-Wire® is a communication protocol, property of Maxim Semiconductor. You can read the technical details about it on [this guide](https://www.analog.com/en/resources/technical-articles/guide-to-1wire-communication.html).

The low level implementation of the 1-Wire communication uses a UART to achieve precise timing with the least possible burden on the MCU. For that reason it requires a UART with its RX and TX pins shunted together. Depending on the bus length and impedance it may be required to connect an external pull-up resistor to provide the necessary signalling for 1-Wire communication.

### ESP32 pin configuration

> **Important:** on an ESP32 device it's mandatory to configure the UART2 pins before creating the `OneWireHost`.

To do that, add a reference to [`nanoFramework.Hardware.ESP32`](https://www.nuget.org/packages/nanoFramework.Hardware.Esp32). The code below assigns GPIOs 21 and 22 to UART2. Note that `UART2` is referred to as `COM3` in C#.

```csharp
// Configure pins 21 and 22 to be used in UART2 (that's referred to as COM3)
Configuration.SetPinFunction(21, DeviceFunction.COM3_RX);
Configuration.SetPinFunction(22, DeviceFunction.COM3_TX);
```

On some ESP32 development kits, the pins you're planning to use for UART2 could be used for internal purposes. For example, development kits based on either ESP32-WROOM-32 or ESP32-WROVER-E can have the same pinouts and silkscreen. If the kit is based on ESP32-WROVER-E, GPIOs 17 and 16 are used to address its extended memory (PSRAM) and cannot be used for other purposes, even though they are present as external pins. You can use any other free GPIO pins for UART2 with `Configuration.SetPinFunction`.

For other devices, like STM32 ones, there is no need to configure the GPIO pins. Find in the respective device documentation which UART pins are used for 1-Wire.

### Working with devices

Instantiate the `OneWireHost`. There can be only one instance at a time.

```csharp
OneWireHost oneWire = new OneWireHost();
```

Find the first device on the bus, performing a reset before the search:

```csharp
oneWire.FindFirstDevice(true, false);
```

Write a byte with the value 0x44 to the connected device:

```csharp
oneWire.WriteByte(0x44);
```

Get the serial numbers of all the 1-Wire devices on the bus:

```csharp
var deviceList = oneWire.FindAllDevices();

foreach (byte[] device in deviceList)
{
    string serial = "";

    foreach (byte b in device)
    {
        serial += b.ToString("X2");
    }

    Console.WriteLine(serial);
}
```

See the [1-Wire API reference](https://docs.nanoframework.net/api/nanoFramework.Device.OneWire.html) for details.

[//]: # (BEGIN nf-footer: managed centrally, do not edit in this repo)
---

## Feedback and support

Ask questions and share what you're building on [Discord](https://discord.gg/gCyBu8T). Report bugs and request features in the [issue tracker](https://github.com/nanoframework/Home/issues/new/choose). For commercial support, talk to one of our [engineering partners](https://nanoframework.net/partner-program/?ref=readme).

## Contributing

Contributions are welcome, including first-timers. Start with the [contributing guide](https://docs.nanoframework.net/content/contributing/index.html). Everyone who has contributed is listed in [CONTRIBUTORS](https://github.com/nanoframework/Home/blob/main/CONTRIBUTORS.md).

## Support the project

.NET nanoFramework is maintained by a small team and its community. If it helps you or your company, please consider [sponsoring the project](https://nanoframework.net/support-nanoframework/?ref=readme).

## License

Licensed under the [MIT license](https://github.com/nanoframework/nanoFramework.Device.OneWire/blob/main/LICENSE.md).

## .NET Foundation and Code of Conduct

This project is supported by the [.NET Foundation](https://dotnetfoundation.org) and follows its [Code of Conduct](https://dotnetfoundation.org/code-of-conduct), based on the Contributor Covenant.

[//]: # (END nf-footer)
