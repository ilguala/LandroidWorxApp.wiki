This is a litte tutorial:

**Login**

![Login](https://images2.imgbox.com/9f/d0/ZlpfMntO_o.png)

the credentials are the same we use for Desktop App of Eisha



**Products**

![Products](https://images2.imgbox.com/8b/80/FEI8IqUM_o.png)

After Login, in this page there are our landroids registered with our account. We can see robot name, serial number and is possible to see the pin code passing with mouse over the eye icon. Once select one of the robot we go to status page.



**Satus Page**

![Status](https://images2.imgbox.com/6e/83/HWQrN1mR_o.png)

In this page there are some of the info of the robot (not all possible info are shown). Is possibile to start robot, stop, send to home and poll information.


**One Time Schedule**

![ManualActions](https://images2.imgbox.com/20/72/7ceRuk8W_o.png)

By clicking on Manual button in status page is possible to set one time actions like border cut, start robot for a single period of time in specified zone, set party mode.



**Zones**

![Zones](https://images2.imgbox.com/79/09/TCDnJesm_o.png)

In this page is possible to set the zones. Obviuosly for every zone is possible to set the distance in meters of the starting point. Is possibile to delete one zone or add a new zone. Max zones are 4 like in official app. Is possible also to delete all zones.



**Scheduler**

![Scheduler](https://images2.imgbox.com/f1/eb/6HNA2o3t_o.png)

This page is the most important. Here we can set the work periods for every day. In the top bar is possible to select the day. By clicking Add Time button, a new work period is added and is possible to change time start, duration, zone and set cut edge.

If we want to delete a particular work time, click on Delete Time button.

At the end simply click Save Schedule button and every thing is saved.



**Activities**

![Activities](https://images2.imgbox.com/3d/59/cBJpYcb3_o.png)

In this page are listed all the log activities of the robot, error logs are highlined with red background



**Important**

The time scheduler, send the changes to Landroid web server 5 minutes before the time start of every working period. For example if we have setted for today time start at 14:00, the chenges will be sent to servers at 13:55. So is not possible to set time start to 14:00 if the current time is 13:58 because the changes will be not sent!

Simply, the mechanism acts like we manual change in official app the programming schedule 5 minutes before we want the landroid starts.

Obviously, when we set work periods in the same day, we must take attention to calculate the needed charging time (fully charge).



The web app is in beta release, so is possible that something not work. If someone want to test it, i'm very glad to help you in case of errors!

Any suggestions of future implementations are wellcome!



Thanks for you support!
