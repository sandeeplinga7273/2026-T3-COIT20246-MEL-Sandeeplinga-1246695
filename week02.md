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

            
