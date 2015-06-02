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

Your actuator class must inherit from ActuatorBase.

    using Glovebox.MicroFramework.Base;

    namespace Glovebox.Netduino.Actuators {
        public class Relay : ActuatorBase {
        }
    }

### Implement the Abstract Class

Next right mouse click on ActuatorBase to Implement the Abstract Class.

    using Glovebox.MicroFramework.Base;

    namespace Glovebox.Netduino.Actuators {
        public class Relay : ActuatorBase {

            protected override void ActuatorCleanup() {
                throw new System.NotImplementedException();
            }

            public override void Action(MicroFramework.IoT.IotAction action) {
                throw new System.NotImplementedException();
            }
        }
    }


### Implement the class constructor

The ActuatorBase base constructor requires

1. **Name** - This is a unique name that you can use to identify a actuator from the command and control service.
2. **Actuator Type** - arbitrary/sensible type for the actuator.  For now not used.


        public Relay(Cpu.Pin pin, string name)
            : base(name, "relay") {
            relay = new OutputPort(pin, false);
        }

### Implement the Actuator Cleanup

        protected override void ActuatorCleanup() {
            relay.Dispose();
        }

### Implement Command and Control

See the Lab Guide Appendix for information on sending a command via MQTT.

        public override void Action(Glovebox.MicroFramework.IoT.IotAction action) {
            switch (action.cmd) {
                case "on":
                    relay.Write(true);
                    break;
                case "off":
                    relay.Write(false);
                    break;
            }
        }

### The Completed Relay Class

    using Glovebox.MicroFramework.Base;
    using Microsoft.SPOT.Hardware;

    namespace Glovebox.Netduino.Actuators {
        public class Relay : ActuatorBase {

            private OutputPort relay;

	        /// <summary>
	        /// Create a relay control
	        /// </summary>
	        /// <param name="pin">From the SecretLabs.NETMF.Hardware.NetduinoPlus.Pins namespace</param>
	        /// <param name="name">Unique identifying name for command and control</param>
            public Relay(Cpu.Pin pin, string name)
                : base(name, "relay") {
                relay = new OutputPort(pin, false);
            }

            protected override void ActuatorCleanup() {
                relay.Dispose();
            }

            public override void Action(Glovebox.MicroFramework.IoT.IotAction action) {
                switch (action.cmd) {
                    case "on":
                        relay.Write(true);
                        break;
                    case "off":
                        relay.Write(false);
                        break;
                }
            }
        }
    }


### Coder Friendly Relay Class

This version adds an Actions enumeration to make it more developer friendly.

    using Glovebox.MicroFramework.Base;
    using Microsoft.SPOT.Hardware;

    namespace Glovebox.Netduino.Actuators {
        public class Relay : ActuatorBase {

            public enum Actions { On, Off }

            private OutputPort relay;

            /// <summary>
	        /// Create a relay control
	        /// </summary>
	        /// <param name="pin">From the SecretLabs.NETMF.Hardware.NetduinoPlus.Pins namespace</param>
	        /// <param name="name">Unique identifying name for command and control</param>
			public Relay(Cpu.Pin pin, string name)
                : base(name, "relay") {
                relay = new OutputPort(pin, false);
            }

            protected override void ActuatorCleanup() {
                relay.Dispose();
            }

            public override void Action(Glovebox.MicroFramework.IoT.IotAction action) {
                switch (action.cmd) {
                    case "on":
                        TurnOn();
                        break;
                    case "off":
                        TurnOff();
                        break;
                }
            }

            public void Action(Actions action) {
                switch (action) {
                    case Actions.On:
                        TurnOn();
                        break;
                    case Actions.Off:
                        TurnOff();
                        break;
                }
            }

            public void TurnOn() {
                relay.Write(true);
            }

            public void TurnOff() {
                relay.Write(false);
            }
        }
    }


### Using your newly created actuator

This example uses the Light Dependent Resistor Sensor to determine the light levels.  Depending on the light level, the Relay will be turned on or off.  The relay could be controlling a light.

When you reference a pin on the Netduino in your code it is important to use the **SecretLabs.NETMF.Hardware.NetduinoPlus** namespace not the Microsoft.SPOT.Hardware.Cpu.Pin which (unfortunately) is the Visual Studio default.

	// program.cs    
	using Glovebox.Netduino.Actuators;
    using Glovebox.Netduino.Sensors;
    using SecretLabs.NETMF.Hardware.NetduinoPlus;
    using System.Threading;

    namespace MakerDen {
        public class Program : MakerBaseIoT {

            public static void Main() {

                using (Sensorldr ldr = new Sensorldr(AnalogChannels.ANALOG_PIN_A0, -1, "ldr01")) 
                using (Relay relay = new Relay(Pins.GPIO_PIN_D0, "relay01")) {

                    while (true) {
                        if (ldr.Current < 60) {
                            relay.Action(Relay.Actions.On);
                        }
                        else {
                            relay.Action(Relay.Actions.Off);
                        }
                        // good practice not to put your netduino in to a hard loop, so add a thread sleep
                        Thread.Sleep(100);
                    }
                }
            }
        }
    }
