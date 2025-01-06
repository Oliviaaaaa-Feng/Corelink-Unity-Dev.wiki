This document records the way of transferring Motion Capture Data.

## **Steps**
- Install the Chrome Remote Desktop extension
- Login to the Google account: frl.optitrack@gmail.com
- Click the Chrome Remote Desktop extension and you should see the page below:

<img width="917" alt="Screenshot 2025-01-05 at 20 16 05" src="https://github.com/user-attachments/assets/d279eab8-9d72-45cb-b10b-b403ebc84e76" />

- Click the Remote devices Optitrack-FRL, and input the password. Now you should be able to remotely access the MoCap PC.

- Open the Motive application and choose the motion tracking recording you want to use.

![Screenshot_2023-10-11_at_19.50.52](uploads/684f46f3469c82da28a116dbb94f9b07/Screenshot_2023-10-11_at_19.50.52.png)

- Click play at the bottom of the screen to play the recording.

![Screenshot_2023-10-11_at_19.52.03](uploads/9b3df73ee5672b3021ae618d6afce16e/Screenshot_2023-10-11_at_19.52.03.png)

- Open the Visual Studio 2022
- Open the SampleClient.vcxproj

![Screenshot_2023-10-11_at_19.55.07](uploads/9727532152b9745048ca1d6db192336d/Screenshot_2023-10-11_at_19.55.07.png)

- Press the Local Window Debugger on the top, and a shell window will pop up.

![Screenshot_2023-10-11_at_19.55.59](uploads/41ed8d0ded35ab3bc978fda68b70a32d/Screenshot_2023-10-11_at_19.55.59.png)

- Hit 1 on the keyboard, and now you should see the data points from Motive printed on your screen. (Make sure the Motive recording is running at the same time)

![Screenshot_2023-10-11_at_20.01.31](uploads/5af22c988ef4167d46b173f3a0f8fb0b/Screenshot_2023-10-11_at_20.01.31.png)

- Now you can try to receive these data on your computer.
- For Unity, there is a demo that you can try. Download the [SkeletonVersion.unitypackage](https://dev.hsrn.nyu.edu/vip/ar-vr/corelink-unity-dev/-/tree/main/Motion%20Tracking%20Skeleton%20Version?ref_type=heads) from Gitlab and play it at the same time.