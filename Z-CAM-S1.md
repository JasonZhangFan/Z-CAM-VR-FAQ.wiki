![Z CAM S1](https://fb-s-a-a.akamaihd.net/h-ak-xaf1/v/t31.0-8/16700223_10155023171868390_8766694079634666377_o.jpg?oh=5c6824419b1182019a630d11d7b56780&oe=59BB3406&__gda__=1502228748_de3683ccefc5c70c6c3207776ece5d07)

Camera Spec:

4 x 190 pro grade fisheye lens.

4 x Sony 1/2.3" 12M sensor.

4 x Ambarella A9S75 DSP.

4 x 4K@30fps per sensor output

4 x 2.7K@60fps per sensor output

Stitched 6K@30fps or 4K@60fps.

Integrated Gigabit Switch for network streaming and remote control.

Pixel level Z CAM Sync technology.

Coordinated Auto Exposure and Auto White Balance which enables high quality automatic shooting for professionals.

Standard 18650 cell(tested with Panasonic) or power adapter for power supply.

Unibody metal design which is under long term test.

True 4K live stream software Wonderlive with single ethernet cable for free.

Optical Flow based Wonderstitch software as an additional package.

Rich API for third party application.

FAQ

**1. How to restore networks settings if I didn't setup it well by chance?**
   Holding the record button for a few seconds it will restore settings.(In next release it will work but currently it has bugs). So if this doesn't work please do:

   There are quite a few people running into the problem of switching networks modes. Here is the standard procedure to get it back:

    a. Connecting the camera directly to computer and make sure wifi is disabled. Open Z CAM Controller to check which one is found in app.

    b. Use bonjourbrowser to confirm the result: IP address ranging in 10.98.32.xx

    c. Then close app, power off camera and plug off the Ethernet cable.

    d. Get a router which doesn't connect to any other devices connected to the camera. Get your computer connected to the router.

    e. Use bonjourbrowser to check the camera IP of the cameras not found in previous connection. Write done the up address and use Z CAM Controller to add these cameras manually if it's not automatically found.

    f. Set these cameras' network mode to direct and power off the camera with power button.
    
    g. Right now all of them are in direct mode and you can use Ethernet cable to connect the camera to computer directly.

**2. S1 is hot, shall I worry about it?**

We do passive heat dispatching so it's designed to be like this. We have long term recording test for it with temperature up to 40 degree Celsius in chamber. It works fine for hours.

**3. Is flat 18650 battery supported?**

No.

**4. What's suggested settings for live streaming:**

a. It's suggested to use coordinated AE which will have all sensors running in the same tempo. 

b. Co-AE may need to set tolerance to medium or none which will have different exposure gap among cameras. This differs 
according to scene.

c. Co-AWB needs to be set with tolerance-none.

d. You can set maximum ISO to make sure it won't run too high iso.


**5. What's meaning of LED indicator?**

 ![LED Status](https://fb-s-b-a.akamaihd.net/h-ak-fbx/v/t31.0-8/18451497_10213008997726592_8465391839120482144_o.jpg?oh=552a4be5c3cce7fd49ea1f5148d7d8cb&oe=59DA0F56&__gda__=1507034623_cbe911622e8e0ca2b1b18a4decc62c35)
Only Low power will be for LED A and the rest will indicate the dedicate sensor.

**6. Safe distance for S1?**
 
![WS Fast Mode with a girl standing at 20cm distance.](https://fb-s-d-a.akamaihd.net/h-ak-fbx/v/t31.0-8/18588852_10213112628877306_2062772461913522873_o.jpg?oh=ae00aa9f374eaf187b011492e7f05117&oe=59A34E51&__gda__=1504137464_5fc701803615434d6c3afe18381a8890)   

 This is done with WS Fast mode automatically.

**7. Suggested settings for normal shooting?**

If you are going to use WS or optical flow based algorithm it's suggested to set ERO to none and enable AE/AWB coordination. WB should be set to none tolerance as well.

**8. ipad App supported?**

Yes, and it's going to support dirty stitching for monitoring purpose.

**9. What's exposure metering mode "Master"?**

It means that exposure metering will only check the scene by Master(Camera A). 

**10. In case there's corrupt file, what shall I do?**

Normally, there's build-in automatic recovery algorithm inside. Every time you reboot the camera it will try to check and detect whether there's un-recovered data in SD cards and if there's it will try to recover. Normally if it's the problem of the card or file system it will be able to recover it.

 



