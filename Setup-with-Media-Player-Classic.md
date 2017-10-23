# Pre-Setup

1. Make sure you have Media Player Classic BE (32bit or 64bit), download it [here](https://www.videohelp.com/software/MPC-BE)

2. Install Lightpack filter either installation or package extraction ([here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Installation))

# Edit Media Player Classic Settings

1. Open the application, right-click anywhere on the application and then click options ![Opening settings](http://i.imgur.com/WVpXlJz.png)

2. Click **External Filters** from the navigation ![External filters](http://i.imgur.com/hgdSTd9.png)

3. Click **Add Filter** to look for the Lightpack filter ![Add filter](http://i.imgur.com/1JZQOyo.png)

4. Find the **Lightpack** filter and press ok ![Finding filter](http://i.imgur.com/GvqiTrr.png)

5. Make sure Lightpack is checked and Prefer ![Checked and prefer](http://i.imgur.com/uKjgBhf.png)

6. Press ok and exit the application

7. You can now play the video. To setup Lightpack LED location, view interface usage [here](https://github.com/matthewn4444/Lightpack-Filter-and-API/wiki/Usage)

# Issues with MPC and Other Filters

There are compatibility issues with other filters, namely DirectVobSub. Here is a list with the specific configuration.

### Crash on Close
Most likely your MPC's external filters are as follows:

- Lightpack
- DirectVobSub

####Solution

Do one of the following

- Use MPC's internal subtitle render (Options -> Playback -> Check "Use the built-in subtitle renderer"
- Use preview release of [xy-vsfilter](https://code.google.com/p/xy-vsfilter/wiki/Downloads), DO NOT USE STABLE
- Move ***DirectVobSub*** above ***Lightpack***

### Video is Rendered Upside-down
Most likely your MPC's external filters are as follows:

- Lightpack
- DirectVobSub
- FFDshow (raw) video filter

####Solution
Do one of the following

- Use MPC's internal subtitle render (Options -> Playback -> Check "Use the built-in subtitle renderer"
- Use preview release of [xy-vsfilter](https://code.google.com/p/xy-vsfilter/wiki/Downloads), DO NOT USE STABLE

### Video Stops Rendering (Audio plays)
Most likely your MPC's external filters are as follows:

- FFDshow (raw) video filter
- DirectVobSub
- Lightpack

####Solution
Do one of the following

- Use MPC's internal subtitle render (Options -> Playback -> Check "Use the built-in subtitle renderer"
- Use preview release of [xy-vsfilter](https://code.google.com/p/xy-vsfilter/wiki/Downloads), DO NOT USE STABLE
- Turn off SVP (this is not the best choice :D )