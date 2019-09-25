With rclone-browser data can be transferred not only to/from local drive to cloud but also between two cloud remotes. Perfect when we either create additional backup or migrate data from one cloud to another.

Let's say we want to transfer folder from OneDrive to Google Drive.

We go to OneDrive remote

![alt text](https://github.com/kapitainsky/RcloneBrowser/wiki/images/s27.png)

select folder we want to copy (test in our example) and click **Download**

![alt text](https://github.com/kapitainsky/RcloneBrowser/wiki/images/s28.png)

now only select and copy (ctrl-C) value from Source field then click **Cancel**

![alt text](https://github.com/kapitainsky/RcloneBrowser/wiki/images/s29.png)

go to Google remote

![alt text](https://github.com/kapitainsky/RcloneBrowser/wiki/images/s30.png)

chose folder where we want to upload data (test1) and click **Upload**

![alt text](https://github.com/kapitainsky/RcloneBrowser/wiki/images/s31.png)

now instead of selecting file/folder from local drive we just paste (ctrl-V) OneDrive connection string into Source field

![alt text](https://github.com/kapitainsky/RcloneBrowser/wiki/images/s32.png)

As soon as we press **Run** our test folder from Onedrive will be copied to GoogleDrive test1 folder.

