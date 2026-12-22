# VOILA MEA Form Studio – 30-day trial

Form Studio lets you design SharePoint forms and migrate InfoPath forms to classic SharePoint.
This download is a **free 30-day trial** for testing.

**[Download the trial package (zip)](https://github.com/maiomardesouki/VoilaMEA-FormStudio-Trial/releases/latest/download/VOILA-MEA-Form-Studio-Trial.zip)**

## How the trial works

- The trial starts when the solution is first deployed on your SharePoint farm and lasts **30 days**.
  Deploying again does not restart it.
- During the trial, Form Studio and every form show a yellow bar with the date the trial expires.
- When the trial ends, Form Studio, InfoPath Migration and the forms made with them stop working and show a message.
  Your lists and the data in them are kept.
- To keep using Form Studio, buy a license at **[www.voilamea.com](https://www.voilamea.com)**.
  Enter the license key you receive in Central Administration; nothing needs to be reinstalled.

## Requirements

- SharePoint Server 2019 or SharePoint Server Subscription Edition, with a classic site collection (for example a team site).
- A farm administrator account. Run the steps on a SharePoint server.

## Install

1. Extract the zip to a folder on a SharePoint server, for example `C:\FormStudioTrial`.
2. Open **SharePoint Management Shell** as administrator (or Windows PowerShell, not PowerShell 7).
3. Run:

   ```powershell
   cd C:\FormStudioTrial
   .\Deploy-SampleForm.ps1 -WspPath .\SampleForm.wsp
   ```

   The script lists your web applications and site collections and asks where to install Form Studio.
   Deploying restarts the web application, so its sites are unavailable for a minute or two.
4. On the site you chose, edit a page and add the **Sample Form** web part (group **Microsoft Forms**).

The trial's end date and your farm's details are shown in Central Administration > General Application Settings >
VOILA MEA Form Studio > Manage the Form Studio license.

## Remove

```powershell
Uninstall-SPSolution -Identity SampleForm.wsp -AllWebApplications -Confirm:$false
# wait until the job finishes, then
Remove-SPSolution -Identity SampleForm.wsp -Confirm:$false
```

© VOILA MEA. This trial is provided for evaluation only. [www.voilamea.com](https://www.voilamea.com)
