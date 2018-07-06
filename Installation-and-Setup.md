## Installation
To install, download the latest package installer from the "releases" section. This will add the JSSImporter.py processor to your autopkglib folder, and the python-jss package to `/Library/Application Support/JSSImporter`.

Note: This installation strategy is a change from past JSSImporter versions. See below if you're interested in how.

## Setup
Prior to using the JSSImporter, You will need to add some preferences to your AutoPkg preferences file:
- The URL to your jss
- The username and password of an API privileged user. If you haven't done so already, you'll need to create a service account for JSSImporter to interact with the API as.
	- It is recommended to create a user named something like "AutoPkg". It will need Create, Read, and Update privileges on:
		- Categories
		- Computer Extension Attributes
		- Smart Computer Groups
		- Static Computer Groups
		- Distribution Points (only needs "Read")
		- Packages
		- Policies
		- Scripts
	- This all goes down at "System Settings => JSS User Accounts & Groups". 
        - See note at the bottom of this page about adding the account using the API.
- Your distribution points.

### Example: Adding basic preferences.
The preferences you will definitely need are `JSS_URL`, `API_USERNAME`, and `API_PASSWORD`. You will probably also want to configure distribution points so your packages can get synced to them. Distribution points are covered later.

```
defaults write com.github.autopkg JSS_URL https://test.jss.private:8443
defaults write com.github.autopkg API_USERNAME apiUser
defaults write com.github.autopkg API_PASSWORD apiPassword
```

### SSL

If your JSS uses a self-signed certificate, please consider switching to a real certificate. Please.

The bundled python-jss uses curl for HTTP requests if the [requests](http://python-requests.org/) python module is not available on the system; you can investigate adding the self-signed certificate to a curl.rc file for the user account autopkg runs as. This is left as an exercise for the non-security-minded admin. If you are testing or are running with scissors in YOLO mode, you can disable certificate verification by using the following preference:

```
defaults write com.github.autopkg JSS_VERIFY_SSL -bool false
```

This value defaults to true, because you should want to verify both where you're uploading to and that what you upload isn't harmed in transit. It's worth it before you push this to an installer that runs as root on all the computers you manage.

## Additional Preferences
In addition the URL, user, and password preferences, there are a few others you may want to use.
- `JSS_VERIFY_SSL`: Boolean (True or False). Whether or not to verify SSL traffic. Defaults to `True`, and recommended. (See SSL section above).
- `JSS_SUPPRESS_WARNINGS`: Boolean. Determines whether to suppress urllib3 warnings *when* you are using python requests as the request handler. This has no effect on curl. If you choose not to verify SSL with JSS_VERIFY_SSL, urllib3 throws warnings for each of the numerous requests JSSImporter makes. If you would like to see them, set to `False`. Defaults to `True`.

## A note on passwords
These instructions walk you through setting preferences through bash commandline tools (PlistBuddy, defaults). JSSImporter is written in Python. JSSImporter is often used in AutoPkgr which adds Objective-C to the mix. And the templates are all XML. Each of these languages has reserved characters, some of which may be in your API user's or distribution point's password. If you are having weird issues with authentication errors, even though you *know* you are typing the password in correctly to `defaults`/AutoPkgr/etc, please sidestep the issue entirely and create a password that is truly secure and try again. "Special characters" do not automatically create password complexity. Just randomly generate a very long alphanumeric password and you'll be golden. You won't be typing it in pretty much ever, so the length is not going to be a nuisance, compared to the anxiety attacks you may experience trying to figure out the intracies of encoding and decoding passwords back and forth through all of these different languages. This is not to say that JSSImporter doesn't do its best job trying to handle these correctly; but rather that there are enough FAQ password issues that it makes sense to just call it out and spare yourself the mysterious issues introduced when bash expands the `!` or `$` in your password to something *mysterious*.

## Creating the AutoPkg account using the API
You can create the user account using the API. The required template is as follows:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<account>
  <name>AutoPkg</name>
  <password>%JSS_AUTOPKG_PASSWORD%</password>
  <directory_user>false</directory_user>
  <full_name>AutoPkg JSSImporter</full_name>
  <email>%EMAIL_ADDRESS%</email>
  <email_address>%EMAIL_ADDRESS%</email_address>
  <enabled>Enabled</enabled>
  <force_password_change>false</force_password_change>
  <access_level>Full Access</access_level>
  <privilege_set>Custom</privilege_set>
  <privileges>
    <jss_objects>
      <privilege/>
      <privilege>Create Categories</privilege>
      <privilege>Read Categories</privilege>
      <privilege>Update Categories</privilege>
      <privilege>Create Computer Extension Attributes</privilege>
      <privilege>Read Computer Extension Attributes</privilege>
      <privilege>Update Computer Extension Attributes</privilege>
      <privilege>Read Distribution Points</privilege>
      <privilege>Create Packages</privilege>
      <privilege>Read Packages</privilege>
      <privilege>Update Packages</privilege>
      <privilege>Create Policies</privilege>
      <privilege>Read Policies</privilege>
      <privilege>Update Policies</privilege>
      <privilege>Create Scripts</privilege>
      <privilege>Read Scripts</privilege>
      <privilege>Update Scripts</privilege>
      <privilege>Create Smart Computer Groups</privilege>
      <privilege>Read Smart Computer Groups</privilege>
      <privilege>Update Smart Computer Groups</privilege>
      <privilege>Create Static Computer Groups</privilege>
      <privilege>Read Static Computer Groups</privilege>
      <privilege>Update Static Computer Groups</privilege>
    </jss_objects>
    <jss_settings/>
    <jss_actions/>
    <recon/>
    <casper_admin/>
    <casper_remote/>
    <casper_imaging/>
  </privileges>
</account>
```
Substitute the values for `%JSS_AUTOPKG_PASSWORD%` and `%EMAIL_ADDRESS%` with real values. 

To upload the XML template and create the user from the terminal, use the following command:
```
curl -s -k -i -H "Content-Type: application/xml" \
   -d @"%PATH_TO_ABOVE_XML_TEMPLATE%" \
   --user "%JSSADMINUSER%:%JSSADMINPWD%" \
   "%JSS_URL%/JSSResource/accounts/userid/0"
```
Substitute the values for `%PATH_TO_ABOVE_XML_TEMPLATE%`, `%JSSADMINUSER%`, `%JSSADMINPWD%` and `%JSS_URL%` with real values. 
