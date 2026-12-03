# Week 02 | Computer Networks and The Internet

# Task 1. Knowledge Test

<img width="960" height="600" alt="week2-score png" src="https://github.com/user-attachments/assets/c62638f7-f4c9-4262-925b-d6b0ef1211f0" />
Fig 1: Week2 Knowledge test

# Task 2. View Your Computer Information

In Task 2, I have used the Windows Powershell to view the information about Computer Hardware and Operating System. The commands used are: 
To check processor: get-Ciminstance win32_processor | select-object Name, NumberofCores

To check Osversion: get-computerinfo | select-object OsName, OsVersion, OsArchitecture

To check RAM: get-Ciminstance win32_physicalmemory | select-object Capacity, Speed

To check Disk size: get-Ciminstance win32_Logicaldisk -Filter "DriveType=3" | select-object DeviceId, Size, Freespace

After running above comments in Windows Powershell, I get the following information.

Processor(CPU): Name: 13th Gen Intel(R) Core(TM) i7-1360p, Numberofforces: 12

Operating System: OsName: Microsoft Windows 11 Home, Osversion: 10.0.26300, OsArchitecture: 64-bit

RAM: Capacity: 2147483648, Speed: 8600

Disk Sizes: DeviceID: C, Size: 474910552064, Freespace: 356698951680 
            DeviceID: E, Size: 210940981248, Freespace: 210836643840

<img width="960" height="600" alt="week2-task2 png" src="https://github.com/user-attachments/assets/e46b7892-d932-4a6e-a8f9-427df72a6640" />
Fig 2: Computer Information    

# Task 3. Deploy Linux Web Server in VirtualBox 

1. Boot manager is the software that starts the operating system by loading the Linux Karnel. A common Boot manager is GRUB(Grand Unified Bootloader). we have to give the command: ls -la /boot/grub

<img width="720" height="400" alt="VirtualBox_COIT20246 OpenWRT T2" src="https://github.com/user-attachments/assets/6ca823c5-fe97-4303-afdb-69d77384322a" />

Fig 3: Bootfiles

2. VirtualBox allows users to use multiple operating systems in one Physical Computer. It creates virtual computers called virtual machines, contains hardware such as Processor, Memory, and Storage. Openwrt is Linux-based operating systems designed mainly for routers and networking devices. It provides features such as Network Management, Firewall configuration, routing, and wireless networking.

Linux Karnel: To find Linux karnel version: command: Uname -r, Output: 5.10.161.

<img width="720" height="400" alt="VirtualBox_COIT20246 OpenWRT T2 f2" src="https://github.com/user-attachments/assets/1ef50213-2d4a-4f66-91c0-182e92113d92" />

Fig 4: Linux Karnel

<img width="720" height="400" alt="VirtualBox_COIT20246 OpenWRT T2 2023_04_12_2026_00_08_23" src="https://github.com/user-attachments/assets/eea3c2c7-9c34-4d14-9b0c-1e29f439385e" />

Fig 5: Grub

Promt: Give short note discription on VirtualBox and OpenWRT.

AI Generated Discription:

VirtualBox is a virtualisation program that allows users to run multiple operating systems on one physical computer. It creates virtual computers called virtual machines, which have virtual hardware such as processors, memory, storage and network adapters. This allows students and IT professionals to experiment with different operating systems without needing separate physical computers. OpenWRT is a Linux-based operating system designed mainly for routers and networking devices. It provides features such as network management, firewall configuration, wireless networking and routing. It is open-source software, meaning users can access, modify and customise its source code.


# Task 4. Browse to OpenWRT Websites

<img width="960" height="600" alt="OpenWRT" src="https://github.com/user-attachments/assets/de2a013c-b2e6-4626-91d1-67adf5e9b360" />

Fig 6: OpenWRT









            
