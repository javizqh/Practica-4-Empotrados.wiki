This is the repository and blog for group 3 "Forocoches"

# Hardware
The robot we were given came pre-built, but that doesn't mean we had no problems with the hardware.
### Ultrasonic sensor
The sensor in the kit was broken and always returned a distance of 0cm, we found this when testing our first draft for the follow line, as the car would stop the moment we turned it on. To fix this we simply replaced the sensor with another sensor from a different kit after getting the OK from the teacher.
### Motor discrepancies
Another hardware problem we found came very late into development, as it only became obvious when working with a PID. The left side motors were slightly under powered, and when changing the speed values of the motors by the same amount on both sides of the robot, it would always turn slightly left. To fix this we had to tweak values in code, as we didn't have a replacement.
### Slight changes to the build
The vehicle came with loose bolts and some missing screws. Thankfully all the tools and pieces needed to fix this were in the kit. Later on in the process we deviated from the build guide and made some changes to the car, one to reduce the size of the “head”, as it was the most fragile part of the vehicle and likely to suffer in transport; the other change was to flip the ESP board to provide easier access to the USB needed to reprogram it.
# Software
### Digital follow line
Our first project with this robot was to make a simple follow line, it took the IR sensor readings as a digital input, and through nested “if”s decided how to move. This is when we found that the ultrasound sensor was not working.

After fixing the sensor we added a recovery algorithm that after losing a line, it would backtrack till it was back on route. Unfortunately, despite working as intended, it was too slow and created jerking movements.

But this was not a problem as we had the robot working on the first day, and after dividing tasks that could be worked in parallel between the members of the group, progress came fast.

### FreeRTOS
The first thing we did to implement freeRTOS was to divide the parts of the project into tasks. We wanted to have 4 tasks at the beginning:

- Task: motors; Priority: HIGH;
- Task: ultrasound; Priority: LOW;
- Task: infrared; Priority: MEDIUM;
- Task: idle; Priority: None;

The number of tasks in the end were not the same as at the beginning, but the structure did survive.


The use of FreeRTOS was quite straightforward for us because it allowed the creation of different tasks independently, and a better control over their priorities. In the end this were the tasks we used:

- Task: motors; Priority: 3; Period: 20;
- Task: ultrasound; Priority: 1; Period: 150;
- Task: infrared; Priority: 2; Period: 20;

Later we found a really annoying issue. We wanted to have the json messages sent to the serial, but whenever we tried to do the ping, the program didn't want to work properly, so we ended shifting them, but the biggest one was that the leds crashed the system every time we used them. The problem: an idle task that we were using; so in the end we removed that task and it worked flawlessly.
### Serial communications
As explained above, that was game changing when it came to how we handle serial communications. We started wanting to send the entirety of the message to the ESP, but in the end we only sent a simplified one.

The structure of the messages we send is as follows:
- ID(OPTIONAL_VALUE)}

The parenthesis are not sent, they are only here to represent the field that is not always sent, because the majority of the messages do not have that field.

### ESP-32 and messaging
This part is heavily connected with the one above, because its most important purpose is to convert from the simplified messages to the full json ones.

The other important parts are the connection to the WiFi and to MQTT to be able to publish the json messages, and also it sends the start signal to the car when everything is connected.

To know which message to send, we use the loop function to get the data out of the serial connection and find the message type corresponding to the first character in the message, the ID. Then depending if the message has extra value we set it to the correct format and then we publish the messages to MQTT.

The ping is also taken care of by the ESP, because that allows it to not oversaturate the serial connection.

Also an important remark, is that you need to put your information in the private.h file in order to be able to connect to the Eduroam Wifi.

```c
#define EAP_IDENTITY ""	// Use your URJC email
#define EAP_PASSWORD ""	// User your URJC password
#define EAP_USERNAME ""	// Use your URJC email
```

