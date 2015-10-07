#Marvin#
##The Chrome Extension for publishing through DoubleClick

Marvin simplifies publishing ads through the DoubleClick interface by providing hotkeys and shortcuts for commonly used features. Marvin displays automatically as an overlay fixed to the upper right corner of DoubleClick pages.

###New unit interface

On the new unit page, Marvin displays a list of common ad sizes. When a user clicks one of the ad sizes, Marvin autopopulates the "Creative name" field with a title combining the Campaign name, unit size, and ad type created through regex. It also populates the "Width" and "Height" boxes. 

This saves the user having to fill out these three boxes for each unit and saves considerable time for large builds.

![Marvin new unit screenshot](http://julie-edwards.com/images/marvin-screen1.png)

###Upload/Edit Events/Preview interface

On the upload, events, and preview pages, Marvin displays the Preview, New Creative, and Upload buttons, which create shortcuts for common functionality.

Preview Button - Navigates to the preview tab. If on the preview tab, it restarts the creative animation. There is no native functionality to restart the animation, so without this the page must be refreshed.

New Creative Button - Provides a direct shortcut to creating a new creative in the current campaign from any page. The native process requires three navigation clicks.

Upload Button - Navigates to the Upload page. If on the upload page, it opens the upload window and displays the unit size on the Marvin overlay. The upload window blocks the ad size displayed in the title and top navigation, so this feature is important for being sure the correct files are uploaded.

![Marvin upload/edit events/preview screenshot](http://julie-edwards.com/images/marvin-screen2.png)

###Publish interface

On the Publish page, Marvin accepts a list of emails copied in from Outlook or another email application, uses regex to put them in the comma separated form accepted by DoubleClick, and populates the message box with a default note the QA department.

![Marvin publish page screenshot](http://julie-edwards.com/images/marvin-screen3.png)