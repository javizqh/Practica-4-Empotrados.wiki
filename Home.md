This is the repository and blog for group 3 "Forocoches" 

# Hardware
The robot we were given came pre-built, but that doesn't mean we had no problems with the hardware.
### Ultrasonic sensor
The sensor in the kit was broken and always returned a distance of 0cm, we found this when testing our first draft for the follow line, as the car would stop the moment we turned it on. To fix this we simply replaced the sensor with another sensor from a different kit after getting the OK from the teacher.
### Motor discrepancies
Another hardware problem we found came very late into development, as it only became obvious when working with a PID. The left side motors were slightly underpowered, and when changing the speed values of the motors by the same amount in both sides of the robot, it would always turn slightly left. To fix this we had to tweak values in code, as we didn't have a replacement.
### Slight changes to the build
//Nuts and bolts, turning around the ESP
# Software
### First steps
The first thing we did was to divide the parts of the project into tasks so we could use FreeRTOS. We wanted to do 4 tasks at the beginning:

- Task: motors; Priority: HIGH;
- Task: ultrasound; Priority: LOW;
- Task: infrared; Priority: MEDIUM;
- Task: idle; Priority: None;

The number of tasks in the end was not the same as at the beginning, but the structure did survive.

Then we divided them so we could work in them in parallel so we could have the car running in the first day of tests, and we did achieved it.

The only thing we had more doubts was the communication, as it would became the thing we changed the most during the development of this project.
### Digital follow line
### FreeRTOS
The use of FreeRTOS was quite straight forward to us because it allowed the creation of different tasks independently, and a better control over the priorities of them. In the end this were the tasks we used:

- Task: motors; Priority: 3; Period: 20;
- Task: ultrasound; Priority: 1; Period: 150;
- Task: infrared; Priority: 2; Period: 20;

But we found a really annoying issue. We wanted to have the json messages sent to the serial, but whenever we tried to do the ping, the program didn't want to work properly, so we ended shifting them, but the biggest one was that the leds crashed the system every time we used them. The problem: an idle task that we were using; so in the end we removed that task and it worked flawlessly.
### Serial communications
As explained above, that was game changing when it came to how we handle the serial communications. We started wanting to send the entirety of the message to the ESP, but in the end we only send a simplified one.

The structure of the messages we send is as follows:
- ID(OPTIONAL_VALUE)}

The parenthesis are not sent, they are only here to represent the field that is not always sent, because the majority of the messages do not have that field.

### ESP-32 and messaging
This part is heavily connected with the one above, because its most important purpose is convert from the simplified messages to the full json ones.

The other important parts are the connection to the WiFi and to MQTT to be able to publish the json messages, and also it sends the start signal to the car when everything is connected.

To know which message to send, we use the loop function to get the data out of the serial connection and find the message type corresponding to the first character in the message, the ID. Then depending if the message has extra value we set it to the correct format and then we publish the messages to MQTT.

The ping is also taken care by the ESP, because that allows to not oversaturate the serial connection.

Also an important remark, is that you need to put your information in the private.h file in order to be able to connect to the Eduroam Wifi.

```c
#define EAP_IDENTITY ""    // Use your URJC email
#define EAP_PASSWORD ""    // User your URJC password
#define EAP_USERNAME ""    // Use your URJC email
```

# FSM Implementation
//How the state machine works, the shift to analog read, and the videos//
# PID Implementation
### PID Motivations
### PID Advantages/Disadvantages
### Reason for not using in exam
# After exam thoughts
## Battery Level
In the second attempt in the exam, we decided to try and charge the battery as much as we could in the time we had left. After doing this we managed to reduce the time by 0.6 seconds, so if we had known sooner we could have charged the car to full before the exam had started.
## Oscillation at beginning
As we used the FSM implementation, we found that if the robot was not completely align with the line at the beginning it would start to oscilate, causing the time to go up to 1 second.
## Ultrasound sensor errors
More than an error, this was a discrepancy between the distance when an object was found, and subsequently the message saying that the object was detected and the real distance when the car stops. This could be solved by changing the way we handle the object detected message, but we would have to change all of our messaging system just for that, so as we didn't have time we decided to not to.
## Posible upgrades
As mentioned in the topic above, that could be a possible upgrade, but the most significant one would be to fine tune a PID so it doesn't need to rely on the FSM implementation an achieve better results.
