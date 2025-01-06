This document records the way of transferring Motion Capture Data.

## **Steps**
- Install the Chrome Remote Desktop extension
- Login to the Google account: frl.optitrack@gmail.com
- Click the Chrome Remote Desktop extension and you should see the page below:

<img width="917" alt="Screenshot 2025-01-05 at 20 16 05" src="https://github.com/user-attachments/assets/d279eab8-9d72-45cb-b10b-b403ebc84e76" />

- Click the Remote devices Optitrack-FRL, and input the password. Now you should be able to remotely access the MoCap PC.

- Open the Motive application and choose the motion tracking recording you want to use.

<img width="376" alt="Screenshot 2025-01-05 at 20 17 14" src="https://github.com/user-attachments/assets/6179d24a-2828-46ae-83ee-5ff4272a7894" />

- Click play at the bottom of the screen to play the recording.

<img width="915" alt="Screenshot 2025-01-05 at 20 18 13" src="https://github.com/user-attachments/assets/5094bf52-6752-40d9-b474-78fa59d0b319" />

- Open the Visual Studio 2022
- Open the SampleClient.vcxproj

<img width="911" alt="Screenshot 2025-01-05 at 20 18 57" src="https://github.com/user-attachments/assets/e94d80e7-e05b-4b51-b653-2b474b4122a7" />

- Press the Local Window Debugger on the top, and a shell window will pop up.

<img width="914" alt="Screenshot 2025-01-05 at 20 19 21" src="https://github.com/user-attachments/assets/2dcc3560-0a97-4fe2-8c24-e893726c629b" />

- Hit 1 on the keyboard, and now you should see the data points from Motive printed on your screen. (Make sure the Motive recording is running at the same time)

<img width="915" alt="Screenshot 2025-01-05 at 20 21 32" src="https://github.com/user-attachments/assets/39620d9e-a9c7-440b-bb60-a2b265191187" />

- Now you can try to receive these data on your computer.
- For Unity, there is a demo that you can try. Download the [SkeletonVersion.unitypackage](https://dev.hsrn.nyu.edu/vip/ar-vr/corelink-unity-dev/-/tree/main/Motion%20Tracking%20Skeleton%20Version?ref_type=heads) from GitHub and play it at the same time.