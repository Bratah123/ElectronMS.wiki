## Provided for reference  
You may find this menu by going to `Run` -> `Edit Configurations...`

![Configuration](https://i.imgur.com/kAhZ8aj.png)

Note that since the repository name is `ElectronMS`, and the repository contains a folder of the same name, Git will tend to create the `ElectronMS` working directory *inside* of another other `ElectronMS` folder. This is an issue inherited from AzureMS, and the project needs to be configured to use the inner `ElectronMS` folder as the working directory.