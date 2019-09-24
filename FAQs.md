**1. How can I add more TLDs than listed in the Blesta ISPAPI registrar module?**

You can add more TLDs to the module. Please add in this file: <module>/config/ispapi.php
These are the TLDs supported by HEXONET: https://www.hexonet.net/resellers/domains
You can choose from this list.

**2. I tried to register a domain name with my existing/in use namserver. But registrar module throws an error: Object does not exist. What is the reason for this issue?**

It might be that you are trying to register a domain in the OTE system and the nameserver does not exists in the ote system. Add the nameserver in the OTE system and try again to register.

**3. How can I import domains from HEXONET to Blesta and manage them via Blesta?**

Unfortunately, at the moment there is no automated way of importing domains from HEXONET to Blesta.

You can add the existing domains under your customer account in Blesta as follows:

On the Blesta admin area > navigate to Clients > select your client > click on 'Add Service' > select your suitable package (assuming you created a package already) > Continue > check 'Do not Invoice', select Term, set Status as 'Active', uncheck 'Provision using the Ispapi module when activated' and  'Send order confirmation email when activated', enter your domain name under 'Domain Name' field, enter Nameservers (which are assigned already your domain name) > Continue >  Add Service

Now, you will be able to see the domain name under the 'Active' list.

**4. How can I import domains from WHMCS to Blesta and manage them via Blesta?**

Blesta provides a plugin called 'Import Manager'. Using this one can import domains from WHMCS to Blesta.
More information about this plugin can be found here: https://docs.blesta.com/display/user/Import+Manager

**5. How/Where can I find about the Blesta details such as version number?**

Navigate to Settings > System > Upgrade Options > click on 'About Blesta' => You will find here verison number and other information.