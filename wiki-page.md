10/18 notes:
Driver: Jax  Navigator: Carlos
Examine current code and determine best course of action to speed up load times. 
We are using these two sites to measure load speed and performance:
https://pagespeed.web.dev/report?url=https%3A%2F%2Fneongala5.github.io%2FMetaSecurity%2F&form_factor=desktop
https://tools.pingdom.com/#60fc01ba2d800000

The two sites to compare:
Our site: https://neongala5.github.io/MetaSecurity/
Their site: https://iamjoel.github.io/MetaSecurity/

10/19 notes:
Driver Joanne Navigator: Carlos
Look into different ways of converting current code.
We determined that woff2 fonts would be fastest for our purposes. 

10/20 notes:
Driver: Carlos Navigator: Joanne
Converted Fonts to woff2
Converted some svg images into base64 strings
Compressed css files.

Results: 
50% decrease in size, 
26% decrease in load time, 
23% decrease in calls needed to be made
![improvmeent](https://user-images.githubusercontent.com/91646589/197223044-4b139926-6547-4b6c-a704-9d67b6a130fb.JPG)

10/28 notes:
We tried one website to measure the mobile speeds. We will continue to find different tools to measure this speed more accurately, but here are our initial results using one tool:
![compare](https://user-images.githubusercontent.com/91646589/198682811-5e90cbac-349b-4502-82b0-8535cfbf4fd0.JPG)

