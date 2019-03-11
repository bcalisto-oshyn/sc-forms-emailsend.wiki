# Sitecore Forms Send Email Action Reference

## Development Requirements

- Visual Studio 2017 with .NET Framework 4.6
- Configure Sitecore NuGet source (https://sitecore.myget.org/F/sc-packages/api/v3/index.json) in VS2017
- Local Sitecore 9 installation for testing

## Environment Setup

- Clone repository to local machine
- Upload the `ItemPackages\Sitecore Forms Send Email Action Items.zip` to your local Sitecore 9 instance
- Install the `Sitecore Forms Send Email Action Items.zip` package in your Sitecore 9 instance
- Make sure you update the Sitecore NuGet packages in the solution to match your target Sitecore 9 version (the version being used in the checked-in project is 9.0.171219, that is Sitecore 9.0 Update-1)
- Build the solution
- Copy the compiled Oshyn.Modules.Forms.EmailSubmitAction.dll (and .pdb if you are debugging) to your Sitecore 9 `Website\bin` directory.