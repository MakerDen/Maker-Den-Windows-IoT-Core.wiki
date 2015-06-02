#Code samples yet to be migrated from .NET Micro Framework - but will give you an idea how things work.


# Creating Sensors and Actuators

Be sure to check out the sensors and actuators that have been implemented in the Glovebox.IO.Components project.  See the Sensors and Actuators folders, all the code is provided to help you understand how things work.

## Creating a Sensor


### Inheriting from SensorBase

Your sensor class must inherit from SensorBase.  


    using Glovebox.IoT.Base;
    
    namespace Glovebox.IO.Components.Sensors
    {
        public class SensorLight : SensorBase
        {
        }
    }



### Implement the Abstract Class

Next right mouse click on SensorLight to Implement the Abstract Class.


    using System;
    using Glovebox.IoT.Base;
    
    namespace Glovebox.IO.Components.Sensors
    {
        public class SensorLight : SensorBase
        {
            public override double Current
            {
                get
                {
                    throw new NotImplementedException();
                }
            }
    
            protected override string GeoLocation()
            {
                throw new NotImplementedException();
            }
    
            protected override void Measure(double[] value)
            {
                throw new NotImplementedException();
            }
    
            protected override void SensorCleanup()
            {
                throw new NotImplementedException();
            }
        }
    }


### Initialise the Sensor Base Constructor

Add a Sensor Constructor and initialise the SensorBase Base constructor.  

The SensorBase base constructor requires

1. **Sensor Type** - arbitrary/sensible type for the sensor.  The value is published alongside the sensor reading to provide some type information.
2. **Sensor Unit** - arbitrary/sensible measurement unit for the sensor.  Example p for percentage, n for numeric etc.  The unit is published alongside the sensor reading to provide some unit information.
3. **Values Per Sample** - Defines how many values will be collected per reading.  Most sensors generate only one value per sample.  But there are sensors that generate more data.  For example a sensor that sensors both temperature and humidity.
4. **Sample Rate in Milliseconds** - how often to take a sensor reading.
5. **Name** - This is a unique name that you can use to identify a sensor from the command and control service.


    using Glovebox.IO.Components.Converters;
    using Glovebox.IO.Components.Drivers;
    using Glovebox.IoT.Base;
    using System;
    using UnitsNet;
    using UnitsNet.Units;
    
    namespace Glovebox.IO.Components.Sensors
    {
        public class SensorLight : SensorBase
        {
            LDR ldr;
    
            public SensorLightV1(ADS1015 adc, int SampleRateMilliseconds, string name)
                : base("light", "p", ValuesPerSample.One, SampleRateMilliseconds, name)
            {
                ldr = new LDR(adc, ADS1015.Channel.A3, ADS1015.Gain.Volt5, ElectricPotential.From(5, ElectricPotentialUnit.Volt));
    
                StartMeasuring();
            }
    
            public override double Current
            {
                get
                {
                    throw new NotImplementedException();
                }
            }
    
            protected override string GeoLocation()
            {
                throw new NotImplementedException();
            }
    
            protected override void Measure(double[] value)
            {
                throw new NotImplementedException();
            }
    
            protected override void SensorCleanup()
            {
                throw new NotImplementedException();
            }
        }
    }



### Implement the sensor logic

Implement the abstract methods and properties for the Sensor class.
    
    using Glovebox.IO.Components.Converters;
    using Glovebox.IO.Components.Drivers;
    using Glovebox.IoT.Base;
    using System;
    using UnitsNet;
    using UnitsNet.Units;
    
    namespace Glovebox.IO.Components.Sensors
    {
        public class SensorLight : SensorBase
        {
            LDR ldr;
    
            public SensorLight(ADS1015 adc, int SampleRateMilliseconds, string name)
                : base("light", "p", ValuesPerSample.One, SampleRateMilliseconds, name)
            {
                ldr = new LDR(adc, ADS1015.Channel.A3, ADS1015.Gain.Volt5, ElectricPotential.From(5, ElectricPotentialUnit.Volt));
    
                StartMeasuring();
            }
    
            public override double Current
            {
                get
                {
                    return ldr.Measure();
                }
            }
    
            protected override string GeoLocation()
            {
                return string.Empty;
            }
    
            protected override void Measure(double[] value)
            {
                value[0] = ldr.Measure();
            }
    
            protected override void SensorCleanup()
            {
            }
        }
    }



### Using your newly created sensor


	// MakerDen.cs
    using Glovebox.IO.Components.Sensors;
    using Glovebox.IoT;
    using System.Threading;
    
    namespace MakerDen
    {
        public class MakerDen : IoTServices
        {
            public MakerDen() : base(true) { } // if Explorer Hat installed set : base(true)
    
            public void Main()
            {
                using (SensorLight light = new SensorLight(adc, 1000, "light01"))
                {
                    light.OnBeforeMeasurement += OnBeforeMeasure;
                    light.OnAfterMeasurement += OnAfterMeasurement;
    
                    Util.Delay(Timeout.Infinite);
                }
            }  //  End of Main()
        }
    }

Or

	// MakerDen.cs
    using Glovebox.IO.Components.Sensors;
    using Glovebox.IoT;
    
    namespace MakerDen
    {
        public class MakerDen : IoTServices
        {
            public MakerDen() : base(true) { } // if Explorer Hat installed set : base(true)
    
            public void Main()
            {
                using (SensorLight light = new SensorLight(adc, 1000, "light01"))
                {
                    while (true)
                    {
                        if (light.Current < 60)
                        {
                            // do something...
                        }
                        else
                        {
                            // do something...
                        }
                        Util.Delay(100);
                    }
                }
            }  //  End of Main()
        }
    }

## Creating an Actuator

The following example creates a relay switch with on/off command and control support.

Your actuator class must ultimately inherit from ActuatorBase, in this example via OutputPin.

    namespace Glovebox.IO.Components.Actuators
    {
        public class Relay: OutputPin
        {
        }
    }

### Implement the Abstract Class

Next right mouse click on ActuatorBase to Implement the Abstract Class.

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
