## Installation
Copy all files from the install/ subdirectory to your Blesta directory, while keeping the folder structure intact. 

E.g.

`install/components/modules/ispapi/ispapi.php`
`=> Your_Blesta_Directory/components/modules/ispapi/ispapi.php`

## Set up a Cron Job
In order to automate tasks within Blesta, a cron job must be created.
More information on how to set up the cron job, can be found here [(section 4)](https://docs.blesta.com/display/user/Installing+Blesta)

## Configuration
### Reseller Credentials
In the Blesta Admin area, go to
`Settings > Modules > Available`

Install the new registrar ”ISPAPI vx.y.z”, and enter your HEXONET credentials. You can create your account [here](https://www.hexonet.net/sign-up)

If you want to use the “TestMode”, you have to create your OT&E account [here](https://www.hexonet.net/signup-ote)

To enter your credentials, go to

`Settings > Modules > Installed > Ispapi module → Manage > Add Account`

You can add multiple accounts there. Check ‘Sandbox’ if it represents your OT&E account.

![credentials](https://www.hexonet.net/files/blesta/registrar/reseller_credentials.png)

`Make sure that the account you are using is set to renewal mode AUTOEXPIRE in your Control Panel, otherwise domains might be renewed without being paid for by the customer`