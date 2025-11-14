# DUAL-RATE-AUDIO-PROCESSING-OF-FIRE-ALARM-AND-WIFI-ALERT-TRANSMISSION-USING-ESP32-AND-FREERTOS
# Problem Statement 
When a fire occurs, every second counts, and quick action is crucial to prevent further damage. 
Unfortunately, many traditional fires alarm systems don’t provide the real-time signal processing 
or fast response needed, especially in large or remote areas. These systems often struggle with 
detecting alarms accurately and fail to alert people right away, which can delay crucial responses. 
Moreover, fire alarms need to be detected both quickly and accurately. While fast detection is vital 
for immediate action, it's also important to understand the details of the alarm signal to ensure it’s 
a true threat, not a false alarm. Balancing both speed and accuracy in detection is a key challenge. 
This project aims to tackle these issues by creating a smarter fire alarm system. The system will 
use advanced audio processing techniques to detect alarms quickly and accurately, while also 
providing detailed information about the alarm signal. Using the ESP32 microcontroller and 
FreeRTOS, the system will process audio in real-time and send alerts over Wi-Fi as soon as a fire 
alarm is detected. This solution will make fire detection more reliable and faster, helping to ensure 
a quicker response to emergencies. 
# Components 
1. ESP32 Microcontroller 
• Purpose: This will be the main controller for your system. It has built-in Wi-Fi and 
Bluetooth capabilities, making it perfect for handling both the audio signal processing and 
alert transmission tasks. 
2. Microphone or Audio Sensor 
• Purpose: To capture the audio signals from the fire alarm. This could be an analog 
microphone or a digital microphone module (such as I2S microphones).
<img width="563" height="551" alt="image" src="https://github.com/user-attachments/assets/a2d35a2e-7b6c-49d4-9b2a-59821913172d" />
3.LCD 
The LCD in this project displays real-time information such as peak frequency, audio magnitude, 
and alarm status. It also shows Wi-Fi and MQTT connection status during setup, helping users 
monitor the system's performance and connectivity 
4.Button 
The Reset button in this project is used to reinitialize the system when a connection failure occurs. If the 
Wi-Fi or MQTT connection is not successfully established, the user can press the Reset button to restart 
the setup process. This ensures that the system attempts to reconnect without requiring a full power cycle, 
improving usability and troubleshooting efficiency. 
5.Message Queuing Telemetry Transport (MQTT) Server 
An MQTT server, also known as an MQTT broker, is a central component in the MQTT protocol. 
It is responsible for receiving messages from devices (called publishers) and distributing those 
messages to other devices or applications that are interested in them (called subscribers). 
• Model: INMP441 (I2S microphone)

# How MQTT Works in Your Fire Alarm System 
• ESP32 as Publisher: When the fire alarm is triggered, the ESP32 will collect and 
process the audio data, and based on your logic (like the FFT computation), it will send 
an MQTT message with the alert to the broker. 
• Subscriber (Web or App): A web page, mobile device, or monitoring system can 
subscribe to the broker and receive the alert message when the ESP32 publishes it. This 
will allow real-time monitoring and notifications. 

# Flow Diagram

<img width="409" height="569" alt="image" src="https://github.com/user-attachments/assets/42bf2964-b788-41c7-8aa7-1d22fc19741a" />

# Implementation

I2S Microphone and Audio Sampling 

To gather audio data, an I2S microphone is connected to the ESP32. The microphone provides 
real-time audio samples, which are then processed for alarm detection. The system employs a 
timer interrupt to sample the audio at regular intervals, ensuring real-time data processing with 
minimal latency. The microphone’s data is fed into a circular buffer, and once enough samples 
are collected, the system begins processing the data to identify alarm-like frequencies. 

FFT for Frequency Analysis 

The collected audio data is passed through a Fast Fourier Transform (FFT) algorithm, which 
converts the audio from the time domain to the frequency domain. This transformation allows the 
system to focus on specific frequencies and identify any anomalies that could indicate an alarm 
sound. The system is pre-configured to detect specific frequencies in the audio spectrum, which 
are associated with typical alarm sounds. 

Alarm Detection Logic 

Using the FFT results, the system calculates the loudness across different frequency ranges, 
applying A-weighting to adjust for human hearing sensitivity. If the energy in any of the key 
frequency ranges exceeds a predefined threshold (such as certain octaves), the system triggers an 
alarm state. This alarm state is then communicated via Wi-Fi using MQTT, alerting the user of a 
potential danger. 

Wi-Fi Connectivity and MQTT Integration 

For real-time alerts, the system leverages the MQTT protocol over Wi-Fi. The ESP32 is 
configured to connect to a Wi-Fi network and subscribe to a server that handles MQTT messages. 
Upon detecting an alarm, the system sends messages to the server, including data on the peak 
frequency and the magnitude of the detected alarm signal. These messages can be received by 
connected devices for immediate action. 

Display and User Interaction 

To provide user feedback, a Liquid Crystal I2C display is used to show real-time information, 
such as the status of the Wi-Fi connection, the detected frequencies, and whether the alarm is 
triggered. Users can also reset the Wi-Fi connection via a physical button, allowing them to 
reconfigure the system without needing to reconnect manually. 

System Design and Optimization 

• FreeRTOS Integration: The system is designed to run multiple tasks concurrently, 
utilizing FreeRTOS to handle various operations like Wi-Fi provisioning, MQTT 
communication, audio processing, and display updates. This ensures that the system can 
function smoothly in real-time while handling the computational demands of audio 
processing and network communication. 
• Memory Management: The project uses EEPROM to store Wi-Fi credentials securely, 
which allows the system to reconnect automatically when power is cycled. 

# Output

<img width="774" height="580" alt="image" src="https://github.com/user-attachments/assets/34d04d57-e1da-48c9-9cc4-1cf5114e39b1" />

<img width="746" height="501" alt="image" src="https://github.com/user-attachments/assets/d48570ac-85ba-474c-ba88-4fc31f9565f6" />

<img width="740" height="438" alt="image" src="https://github.com/user-attachments/assets/3af77e1b-861a-472a-9b19-5cdd2be241db" />

<img width="736" height="493" alt="image" src="https://github.com/user-attachments/assets/dac693a7-8cf0-4157-851a-35475237d1a1" />

<img width="742" height="500" alt="image" src="https://github.com/user-attachments/assets/dfd50e85-90c8-4667-a921-cd1e66f4e026" />

<img width="742" height="503" alt="image" src="https://github.com/user-attachments/assets/f05e2f32-3601-4099-ac49-c938c8b5b46a" />

<img width="522" height="468" alt="image" src="https://github.com/user-attachments/assets/9bd1f6a3-1a8b-46bf-8cf4-34efb7447952" />

<img width="622" height="540" alt="image" src="https://github.com/user-attachments/assets/0b825045-4644-4565-bce7-1b18ac77f4b4" />

![WhatsApp Image 2025-01-12 at 12 26 12 PM](https://github.com/user-attachments/assets/167f2d79-0966-47f4-aced-5cec6b71b6f4)




