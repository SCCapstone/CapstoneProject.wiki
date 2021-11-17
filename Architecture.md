**List all the languages/frameworks/libraries/services/APIs you plan to use. Explain how they will tie together.**
>This will be a webapp written in HTML, CSS, JavaScript (& JSON), and PHP, using the Laravel PHP framework and the Blade PHP templating engine, using MySQL for database and authentication.

**What package/build manager will you use?**
>We will use Composer and npm.

**List what each person will work on.**
* Camryn
    * Calendar
    * Chat
* Colin
    * Settings - Invite
    * Shopping
* Lauren
    * Create account
    * Home
    * Sign-in
* Nico
    * Contact
    * Settings - Profile
* Roscoe
    * Settings - Emergency
    * Settings - Housing Info
    * Settings - Socials

**Deployment: How will you deploy? Which hosting provider(s)? Automation? Scripts?**
>We will be using Forge for all hosting.

**Are you using Virtual Machines (vmware, vbox, etc) or Containers (docker) for development or deployment? Explain.**
>We will be using xampp for hosting during development.

**Is it a SPA or traditional? or mix? Explain. (My web application development lectures explain the difference.)**
>It will be a traditional webapp.

**List of URLs you will implement. Explain any search arguments in English. Link (actual hyperlink) each URL to the page it shows in your Detailed Design milestone.**
* [/](https://user-images.githubusercontent.com/59971643/134828713-a9f8b88e-65b0-43ef-8526-c387ebd63fac.png)
* [/contact](https://raw.githubusercontent.com/SCCapstone/CapstoneProject/7b6fe0978627dc39b0b59e0b5a73480e8f8ac004/images/ContactsPageFinal.PNG?token=AOJKZZE6AWA5US3QJMTZPD3BOM43W)
* [/settings/profile](https://user-images.githubusercontent.com/60122050/134840897-2052f593-cd37-4a80-bf98-3556450091eb.png)
* [/settings/emergency](https://user-images.githubusercontent.com/60122050/134840889-5ac8bd03-5915-443e-a989-bc5a9156a4fa.png)
* [/settings/info](https://user-images.githubusercontent.com/59971643/134828706-93311782-0c2f-4318-9cdd-ff639a74f141.png)
* [/settings/invite](https://user-images.githubusercontent.com/59971643/134828710-1907dd55-402a-4daf-896e-6f481184b335.png)
* [/settings/social](https://user-images.githubusercontent.com/60122050/134840808-abfebc36-6309-4c92-9df3-21ea41283f89.png)
* [/sign-in](https://user-images.githubusercontent.com/59971643/134828703-f799896e-ba75-40ce-9dbc-39a6bc20fb33.png)
* [/sign-in/sign-up](https://user-images.githubusercontent.com/59971643/134828689-05dddaaf-42c4-4a25-a76c-851b571340b6.png)
* [/shopping](https://user-images.githubusercontent.com/60122050/134843409-5647699e-b076-436d-a717-cf9269ab78bf.png)
* [/calendar](https://user-images.githubusercontent.com/60122050/134840697-25d5f35b-2d51-44f1-8b15-68e5d8b478cb.png)
* [/chat](https://user-images.githubusercontent.com/60122050/134843745-68b7ad59-9f8f-44a6-a547-9101dc35a5fd.png)

**If implementing a REST API, document it. List all methods, parameters, and give English description of what they do.**
> We are not using a REST API.

**The Views of your app. Embed the images from your Design Milestone. Typically, a webpage includes multiple views.**
> For example, this webpage has a Header, Menu, and Content views (at least).

Create An Account: 

![Screen Shot 2021-09-26 at 7 52 44 PM](https://user-images.githubusercontent.com/59971643/134828689-05dddaaf-42c4-4a25-a76c-851b571340b6.png)

Sign in:

![Screen Shot 2021-09-26 at 7 53 44 PM](https://user-images.githubusercontent.com/59971643/134828703-f799896e-ba75-40ce-9dbc-39a6bc20fb33.png)

Home Page:

![Screen Shot 2021-09-26 at 7 54 28 PM](https://user-images.githubusercontent.com/59971643/134828713-a9f8b88e-65b0-43ef-8526-c387ebd63fac.png)

Calendar Page:

![Calendar Page](https://user-images.githubusercontent.com/60122050/134840697-25d5f35b-2d51-44f1-8b15-68e5d8b478cb.png)

Grocery Page:

![Grocery Page](https://user-images.githubusercontent.com/60122050/134843409-5647699e-b076-436d-a717-cf9269ab78bf.png)

Chat Page:

![Chat Page](https://user-images.githubusercontent.com/60122050/134843745-68b7ad59-9f8f-44a6-a547-9101dc35a5fd.png)
 
Contacts Page:

![Contacts Page Screenshot](https://github.com/SCCapstone/CapstoneProject/blob/7b6fe0978627dc39b0b59e0b5a73480e8f8ac004/images/ContactsPageFinal.PNG)

Settings -- Personal Information

![Settings - Personal Page](https://user-images.githubusercontent.com/60122050/134840897-2052f593-cd37-4a80-bf98-3556450091eb.png)

Settings - Social Media Information

![Settings - Social Page](https://user-images.githubusercontent.com/60122050/134840808-abfebc36-6309-4c92-9df3-21ea41283f89.png)

Settings -- Emergency Contact Information

![Settings - Emergency Page](https://user-images.githubusercontent.com/60122050/134840889-5ac8bd03-5915-443e-a989-bc5a9156a4fa.png)

Settings -- Housing Information:

![Screen Shot 2021-09-26 at 7 54 04 PM](https://user-images.githubusercontent.com/59971643/134828706-93311782-0c2f-4318-9cdd-ff639a74f141.png)

Settings -- Roommates Information:

![Screen Shot 2021-09-26 at 7 54 14 PM](https://user-images.githubusercontent.com/59971643/134828710-1907dd55-402a-4daf-896e-6f481184b335.png)

**The Database schema: set of tables/documents with list of attributes and their types. Describe each table and attribute in English.**
* Users: (contains user info such as username and password)
    * user_id -> INT
    * created_at -> date
    * updated_at -> date
    * username -> varChar
    * password -> varChar
* Contact_info: (contains all contact info for each particular user)
    * user_id -> INT
    * created_at -> date
    * updated_at -> date
    * name -> varChar
    * phone -> integer
    * email -> varChar
    * gmail -> varChar
    * emergencyPhone -> integer
    * instagram -> varChar
    * snapchat -> varChar
    * venmo -> varChar
* Grocery_list: (a list of grocery items, includes who added the item and the type of item)
    * user_id -> INT
    * created_at -> date
    * updated_at -> date
    * user -> varChar
    * food -> varChar
    * drinks -> varChar
    * supplies -> varChar
    * other -> varChar
* Reminders: (a list of text reminders)
    * user_id -> INT
    * created_at -> date
    * updated_at -> date
    * assignments -> varChar
    * meetings -> varChar
    * bills -> varChar

**List of common queries you expect will be needed. Do any of then need to join tables?**
> None need to join tables.
* $user->username = request('username');
* $contact_info->name = request('name');
* $contact_info->phone = request('phone');
* $contact_info->gmail = request('gmail');
* $contact_info->emergencyPhone = request('emergencyPhone');
* $contact_info->instagram = request('instagram');
* $contact_info->snapchat = request('snapchat');
* $contact_info->venmo = request('venmo');
* $grocery_list->user = request('user');
* $grocery_list->food = request('food');
* $grocery_list->other = request('other');
* $reminders_list->reminders = request('reminders');