## **Localization Support for Indian Languages**

The system provides authoring and publishing multilingual content, in the form of
sub-domains. It provides translation of both, its interfaces and its content.

### **1. Interface Translation :**
Translating the interface, translates the miscellaneous text strings used all over the site
(like the label used on Submit button, etc.). These are the elements which are available in
core part of the system. The System is able to provide everyone with translated values for
all these elements in various languages.
### **2. Content Translation:**
The system allows users to select a specific language for creating a content. It allows
users to translate any published content and store that translated version in the form of
revision in the system. User can select any of the sub domains for viewing its respective
translation for any content.

The list of modules needed, for localizing the system in Drupal are:
* Locale (included in core)
* Entity Translation
* Title (to translate the node titles)
* Entity (required by Title)
* Internationalization (i18n)
* Variable (required by many of the translation modules)
* Localization Update
* Language Icons

NOTE : The content is not auto translated. Each translation also goes through workflow. 