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

Install the new registrar ”**ISPAPI vx.y.z**”, and enter your HEXONET credentials. You can create your account [here](https://www.hexonet.net/sign-up)

If you want to use the “TestMode”, you have to create your OT&E account [here](https://www.hexonet.net/signup-ote)

To enter your credentials, go to

`Settings > Modules > Installed > Ispapi module → Manage > Add Account`

You can add multiple accounts there. Check ‘Sandbox’ if it represents your OT&E account.

![credentials](https://www.hexonet.net/files/blesta/registrar/reseller_credentials.png)



> **Make sure that the account you are using is set to renewal mode AUTOEXPIRE in your Control Panel, otherwise, domains might be renewed without being paid for by the customer**

## Domain Contact Verification / IRTP

Inter-Registrar Transfer Policy (IRTP). It governs the domain name transfers between ICANN registrars. The IRTP includes changes to domain ownership. Small changes to domain name’s registrar first name, last name, organization and email address may trigger the validation process.

Have a read more about IRTP [here](https://wiki.hexonet.net/wiki/IRTP)

At the moment this feature is not supported by Blesta. In order to make it possible for our customers to trigger the validation process, we provide the following procedure:

"You have to obtain verifiable DA status to act on behalf of the new registrant of a domain name. To do that:

* navigate on the control panel: `Reseller Settings > Domain Settings`. Under the "gTLD Inter-Registrar Transfer Policy" section first read the terms, implement the legal changes, and finally verify your Designated Agent status and your wish to alter the ModifyDomain command for IRTP compliance.

* Whenever your customer evokes a material change of registrant, the Reseller must submit the change as the DA for the new registrant.

* The prior (old) registrant will always be sent an authorization email, and they will have fourteen (14) days to confirm the change.

* The opt-out of the sixty (60) transfer lock is enabled for module Resellers by default. However, if a Reseller wishes to opt-IN (disable the automatic opt-out) to the registrar transfer lock so that they can immediately process Change of Registrant requests with added security (for Change of Registrant when email addresses are not working), resellers can simply enable the checkbox stating "Disable the automatic opt-out. Registrant changes are processed in realtime, but domains will also get transfer-locked for 60 days. Dependant on fallback being enabled."


## How to sell domains using Blesta and HEXONET

This [link](https://docs.blesta.com/display/user/Selling+Domains) provides general information on how you can sell domains using Blesta and a registrar module.

In the following, you will find example configuration settings for our ISPAPI registrar module in Blesta.

### Create a package group

`Packages > Package Groups > + > Create Group`

Example:

![CreatePackageGroup](https://www.hexonet.net/files/blesta/registrar/package_group.png)

### Create package

Create a package for each TLD.

`Packages > Browse Packages > + >`

A package contains the TLD, its pricing, the assigned registrar module, a default nameserver configuration etc.

**Basic section of a package**

![BasicSection](https://www.hexonet.net/files/blesta/registrar/package_basic_section.png)

**Module options**

![BasicModuleOptions](https://www.hexonet.net/files/blesta/registrar/package_module_options.png)

**Pricing**

![PackagePricing](https://www.hexonet.net/files/blesta/registrar/package_pricing.png)

You will find your pricing for TLDs in the HEXONET control panel under your account. Click on your account name at the top right corner `> Billing > Prices & Costs > Domains`

Note: Please notice that the default registration and renewal period is set to one year (1Y) at HEXONET.

**Group Membership**

If you wish to group your package under the created package group, select ‘Select from Available Groups” and move the group from the right to left multi-select box.

![PackageGroupMembership](https://www.hexonet.net/files/blesta/registrar/pckage_group_memebership.png)

## Create order form
`Packages > Order Forms > + > Add Form`

**Basic**

![OrderFormBasic](https://www.hexonet.net/files/blesta/registrar/order_form_basic.png)

Set ‘Type’ to ‘Domain and Other’ for selling domains in the order form.

**Template**

Select a template of your choice. Template selection and configuration of other available options are described [here](https://docs.blesta.com/display/user/Selling+Domains) in more details in the section ‘Create an order form > Basic’.

![OrderFormTemplate](https://www.hexonet.net/files/blesta/registrar/order_form_template.png)

**Domain Package Group**

![DomainPackageGroup](https://www.hexonet.net/files/blesta/registrar/order_form_domain_package_group.png)

In the ‘Domain Package Group‘ section, select your package group under ‘Domain Package Group’. 
‘Package Group’ section is only required when you want to sell hosting as well as domains. 
In our example, we are only focusing on selling domains, so that we do not assign a group there.

**Currencies and Gateways**

See the [Blesta documentation](https://docs.blesta.com/display/user/Selling+Domains).

![OrderFormCurrenciesGateways](https://www.hexonet.net/files/blesta/registrar/order_form_currencies_gateways.png)

## Search example

`On the Blesta client area > Order`

Type your term, check TLDs from the selection and click on ‘Check Availability’. To transfer a domain click on ‘Transfer’ button.

![SearchExample](https://www.hexonet.net/files/blesta/registrar/search_example.png)


## Add/Transfer Domain on Admin area 

In the admin area, go to 

`Clients > select your client >  Add Service >  select package from the package group > Continue`

Enter the Term, Status as Active, Domain Name and Nameservers. Click on Continue. On the next page, click on ‘Add Service’ to register the domain name.

![AdminAreaAddDomain](https://www.hexonet.net/files/blesta/registrar/add_domain_admin_area.png)

To transfer a domain, click on the ‘Transfer’ radio button. It allows you to enter the EPP code for the domain name.

![TransferDomainAdminArea](https://www.hexonet.net/files/blesta/registrar/transfer_domain_admin_area.png)

![AdminAreaAddDomain](https://www.hexonet.net/files/blesta/registrar/add_domain_admin_area_01.png)

## Manage Domain Names

`Clients > select your client >  Manage >`

**Domain information at HEXONET**

Domain information at HEXONET includes status and expiry date of a domain at HEXONET. You can find it under ‘Basic Options’ page of a domain name.

![ManageDomain](https://www.hexonet.net/files/blesta/registrar/manage_domain.png)

**Renew  a Domain**

To manually renew a domain from Blesta, select time period from the drop down list and click on ‘Save’ in the ‘Basic Options’ page of a domain name.

![RenewDomain](https://www.hexonet.net/files/blesta/registrar/renew_domain.png)

**The contact information of a domain**

`Clients > select your client >  Manage >   Whois`

The contact information of a registered domain name can be found in the ‘Whois’ tab. The ISPAPI registrar module allows you to modify the contact information and save the changes. These changes automatically sync to the HEXONET system.

![ContactInformation](https://www.hexonet.net/files/blesta/registrar/domain_name_contact_information.png)


**Name Servers of a domain**

`Clients > select your client >  Manage >   Name Servers` 

Name servers of a registered domain name can be found in the ‘Name Servers’ tab. The ISPAPI registrar module allows you to modify this information and save the changes. These changes automatically sync to the HEXONET system.

![Nameservers](https://www.hexonet.net/files/blesta/registrar/domain_name_nameservers.png)

**Settings of a domain**

Settings of a domain include – Registrar Lock, EPP code, Whois Privacy settings.

Whois privacy setting will only be displayed if the TLD supports that setting. These settings of a registered domain can be found in the ‘Settings’ tab.

The ISPAPI registrar module allows you to modify this information and save the changes. These changes automatically sync to the HEXONET system.

![Settings](https://www.hexonet.net/files/blesta/registrar/domain_name_settings.png)

## Additional domain fields

The registration of some extensions requires additional domain fields. (e.g. Legal Type for a .CA domain etc.) in special cases.
Additional fields are already included in the module. When you enter a domain to register, the additional fields will be automatically displayed.

## Support

If you cannot find what you need here, please visit our online wiki or contact our support and we will be happy to assist you.
- **Wiki:** wiki.hexonet.net
- **Technical Support:** https://hexonet.support or help@hexonet.support

