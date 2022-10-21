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
-50% decrease in size, 
-25% increase in performance, 
-23% decrease in calls needed to be made
![improvmeent](https://user-images.githubusercontent.com/91646589/197223044-4b139926-6547-4b6c-a704-9d67b6a130fb.JPG)
