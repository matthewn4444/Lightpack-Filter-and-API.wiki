# Pre-Setup

1. Make sure you have Media Player Classic (make sure it is 32bit), download it [here](http://mpc-hc.org/)

2. Install Lightpack filter either installation or package extraction ([here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Installation))

# Edit Media Player Classic Settings

1. Open the application, right-click anywhere on the application and then click options ![Opening settings](http://i.imgur.com/WVpXlJz.png)

2. Click **External Filters** from the navigation ![External filters](http://i.imgur.com/WAfbsqr.png)

3. Click **Add Filter** to look for the Lightpack filter ![Add filter](http://i.imgur.com/xJYsZOV.png)

4. Find the **Lightpack** filter and press ok ![Finding filter](http://i.imgur.com/GvqiTrr.png)

5. Make sure Lightpack is checked and Prefer ![Checked and prefer](http://i.imgur.com/TS9sevF.png)

6. Press ok and exit the application

7. You can now play the video. To setup Lightpack LED location, view interface usage [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Usage)

# Issues with MPC and Other Filters

- Crash
do not use internal subs
Lightpack -> directsubs

- Upside down
do not use internal subs
Lightpack -> directsubs -> ffdshow

- Stops rendering
do not use internal subs
ffdshow -> directsubs -> lightpack
