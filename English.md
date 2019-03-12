# English Red Hat Massages documentation

## Contents

* [Users](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#users)
  * [Setting up my account](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#setting-up-my-account)
  * [Assignment of massages](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#assignment-of-massages)
  * [Managing my schedule](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#managing-my-schedule)
* [Masseuses and masseurs](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#masseuses-and-masseurs)
  * [Creating and managing massages](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#creating-and-managing-massages)
  * [Viewing the schedule](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#viewing-the-schedule)
* [Administrators](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#administrators)
  * [Managing facilities and massages](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#managing-facilities-and-massages)
  * [Browsing older massages](https://github.com/redhat-massages/rh-massages/wiki/English-documentation#browsing-older-massages)

Please note that this page should only be thought of as a general guideline. It is assumed you also try the listed features yourself. However, if you strongly believe this guideline ought to be more detailed, please let us know by creating an [issue](https://github.com/redhat-massages/rh-massages/issues)!

## Users

### Setting up my account

On the settings page you can setup your Red Hat Massages account.

![Settings page](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/settings.png)

Currently only massage notification options are supported. Check if you want to recieve email notifications when your assigned massages change (e.g. when a masseur changes the duration). You will also be notified after a new massage schedule gets released.

The portal is linked with your Keycloak account. Use the Profile link to setup your Keycloak account.

### Assignment of massages

On the Massages page you can assign scheduled massages.

First, you need to select the correct facility using the tab view on top. You can also choose to only see free massages.

![Facility tabs](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/facility_tabs.png)

After you select your facility, you can browse its massages in the calendar below:

![Calendar](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/calendar.png)

To show the tooltip, click on the desired massage. Afterwards you can assign a massage using the tick button (or the cross button when unassigning a massage). Using the calendar button also creates an event template for Google Calendar.

Double-clicking a massage shows its details, which is especially useful if you decide to switch to month view, where precise massage times are hidden.

You should also take note of the color coding―free massages are green, massages with you as the client are orange and the remaining massages are red.

### Managing my massages

Even though you can manage your assigned massages in the Massages view, it may be easier to visit the My Massages page, where you can manage a specialized list of all your assigned massages.

![My Massages](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/my_massages.png)

Clicking the event name brings up a detailed event dialog:

![Massage dialog](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/massage_dialog.png)

## Masseuses and masseurs

### Creating and managing massages

With masseur rights you have different options in the Massages view―you can edit and remove massages you provide, but can no longer assign any massages to yourself. To reflect this, the buttons attached to the massages you click on will be replaced with management buttons. These options are also available if you double-click your massages. You cannot change massages provided by someone else.

The toolbar will also change to reflect your additional rights. 

![Masseur toolbar](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/masseur_toolbar.png)

The Select button toggles massage selection mode. In selection mode single-clicks on your massages no longer show an action toolbar as they select those massages instead. Selected massages can be removed at once using the Delete selected button. Selection also works on full days in week view if you click on the date header.

Next is schedule creation. This opens a settings modal, where you can set the desired massage duration and a minimal break that will follow after each massage. This is self-explanatory, but the following setup may be harder to grasp:

![Schedule](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/schedule.png)

First of all, take note of the Import and Export buttons. These enable you to repeat a given schedule in the future.

You can setup the schedule using the form below. The form is displayed for all work days and can be automatically duplicated by selecting another day in the Same as switch. Triggering the ignore button overrides this, completely removing the day from the schedule. You can check these efects as the form becomes (partially) disabled based on the selected settings.

After you decide on which days you want to create new massages (and maybe which days should have the same schedule), you should also add information about your day shift. You can do so by changing the times in Shift fields. In a similar manner, you can change the number of and the duration of breaks you want to include. No massages will be created during break times. When you are finished, click Create and check the schedule inside the calendar.

Last but not least is the New massage button, which brings up a dialog designed for single massage creation.

![Add massage dialog](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/add_massage_dialog.png)

### Viewing the schedule

When you need to check your current schedule, you have two options. You can either normally browse the event calendar, or you can visit your My Massages page. Because you cannot be a client of any massages, your My Massages page is slightly different: it shows you a list of all your upcoming massages sorted by date.

![Masseur schedule](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/masseur_schedule.png)

Also note that, just like a normal user, you can still print massages listed on this page.

## Administrators

### Managing facilities and massages

As an administrator, you can visit the Facilities page, where you can change facilities. The process is fairly similar to massage management.

![Facilities](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/facilities.png)

It is necessary to first create at least a single facility before anyone is able to view massages. You can also change massages and create schedules, but are no longer so limited―you can change all massages (no matter the masseur/masseuse) and assign yourself to be the client. This does not apply if you are also a masseur or masseuse.

### Browsing older massages

Futhermore, you can now visit the Massages Archive. You will find a massage calendar containing past massages that are now uneditable, only removable. You can also completely clear the list.

![Massage Archive](https://github.com/redhat-massages/rh-massages/blob/master/wiki/en/archive.png)