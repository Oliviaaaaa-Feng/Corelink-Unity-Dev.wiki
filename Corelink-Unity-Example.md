## **Introduction**

Our project involves using Corelink server to send and receive real-time motion-tracking data. Our work this semester is mainly divided into three stages: sending real-time data using a Node.js sender and receiving the data in Unity and applying it to a GameObject, motion tracking using Corelink server with data from Motive, and applying the data to 21 spheres, and finally applying the data to a skeleton with 21 bones.

## **Sending and Receiving Real-time Data using Corelink Server**

For our first test case, we used a Node.js sender to send real-time data to Unity through Corelink server. The data is then applied to a GameObject. To illustrate the functionality of this test case, we included a sample code that creates a pulsing circle using the data received from Node.js.
#### Steps
- Download the Unity package and open it in Unity
- Run simple_udp_sender_pulsing.js
- Click on play in Unity

[Pulsing Sphere Example Repo](https://github.com/Oliviaaaaa-Feng/Corelink-Unity-Dev/tree/main/Pulsing%20Circle%20Example)

## **Motion Tracking using Corelink Server**

We use Motive to get the motion tracking data, and then we use sampleClient.cpp to decode and transfer the data to Unity through Corelink server. We receive 63 data points each time. It represents position of 21 bones. Each set of three data points represents the position (x, y, z) of a bone. The data is in the following format:
```
-0.431733 0.874897 -1.115012 -0.436535 0.944178 -1.098866 -0.448284 1.056828 -1.087505
 -0.435808 1.205686 -1.143918 -0.508206 1.305639 -1.193446 -0.427491 1.169148 -1.094281
 -0.389178 1.261202 -0.971903 -0.358317 1.271564 -0.724329 -0.307381 1.381147 -0.573119
 -0.435945 1.145347 -1.158953 -0.485365 1.118221 -1.306399 -0.588452 1.007333 -1.504967
 -0.672316 0.941816 -1.669193 -0.440694 0.854679 -1.030921 -0.462632 0.413419 -1.076108
 -0.429504 0.108554 -1.138782 -0.422773 0.895115 -1.199103 -0.378092 0.577240 -1.506011
 -0.336835 0.368288 -1.735369 -0.523976 0.023756 -1.074834 -0.402302 0.341926 -1.858755
```
## **Sphere Version**

We apply the data on 21 spheres, each representing a body part. Each sphere will move simultaneously with the corresponding body part. This allowed us to visualize the motion-tracking data in Unity in real-time.
#### Steps
- Download the SphereVersion.unitypackage and open it in Unity
- Run Motive (a motion capture software) on a machine
- Run sampleClient.cpp on that machine to decode and transfer data
- Click on play in Unity

[Sphere Version Repo](https://github.com/Oliviaaaaa-Feng/Corelink-Unity-Dev/tree/main/%20Motion%20Tracking%20Sphere%20Version)

<img width="195" alt="Screenshot 2025-01-05 at 20 26 41" src="https://github.com/user-attachments/assets/7a5b786e-c3ee-46d8-8db6-ae374349e6a5" />

## **Skeleton Version**

We apply the data to a skeleton that has 21 bones. The skeleton will simulate the movement of the person wearing the motion-tracking suit in real-time. The order of the bones (RigidBody) is as follows:
```
RigidBody (Bone) Count : 21
  RigidBody Name : Skeleton 02_Hip
  RigidBody ID : 1
  RigidBody Parent ID : 0
  Parent Offset : -0.00,0.80,0.00
  RigidBody Name : Skeleton 02_Ab
  RigidBody ID : 2
  RigidBody Parent ID : 1
  Parent Offset : -0.00,0.07,0.00
  RigidBody Name : Skeleton 02_Chest
  RigidBody ID : 3
  RigidBody Parent ID : 2
  Parent Offset : -0.00,0.14,0.00
  RigidBody Name : Skeleton 02_Neck
  RigidBody ID : 4
  RigidBody Parent ID : 3
  Parent Offset : -0.00,0.16,0.00
  RigidBody Name : Skeleton 02_Head
  RigidBody ID : 5
  RigidBody Parent ID : 4
  Parent Offset : -0.00,0.13,0.02
  RigidBody Name : Skeleton 02_LShoulder
  RigidBody ID : 6
  RigidBody Parent ID : 3
  Parent Offset : 0.03,0.11,-0.01
  RigidBody Name : Skeleton 02_LUArm
  RigidBody ID : 7
  RigidBody Parent ID : 6
  Parent Offset : 0.16,0.00,0.00
  RigidBody Name : Skeleton 02_LFArm
  RigidBody ID : 8
  RigidBody Parent ID : 7
  Parent Offset : 0.25,0.00,0.00
  RigidBody Name : Skeleton 02_LHand
  RigidBody ID : 9
  RigidBody Parent ID : 8
  Parent Offset : 0.19,0.00,0.00
  RigidBody Name : Skeleton 02_RShoulder
  RigidBody ID : 10
  RigidBody Parent ID : 3
  Parent Offset : -0.03,0.11,-0.01
  RigidBody Name : Skeleton 02_RUArm
  RigidBody ID : 11
  RigidBody Parent ID : 10
  Parent Offset : -0.16,0.00,0.00
  RigidBody Name : Skeleton 02_RFArm
  RigidBody ID : 12
  RigidBody Parent ID : 11
  Parent Offset : -0.25,0.00,0.00
  RigidBody Name : Skeleton 02_RHand
  RigidBody ID : 13
  RigidBody Parent ID : 12
  Parent Offset : -0.19,0.00,0.00
  RigidBody Name : Skeleton 02_LThigh
  RigidBody ID : 14
  RigidBody Parent ID : 1
  Parent Offset : 0.09,0.00,0.00
  RigidBody Name : Skeleton 02_LShin
  RigidBody ID : 15
  RigidBody Parent ID : 14
  Parent Offset : -0.00,-0.44,0.00
  RigidBody Name : Skeleton 02_LFoot
  RigidBody ID : 16
  RigidBody Parent ID : 15
  Parent Offset : -0.00,-0.31,0.00
  RigidBody Name : Skeleton 02_RThigh
  RigidBody ID : 18
  RigidBody Parent ID : 1
  Parent Offset : -0.09,0.00,0.00
  RigidBody Name : Skeleton 02_RShin
  RigidBody ID : 19
  RigidBody Parent ID : 18
  Parent Offset : -0.00,-0.44,0.00
  RigidBody Name : Skeleton 02_RFoot
  RigidBody ID : 20
  RigidBody Parent ID : 19
  Parent Offset : -0.00,-0.31,0.00
  RigidBody Name : Skeleton 02_LToe
  RigidBody ID : 17
  RigidBody Parent ID : 16
  Parent Offset : -0.00,-0.06,0.13
  RigidBody Name : Skeleton 02_RToe
  RigidBody ID : 21
  RigidBody Parent ID : 20
  Parent Offset : -0.00,-0.06,0.13

```
#### Steps
- Download the SkeletonVersion.unitypackage and open it in Unity
- Run Motive (a motion capture software) on a machine
- Run sampleClient.cpp on that machine to decode and transfer data
- Click on play in Unity

[Skeleton Version Repo](https://github.com/Oliviaaaaa-Feng/Corelink-Unity-Dev/tree/main/Motion%20Tracking%20Skeleton%20Version)

The skeleton will move as below:

![skeleton](https://github.com/user-attachments/assets/01529121-18c0-47ac-bc7f-5883ca98a5d0)

#### The newest demo:
- The left window is the Motive
- The bottom window is the data we converted and transferred
- The right window is the Unity

![899je3](https://github.com/user-attachments/assets/ca4ab4a3-0057-481f-9bc3-10b44bf56577)

This is a skeleton with separate bones.

![899jiz](https://github.com/user-attachments/assets/44923204-cc8a-4598-9314-3ad961496bb3)

This is a skinned skeleton

## **Improvements**

There is still some problem with the scale of the skeleton in Unity due to the different settings and systems between Motive and Unity. We will try to fix this problem next semester. Also, we will work on the VR mode to provide an immersive way to visualize the captured data.
