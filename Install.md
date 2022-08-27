# General
The installation of the software needs some additional work as the software packages are not digitally signed, here are the OS-specific instructions.

# Linux install
1. Download the AppImage from [Releases](https://github.com/VPKSoft/amp-multi/releases)
2. Make the AppImage executable: `chmod +x chmod +x amp.-x86_64.AppImage`
3. Run the application: `./amp.-x86_64.AppImage`

## Dependencies
You might need to install [FUSE](https://github.com/AppImage/AppImageKit/wiki/FUSE): `sudo apt install libfuse2`

## AppImage desktop integration
For desktop integration, install the [AppImageLauncher](https://github.com/TheAssassin/AppImageLauncher/wiki). This enables the icon display, etc.
![image](https://user-images.githubusercontent.com/40712699/187022191-f9833047-f09e-4a0a-a348-0fc279809e5c.png)

*This was tested on clean Ubuntu install (Ubuntu 22.04.1 LTS)*

# Windows install
1. Download `setup_amp.exe` installer from [Releases](https://github.com/VPKSoft/amp-multi/releases)
2. Run the installer, you will be prompted with this warning:

   
   ![image](https://user-images.githubusercontent.com/40712699/185759478-d350318a-6cdd-4476-8564-08110b60fae5.png)


   *Select More info* 
   
   *Select Run anyway*

   ![image](https://user-images.githubusercontent.com/40712699/185759496-9c89c50d-abff-493a-9945-d101b9ea6745.png)

3. By default select

    * Next >
    * I Agree
    * Next >
    * Install
    * Next >
    * Finish


   ![image](https://user-images.githubusercontent.com/40712699/185759507-8c558e60-43d6-4fde-b80f-f83715a5dbc9.png)


## Dependencies
[.NET 6](https://dotnet.microsoft.com/en-us/download) is required.

### Notes
No elevated privileges are required for the installation as the installer installs the software only for current user.

Additionally Windows Security needs to be allowed to run the file:

![image](https://user-images.githubusercontent.com/40712699/185759527-6fffa965-0999-4359-ab2c-e2d2fb90cfe6.png)

*Tested with Windows 11 Pro, OS build 21996.1, Windows Feature Experience Pack 321.14700.0.3*

# macOS install
1. Download the `amp.zip` zip package from [Releases](https://github.com/VPKSoft/amp-multi/releases)
2. Extract the zip package. You might get a notification suggesting moving the `amp.app` to Bin:

   ![image](https://user-images.githubusercontent.com/40712699/185759541-11d7ced4-bd48-4f9a-85cc-a636be03ec3d.png)

   *Select Cancel*
3. Run: `xattr -c amp\#.app/`
4. Now just start the application, this case it is extracted to desktop:

   ![image](https://user-images.githubusercontent.com/40712699/185759549-5fe66bc8-d09f-444f-82ad-65ffd4f0daeb.png)


## Dependencies
[.NET 6](https://dotnet.microsoft.com/en-us/download) is required.

*This was tested on macOS Catalina Version 10.15.7 (19H15)*
