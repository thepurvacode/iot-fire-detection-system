IoT-Based Fire Detection System

This project is an IoT-based fire and gas detection system that provides both local alarms and remote mobile notifications. It is designed to offer an early warning system for homes and small offices, helping to prevent property loss by alerting users instantly when a potential fire is detected.

The system uses a NodeMCU (ESP8266) to monitor temperature and gas levels. When sensor readings exceed predefined safety thresholds, it triggers a local alarm (buzzer and LED) and sends a critical push notification to the user's smartphone via the Blynk IoT platform.

Features

    Real-time Monitoring: Continuously checks for high temperatures and gas/smoke.

    Local Alarm: Activates a loud buzzer and a red LED for immediate on-site alerts.

    Remote Notifications: Sends instant push notifications to your smartphone using the Blynk app.

    Blynk Dashboard: Allows you to monitor sensor data remotely from a custom mobile dashboard.

    Wokwi Simulation: The entire project can be built and tested virtually in the Wokwi simulator before assembling physical hardware.

Hardware and Software Requirements

Hardware

    NodeMCU (ESP8266)

    DHT11 or DHT22 Temperature and Humidity Sensor

    MQ-2 Gas/Smoke Sensor

    5V Buzzer

    LEDs (1x Red, 1x Green)

    2 x 220Ω Resistors

    Breadboard and Jumper Wires

Software & Services

    Wokwi Simulator

    Arduino IDE

    Blynk IoT App

How It Works

    The NodeMCU board connects to your local Wi-Fi network.

    It continuously reads data from the DHT22 (temperature) and MQ-2 (gas) sensors.

    This data is sent to the Blynk cloud and can be viewed on the Blynk app dashboard.

    If the temperature or gas value rises above a safe threshold defined in the code, the system triggers an alert.

    Local Alert: The green LED turns off, the red LED turns on, and the buzzer sounds.

    Remote Alert: The NodeMCU sends a command to Blynk, which immediately pushes a critical notification to the user's phone.

    Once the sensor values return to normal, the alarm is deactivated.

Setup Instructions

    Blynk App:

        Create a new Template in the Blynk app for an ESP8266 device.

        Create two Datastreams: V0 for Temperature and V1 for Gas.

        Create a Notification Event named fire_alert.

        Create a new Device from your template to get your Blynk Auth Token, Template ID, and Device Name.

    Circuit:

        Assemble the hardware circuit on a breadboard according to the project's wiring diagram.

    Code:

        Open the .ino sketch file in the Arduino IDE or Wokwi.

        Paste your Blynk credentials (BLYNK_TEMPLATE_ID, BLYNK_DEVICE_NAME, BLYNK_AUTH_TOKEN) into the top of the code.

        Enter your Wi-Fi SSID and password.

        Upload the code to your NodeMCU.

    Run:

        Power on the device. It will connect to Wi-Fi and Blynk.

        Test the system by carefully exposing the sensors to heat or gas to trigger an alert.