Here we can see the ESP in action:
[![Watch the video](https://img.youtube.com/vi/qneZFGVfuvo /hqdefault.jpg)](https://www.youtube.com/embed/qneZFGVfuvo )

# FSM Implementation
### Changes
In preparation for the exam we made some heavy modifications to our first follow-line program.

1. The most noticeable one was **using freeRTOS** and dividing each sensor and motor into its own task, this allowed more fine control over responsiveness.

2. We then **switched the IR input from digital to analog**, and found what was the most precise cutoff value to distinguish the tape from the exam floor, as the digital readings sometimes confused the exam floor’s patterns with a valid target.

3. We **discarded the “If” structure and implemented an FSM** with multiple states (forward, light turn, sharp turn, stop) this compartmentalization was key to allowing us quick changes in the code while testing for speed.

4. Lastly we **redid the recovery algorithm**. The follow up algorithm assumed that the car would not stray too far off from the line before notifying the board, and that turning was the only time where you could get lost. If the center sensor was not detecting the tape, **the car should continue turning** in the direction it was, **but sharpen it’s turning radius**. This was faster as it did not stop and lose momentum, but it also didn't skip parts of the track.
### Exam performance
[![Watch the video](https://img.youtube.com/vi/xTZDARR8u6A/hqdefault.jpg)](https://www.youtube.com/embed/xTZDARR8u6A)

# PID Implementation
### PID Motivations
While the FSM was working as intended, it didn’t take full advantage of the possibilities of the IR sensor. So we decided to work on a PID to dynamically adjust the speed of the motors and make the movement more fluid when compared to a FSM.

The PID itself was pretty standard, the challenge came when deciding the input and output  for it. In the end we deduced that to have the vehicle follow a straight line it had to have equal readings on both sides, so we calculated the error this way, taking the sign as the direction in which to correct the movement.
```c
int error = sensorLeft - sensorRight;
```
After that, we needed to adjust the values to work on the motors, so doing a map like this:
```c
int sensorLeft = map(irLeft, 60, 900, 0, 255);
```
allowed us to choose the min and max values that the sensors would react to, and what speed would correlate with it.

The last step was to tune the Kp, Ki and Kd to work with the fastest speed possible, a process that required a lot of trial and error.
### PID Advantages/Disadvantages
**Advantages**
1. More fluid motions
2. Less chance to oscillate like the FSM
3. Higher percentage of time in contact with the line
4. Highly adjustable for each circuit

**Disadvantages**
1. More vulnerable to outside changes
2. More complex
3. Unreliable unless properly calibrated
### Reason for not using it in the exam
Due to time constraints we had limited experience testing on the exam circuit, so the values were not optimized for it. In the end we had to settle for a safer PID that was not as fast, because not finishing at all was an automatic disqualification.

After testing both models, the FSM was the fastest while remaining consistently safer, a fact that only came to be thanks to the simplicity of the FSM, as with more time the PID method would have come out on top.

### PID Testing
Here you can see the PID working in action, see how the corrections are softer and maintains almost constant contact with the line.

[![Watch the video](https://img.youtube.com/vi/HuFe0mCAUps/hqdefault.jpg)](https://www.youtube.com/embed/HuFe0mCAUps)

# After exam thoughts
## Battery Level
For the second attempt in the exam, we decided to try and charge the battery as much as we could in the time we had left. After doing this we managed to reduce the time by 0.6 seconds, so if we had known sooner we could have charged the car to full before the exam had started.
## Oscillation at the beginning
As we used the FSM implementation, we found that if the robot was not completely aligned with the line at the beginning it would start to oscillate, causing the time to go up to 1 second.
## Ultrasound sensor values
There was a discrepancy between the distance when an object was found, and subsequently the message saying that the object was detected and the real distance when the car stops. This could be solved by changing the way we handle the object detected message, but we would have had to change all of our messaging system just for that, and with deadlines fast approaching we decided against it.
## Possible upgrades
As mentioned in the topic above, that could be a possible upgrade, but the most significant one would be to fine tune a PID so it doesn't need to rely on the FSM implementation and achieve better results.

