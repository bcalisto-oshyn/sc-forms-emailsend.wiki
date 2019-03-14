# Sitecore Forms Send Email Action Reference

## Development Requirements

- Visual Studio 2017 with .NET Framework 4.6.2
- Configure Sitecore NuGet source (https://sitecore.myget.org/F/sc-packages/api/v3/index.json) in VS2017
- Local Sitecore 9 installation for testing

## Environment Setup

- Clone repository to local machine
- Upload the `ItemPackages\Sitecore Forms Send Email Action Items.zip` to your local Sitecore 9 instance
- Install the `Sitecore Forms Send Email Action Items.zip` package in your Sitecore 9 instance
- Make sure you update the Sitecore NuGet packages in the solution to match your target Sitecore 9 version (the version being used in the checked-in project is 9.0.171219, that is Sitecore 9.0 Update-1)
- Build the solution
- Copy the compiled `Oshyn.Modules.Forms.EmailSubmitAction.dll` (and .pdb if you are debugging) to your Sitecore 9 installation `Website\bin` directory.
- Copy file `sitecore\shell\client\Applications\FormsBuilder\Layouts\Actions\SendEmail.js` to the same location in your Sitecore 9 installation (create the appropriate folders if needed).

## Quick Reference

### Oshyn.Modules.Forms.EmailSubmitAction

- `Actions\SendEmailAction.cs` contains the full logic of the Send Email action.
- `Models\CustomSmtpModel.cs` is an object for custom SMTP configuration.
- `Models\SendEmailModel.cs` is an encapsulation of the data to send in an email.
- `sitecore\shell\client\Applications\FormsBuilder\Layouts\Actions\SendEmail.js` contains the front-end logic to display the action's interface to the user (uses Sitecore SPEAK)

### Oshyn.Modules.Forms.EmailSubmitAction.Tests

- `Invoke\InvokeSendEmailAction.cs` contains a wrapper for the `SendEmailAction.cs` file so it can be tested.
- `SendEmailActionTests.cs` contains very simple XUnit tests for the module.
- You will need a valid `license.xml` to be able to run tests. Place it at the same level as the test project's csproj file.