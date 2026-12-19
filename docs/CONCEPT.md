# Over Engineered Cat Feeder

This project has been an ambitious one for almost 1 year of thinking and procrastinating. 

Now, as the word clock, it will turn into a solder mess that most probably will need a lot of iterations to get going.

The motivation of the project is one simple problem: our chubby cat that has no self control and another which is almost below weight.

## Questions on the repo viewer's mind
Of course the question is: why don't you buy a one on the market ? It is proven, reliable and works. 

Answer: because it isn't fun

No real answer: I need a bit of complexity regarding the profiles, I have checked a lot of on the market solutions - one with the RFID tags, one problem is, our cats have an attitude, they refuse to have any collar around their neck. Also Charlie is a bit of a dominant cat, he will trick his brother to enter the RFID reader holder then forcefully steal the kibbles of his brother.

I want a feeder which reacts to what happens.

## General requirements 

more like a brain storming than professional requirements

### Requirements on the development process

On the prototyping process:

- No use of AI within the backend development again im trying to learn - it isn't about reaching the goal, it is about the journey
- Use of AI is permitted when searching for best priced parts, maybe deployment, i also need to learn about the sw deployment process - still on the edge there
- Use of AI for consistent documentation (though this concept.md has been artisinally written by me, spelling mistakes check out :D )
- Use of pytorch instead of TensorFlow, ive used tensor flow in the previous tinkering endeavors, but i would like to explor pytorch for ML
- OpenCV lib, I haven't used that since college, would like to tinker around again for camera preprocessing und co.

On the system:

### Highest priority Requirements

- high intelligence of the machine to respond to actual changes
- recognition of the cats and differentiation from surrounding and reliable algorithm
- runs on the raspberry pi
- The feeder shall have different profiles based on the two cats
- database tracker to log events, errors and status
- monitoring on the motor to see if any stuck kibbles cause a spike in current (current monitoring on the pi)
- nice to have: mqtt publishing of status, errors and events, I have another pi running an mqtt server
- camera feed over internal server
- at some pont if the camera is connected to the www, security needs to also be priorized
- maybe integration of a battery pack to ensure functionality if power is out -> complexity increases as SW solution is needed to manage power settings


### Derived BOM from the reuqirements:

- Raspberry Pi, a bit buffed but we will go with a massive Raspi 4 for the application (there is gona be a trained model running)
- Cable for raspberry pi
- ssd card 32 gb 
- PWM Motor controller
- nano servo motor (available at home, might test and see if more torque is needed)
- 3D Printed housing (food safety is one of the biggest concerns - this might be changed)
- 3D Printed moving parts (food safety! needs a bit of a revisit)
- Raspberry PiCamera V2 ( I have a couple of those lying around)
- Battery Pack ? 


