# Implementing a New Actuator

The following example creates a relay switch with on/off command and control support.

Your actuator class must inherit from ActuatorBase.

    // Relay.cs
    namespace Glovebox.IO.Components.Actuators
    {
        public class Relay: ActuatorBase
        {
        }
    }

### Implement the Abstract Class

Next right mouse click on ActuatorBase to Implement the Abstract Class.

    // Relay.cs    
    using Glovebox.IoT.Base;
    using Glovebox.IoT.Command;
    using System;
    
    namespace Glovebox.IO.Components.Actuators
    {
        public class Relay : ActuatorBase
        {
            public Relay(int pinNumber, string name) 
                : base(name, "relay")
            {
            }
    
            public override void Action(IotAction action)
            {
                throw new NotImplementedException();
            }
    
            protected override void ActuatorCleanup()
            {
                throw new NotImplementedException();
            }
        }
    }



### Implement the class constructor and cleanup

The ActuatorBase base constructor requires

1. **Name** - This is a unique name that you can use to identify a actuator from the command and control service.
2. **Actuator Type** - arbitrary/sensible type for the actuator.  For now not used.

Example

    // Relay.cs
    using Glovebox.IoT.Base;
    using Glovebox.IoT.Command;
    using System;
    using Windows.Devices.Gpio;
    
    namespace Glovebox.IO.Components.Actuators
    {
        public class Relay : ActuatorBase
        {
            GpioController gpio = GpioController.GetDefault();
            GpioPin pin;
    
            public Relay(int pinNumber, string name) 
                : base(name, "relay")
            {
                pin = gpio.OpenPin((int)pinNumber, GpioSharingMode.Exclusive);
                pin.SetDriveMode(GpioPinDriveMode.Output);
                pin.Write(GpioPinValue.Low);
            }
    
            public override void Action(IotAction action)
            {
                throw new NotImplementedException();
            }
    
            protected override void ActuatorCleanup()
            {
                pin.Dispose();
            }
        }
    }



### Implement Command and Control

See the Lab Guide Appendix for information on sending a command via MQTT.


    public override void Action(IotAction action)
    {
        switch (action.cmd)
        {
            case "on":
                pin.Write(GpioPinValue.High);
                break;
            case "off":
                pin.Write(GpioPinValue.Low);
                break;
        }
    }

### The Completed Relay Class

    // Relay.cs
    using Glovebox.IoT.Base;
    using Glovebox.IoT.Command;
    using System;
    using Windows.Devices.Gpio;
    
    namespace Glovebox.IO.Components.Actuators
    {
        public class Relay : ActuatorBase
        {
            GpioController gpio = GpioController.GetDefault();
            GpioPin pin;
    
            public Relay(int pinNumber, string name)
                : base(name, "relay")
            {
                pin = gpio.OpenPin((int)pinNumber, GpioSharingMode.Exclusive);
                pin.SetDriveMode(GpioPinDriveMode.Output);
                pin.Write(GpioPinValue.Low);
            }
    
            public override void Action(IotAction action)
            {
                switch (action.cmd)
                {
                    case "on":
                        pin.Write(GpioPinValue.High);
                        break;
                    case "off":
                        pin.Write(GpioPinValue.Low);
                        break;
                }
            }
    
            protected override void ActuatorCleanup()
            {
                pin.Dispose();
            }
        }
    }



### Coder Friendly Relay Class

This version adds an Actions enumeration to make it more developer friendly.

    // Relay.cs
    using Glovebox.IoT.Base;
    using Glovebox.IoT.Command;
    using System;
    using Windows.Devices.Gpio;
    
    namespace Glovebox.IO.Components.Actuators
    {
        public class Relay : ActuatorBase
        {
            GpioController gpio = GpioController.GetDefault();
            GpioPin pin;
            public enum Actions
            {
                On, Off
            }
    
            public Relay(int pinNumber, string name)
                : base(name, "relay")
            {
                pin = gpio.OpenPin((int)pinNumber, GpioSharingMode.Exclusive);
                pin.SetDriveMode(GpioPinDriveMode.Output);
                pin.Write(GpioPinValue.Low);
            }
    
            public void Action(Actions action)
            {
                switch (action)
                {
                    case Actions.On:
                        On();
                        break;
                    case Actions.Off:
                        Off();
                        break;
                    default:
                        break;
                }
            }
    
            public override void Action(IotAction action)
            {
                switch (action.cmd)
                {
                    case "on":
                        On();
                        break;
                    case "off":
                        Off();
                        break;
                }
            }
    
            public void On()
            {
                pin.Write(GpioPinValue.High);
            }
    
            public void Off()
            {
                pin.Write(GpioPinValue.Low);
            }
    
            protected override void ActuatorCleanup()
            {
                pin.Dispose();
            }
        }
    }



### Using your newly created actuator

This example uses the Light Dependent Resistor Sensor to determine the light levels.  Depending on the light level, the Relay will be turned on or off.  The relay could be controlling a light.

When you reference a pin on the Netduino in your code it is important to use the **SecretLabs.NETMF.Hardware.NetduinoPlus** namespace not the Microsoft.SPOT.Hardware.Cpu.Pin which (unfortunately) is the Visual Studio default.

	// MakerDen.cs    
	using Glovebox.Adafruit.Mini8x8Matrix;
    using Glovebox.IO.Components;
    using Glovebox.IO.Components.Actuators;
    using Glovebox.IO.Components.Sensors;
    using Glovebox.IoT;
    using System.Threading;
    
    namespace MakerDen
    {
        public class MakerDen : IoTServices
        {
            public MakerDen() : base(false) { } // if Explorer Hat installed set : base(true)
    
            public void Main()
            {
                using (SensorLight light = new SensorLight(adc, Timeout.Infinite, "light01"))
                using (Relay relay = new Relay(18, "relay01"))
                {
                    while (true)
                    {
                        if (light.Current < 70)
                        {
                            relay.On();
                        }
                        else
                        {
                            relay.Off();
                        }
                        Util.Delay(500);
                    }
                }
            }  // End of Main()
        }
    }
