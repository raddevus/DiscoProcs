## Important NOTE
To build and run this project you'll need my other repo (.NET assembly / .DLL) located at: [https://github.com/raddevus/NlSysInfo](https://github.com/raddevus/NlSysInfo)
### libwebkitgtk2
You need the gtk library : lib64webkit2gtk4.1.x86_64  GTK+ port of WebKit web browser engine for old libraries

## 
## C# .NET Core (net8.x)
This project is written in C# & is built & runs on .net core 8.x

## Fully Cross-Platform
This app is built on [TryPhotino.io](https://www.tryphotino.io/) and runs on all Big-3 Operating Systems.
Runs on macOS, Linux, Windows
Just build and run on any platform

## Creates Sqlite DB & Tables
This project will create a sqlite db on your system.<br/>
It will create the sqlite db in your user share using the SpecialFolder LocalApplicationData<br/>
Ex. (linux) `/home/<user-name>/.local/share` <br/>
The sqlite filename is: `nlsysinfo.db`

## DiscoProcs Build Steps
You will need to :
1) get the DiscoProcs source (repo link above)
2) create a directory named `external` in the DiscoProcs project folder
3) get and build the NlSysInfo project
4) Copy the DLL (NlSysInfo.dll) to the `DiscoProcs/external` folder<br/>
  You'll find the dll in the `NlSysInfo/NlSysInfo/bin/Debug/net8.0` directory
6) Build & run DiscoProcs (`$ dotnet run`)

## Updates 2024-12-18
1. Added ability to Find Proc By Name - right-click the proc list, select context menu item then search by text
2. Added ability to Get Special Folders (via new "More..." menu on upper left) -- see snapshot below
3. Add ability to view all Environment Variables (also available via "More..." menu) -- see snapshot below

![image](https://github.com/user-attachments/assets/cc31225b-3f51-4f3e-b13d-4b40730f2f25)

## Get Special Folders Result

![image](https://github.com/user-attachments/assets/869f3bb6-fe48-4b08-b8f5-827ed48f872c)

## Get All Environment Variables

![image](https://github.com/user-attachments/assets/0281753d-0559-48bd-aa6a-ad3e276fd541)

## Updates 2024-12-12
1. Added a (right-click) context menu on the list of processes.
2. Added the ability to view the history of your process snapshots (data saved in your sqlite db)
3. Click the process you want to examine, right-click for menu, select "Get Proc History"
4. The System tab will open and display the changes (if any).
5. Notice that the filehash changed -- which means the exe file behind the proc changed. (see next two snapshots)
   

![image](https://github.com/user-attachments/assets/3dd75213-1d6c-46d1-a371-c7262853cde5)


![image](https://github.com/user-attachments/assets/78a3be29-a8c7-4fcf-ac6e-54d2c5d153bd)



## DiscoProcs Usage - So Far
![DiscoProcsExplained](https://github.com/user-attachments/assets/06918739-69c8-4283-9967-1462399e8ff0)

## Update 2024-12-10
### Added Context Menu
Now you can right-click the Process List and you'll get two menu options for things you can do.
1. Save Selected Procs
2. Kill (selected) Process -- NOTE: there is no warning, selecting the menu item will attempt to kill the process
![image](https://github.com/user-attachments/assets/972c367a-1ff7-46a8-ab90-ed3419622fc8)
