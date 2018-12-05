![klkl](https://user-images.githubusercontent.com/42696244/49517976-8183a680-f8c3-11e8-96dc-4af68f7bc90d.PNG)







# USE CASE DIAGRAM:

![](https://user-images.githubusercontent.com/42735455/45352884-23eb0100-b5d7-11e8-89e2-542d5a91ae4b.JPG)


![](https://user-images.githubusercontent.com/42696244/45217994-addb5700-b2c3-11e8-9450-d3f1e3e74b11.PNG)

## FUNCTIONAL STRUCTURE:

## USE CASE TABLE 1:
|user|machine|
|----|-------|
|1.switch on the machine|2.takes the instruction to switch on|
|                       |3.accepts the power supply from battery|
|                       |4.sends the message as switched on|

## USE CASE TABLE 2:
|User|machine|
|----|-------|
|1.user received the message as switched on|        |
|2.starts giving instruction through mobile|3.receives the instruction from user|
|                                          |4.Starts working accordingly|

## USE CASE TABLE 3:
|user|machine|
|----|-------|
|1.place any obstacle|2.sense the obstacle|
|                    |3.detects the obstacle|
|                    |4.open the wings and starts waving|
|5.user instructs to move away from obstacle|6.receives the instruction and move  back and closes the wings| 

## Tabular Representation of glass box:

|Inputs|Outputs|
|------|-------|
|1.power supply|1.Display|
|2.Instruction to move|2.Movement of bot|
|3.Rays reflected from obstacle|3.Open wings and wave|

## BLACK BOX
![](https://user-images.githubusercontent.com/42735873/45356802-ffe0ed00-b5e1-11e8-982d-d63d2e5eaa51.PNG)

## GLASS BOX:

![](https://user-images.githubusercontent.com/42735455/45358235-649e4680-b5e6-11e8-92de-5aafde171be6.JPG)

# Morphological chart:

|Function| Mean 1| Mean 2| Mean 3|
|--------|-------|-------|--------|
|1.User interface|mobile![](https://lh3.googleusercontent.com/ytTut_DPohBghuYPPUUg-JpaY382agxpTCuJziEYm6xIM2ecncH26xDQ1njMMdUdr-VmYQ=s85)|Remote ![](https://lh3.googleusercontent.com/QZwfL7wWFao0bEYdemwVqNxnLaI5fr9yaXVKH6k-47gLeabRDB5iMZwkMSZm8vFmqsCh=s126)|pc![](https://lh3.googleusercontent.com/Dr65ZRZy38WAsLwjr_jg0T7351u7XmZbM-k4wS8laHCuhNrIuPmrajFNrS7sN8wUzAsUwXo=s128)|
|2.Open wings|Servo motor![](https://lh3.googleusercontent.com/jzM0BHPuu3mwsCoA3ozkQNBKjAXUbNF4le0Iw35gnRNtIUNEFUr_gBRwkfOc4Pz2LnWJVQ=s113)|gears![](https://lh3.googleusercontent.com/dUeS5n8Vn4CvDPdO5p78126jjLV0Z5Wb-b2M2NbN-TZgM1mA9vCnK8rJefjvEg6i03hqSg=s128)|step motor![](https://lh3.googleusercontent.com/kmh18bhzNVxYIyEjs7uS2cZjiSUXhK8OvATVqjRplN3eiMq6OJ_Czo2yzEJPwhsFWLx_=s128)|        
|3.obstacle detection|IR sensor ![](https://lh3.googleusercontent.com/YXVRJcWbjQlC3VWfnUFP110ESyEYExX12OwmbFW7UZ9uquDve3gECGai1nuhlhDEZPR8OIk=s152)|PIR sensors ![](https://lh3.googleusercontent.com/BkPBN6URd1SY5HWZpvKdUXt6KO7rkjmxONgaLVnFeCEqBpFVVNBfwUiah4rF9foY4__rnw=s85)|obstacle detecting sensor ![](https://lh3.googleusercontent.com/uWYwZGCCUYqh3w8NqerPFW42ceIyq_DOeLqCAgLkVHjJ-DgR1oBVs-7mHCTYz-O_19gSSPE=s113)|
|4.opening of shell|gears ![](https://lh3.googleusercontent.com/dUeS5n8Vn4CvDPdO5p78126jjLV0Z5Wb-b2M2NbN-TZgM1mA9vCnK8rJefjvEg6i03hqSg=s128)|motors ![](https://lh3.googleusercontent.com/ClQ_t5zbLERFYBWaSb_g8Ayf_pB8CjrosnYjShus8Nrwwct7Xj7cK1giung9y31pMzf_5p0=s85)|joints|
|5.movements|wheels ![](https://lh3.googleusercontent.com/tJss--qUJNpwGand3DqEaW7LiLFfhtkAw7I1E8MPHKWJU40JHBVJY2S0WGd2s2M6l_qgOg=s85)|vibrator ![](https://lh3.googleusercontent.com/9nV_oAQRIfNaaksLCVGq8HHRbCLDRpgZdjDJ0AFvczi7ju3wn8ztGtKQiaxhlVlyAK69B1o=s85)|motor ![](https://lh3.googleusercontent.com/ClQ_t5zbLERFYBWaSb_g8Ayf_pB8CjrosnYjShus8Nrwwct7Xj7cK1giung9y31pMzf_5p0=s85)|
|6.flapping of wings|step motor ![](https://lh3.googleusercontent.com/kmh18bhzNVxYIyEjs7uS2cZjiSUXhK8OvATVqjRplN3eiMq6OJ_Czo2yzEJPwhsFWLx_=s128)|servo motor ![](https://lh3.googleusercontent.com/jzM0BHPuu3mwsCoA3ozkQNBKjAXUbNF4le0Iw35gnRNtIUNEFUr_gBRwkfOc4Pz2LnWJVQ=s113)|pnumatic motor ![](https://lh3.googleusercontent.com/K_pAObatMHHbOiY9M4auKoWxIYmigKIfYts-oFm0Xvzkp-FuCxiQUL345X2n1hs5J9qCRXA=s85)|
|7.closing wings|motors ![](https://lh3.googleusercontent.com/ClQ_t5zbLERFYBWaSb_g8Ayf_pB8CjrosnYjShus8Nrwwct7Xj7cK1giung9y31pMzf_5p0=s85)|joints|gears![](https://lh3.googleusercontent.com/dUeS5n8Vn4CvDPdO5p78126jjLV0Z5Wb-b2M2NbN-TZgM1mA9vCnK8rJefjvEg6i03hqSg=s128)|

# conceptual design from the above chart
Concept 1. The lady bug is controlled by the user through mobile phone or remote or pc.

Concept 2. The lady bug can open its wings through servo motor or wire or step motor.

Concept 3. The sensor that can be used in ladybug are force transducer or limit switch or visual aid.

Concept 4. The motion of lady bug is through rotatory motor or linear motor or gears.

# Concept 1.

![20180921_161607](https://user-images.githubusercontent.com/42696244/45877154-8a7fd400-bdba-11e8-95e0-eca2a467bb3c.jpg)fig[1]

In this concept there is ladybug which is able to open its shell using motors and gears(help to lift the shell).
Now the wings wave as we used metal wire which is bend in such a way that when the motor is rotated both the wings swap.

# Concept 2.
![20180921_165639](https://user-images.githubusercontent.com/42696244/45878865-3bd53880-bdc0-11e8-98ca-31699d4efea9.jpg) fig[2]

In this concept we have used sticks,gears,metal wire and motor to wave the wings as shown in fig[2]
# Concept 3.
(![20180922_214732](https://user-images.githubusercontent.com/42696244/45919384-145e9880-beb2-11e8-9a51-2050d2fbd272.jpg))fig[3]

In this concept we have used motors,metal wire,gear,aurdino,battery,switch,belt.Here aurdino is used to control the speed of motor through wi-fi or bluetooth,and belt is used to move the model,gears are used to remove the shell.

# concept 4.
![](https://user-images.githubusercontent.com/42735873/46011575-e19be680-c0e3-11e8-90a8-e6a9e9053a12.PNG)