# Konstrukt 
This document aims to clarify how to navigate in Konstrukt and is supposed to work as a quick instruction guide to new users. The structure of this guide will follow a user visit perspective where the user proceeds from the overview page with belonging menus and functions to later on navigate inside an application. 

The overview page is the first page a user reaches after login and it looks different from user to user, mainly depending on which applications the user has access to. In the figure below is an example of an overview page presented with different components indicated. The header with the Navigation menu, Notifications, Settings and Log out is always displayed no matter which page the user is visiting.



![Overview Page](https://cloud.githubusercontent.com/assets/12063200/21003713/2bc366d2-bd2d-11e6-9fa1-2f65650e9546.png)
 
## 1. Navigation menu
Clicking on the icon for the Navigation menu results in a “mini view” of the overview page is presented in the top left corner, in line with the figure below. This gives the user the possibility to navigate between plans and applications instantly, regardless of which page he or she is visiting. 

![Navigation Menu](https://cloud.githubusercontent.com/assets/12063200/21004295/d75523b2-bd2f-11e6-98d4-6e39ed1e1cab.png)

## 2. Notifications 
A new notification appears basically when an action has been performed which the user should be aware of, like receiving a chat message or if another user has written a comment inside an application. The bell in the notification icon is filled when the user has a new notification, and a number is presented to the right of the icon illustrating the number of new notifications. Clicking on the notification icon results in a list of the notification history is displayed with blue bullet points indicating which notifications that are unseen, see figure below.  A click on a notification will take the user to the page with the event. 

![Notifications](https://cloud.githubusercontent.com/assets/12063200/21004337/0dd1c1de-bd30-11e6-8154-aa31aa4d0726.png)

## 3. Settings
In the menu called Settings it is possible to reach a window for language settings. Users with administration access will also find a button to reach the administration view in this menu. As visualized in the figure below there is also a button for Help in this menu, but this function is not implemented in this version of Konstrukt.

![Settings](https://cloud.githubusercontent.com/assets/12063200/21004214/8256b736-bd2f-11e6-9b30-2c1175934378.png)

## 4. Log out
In the top right corner of the overview page is the name of the user displayed. A click on the name will extract a window, see figure below, with the possibility to logout. Users with certain permissions, like administrators, will be able to emulate other user through this menu as well.

![Log Out](https://cloud.githubusercontent.com/assets/12063200/21004468/c8537fac-bd30-11e6-873a-1869ee4fa9eb.png)

## 5. Plan list
A user can have access to multiple plans containing different applications. The Plan list enables the user to navigate between various plans using a drop down menu, see figure below.

![Plan List](https://cloud.githubusercontent.com/assets/12063200/21004471/cc9e0d3e-bd30-11e6-91ed-0accccc2aeba.png)

## 6. Application
Every user has at least one application presented at the overview page. Applications are, depending on their status, labeled with one of the following five labels: Unstarted, Ongoing, Submitted, Approved or Declined. All applications except them with label Approved are placed under section Ongoing, while applications with label Approved are placed under section Done. Furthermore do the labels have the follow meaning:

* Unstarted – No data has been inserted or edited in the application by the user.
* Ongoing – Data has been edited by the user and the work in the application is in progress.
* Submitted – The application has been submitted by the user to superior user for approval, currently waiting for response from superior user. Data in application is read-only for the user and writeable for superior user.
* Approved – The application has been submitted by the user and approved by superior user. Data in application is read-only for user and writeable for superior users.
* Declined –  The application has been submitted by the user and declined by the superior user. Data in application is writeable for the user again and read-only for superior user. After editing in the data the application will change label from Declined to Ongoing.

Clicking on an application will guide the user into the application with belonging data and features, see figure below.

![Application](https://cloud.githubusercontent.com/assets/12063200/21004481/d9b52340-bd30-11e6-9615-98885c5f45c9.png)

### 6.1 Undo
The undo button enables the user to undo recently made edits in the grid, but solely until latest refresh of the page or latest publish/reset of data (Publish and reset of data will be explained in section 6.2-6.3). The undo button is unavailable when the user arrives to an application and turns available when the user edits in a cell.
  
### 6.2 Publish
Publish data is something a user does when he or she wants to share updated data with a superior user. Superior user is always able to see (not edit) data of a subordinate user, which will be further described in section 6.13, but this data is not continuously updated with edits made by the subordinate user. Edits made by a user is visible strictly to that user until he or she decides to publish them, the edited data then becomes visible for superior users.

The case could also be the other way around if the application is submitted. Since superior user is able to edit subordinate’s data when it is submitted, it is possible for the superior user to publish edits in order to make them visible for subordinate user. 

Publishing data takes in general some seconds to complete and the buttons for publish and reset will be unavailable during that time. By hovering over the publish button the user will know if the publish process is completed or not.

### 6.3 Reset
Using the button Reset will reset the data to last published data. The button will be unavailable if no edits have been made since last publish and during the publish process.

### 6.4 Refresh
A button called Refresh will be enabled for superior user when subordinate publish data, this indicates that the data presented to superior user is not up to date. By clicking on the refresh button as superior user he or she will get the data updated in line with edits published by subordinate. This refresh process is done automatically if a publish is done by subordinate when superior user is not currently visiting the application, in other words will the superior user always have refreshed data when entering an application.

### 6.5 Dimension
The expression dimension could refer to Employee, Shop, School or basically anything depending on what the application contains. This menu allows the user to add for example a new employee in an application for personnel salaries, a new shop in an application for sales etc. Besides adding these it is also possible to move or remove them, see figure below. Move could for example refer to moving an employee from one shop to another. 

![Dimension](https://cloud.githubusercontent.com/assets/12063200/21004660/cf2c88fe-bd31-11e6-9494-af211f779e39.png)

### 6.6 Reference
While working with data in an application it could be helpful to have reference data presented nearby, like last year’s numbers or similar. Under menu Reference it is possible to choose which reference data that should be presented, like “Budget 2014” or “Forecast 2016” etc. 
  
### 6.7 Show reference per month
Show reference per month is not always applicable, one requirement is that the data in the grid is presented for every month. However, the purpose with this button is to enable the user to choose between presenting reference data strictly in total or also per month. 

### 6.8 Filter
Pressing the button filter results in that one or a couple of lists related to the data in the grid is displayed. The lists present possible dimensions and values to filter the data by. A common thing to filter by could be business area, where a user for example wants to see employees for a certain business area.  

As visualized in the figure below, there are white rows as well as grey rows in the list. Assuming that no filter has been applied and the grid is not displaying data of subordinate’s, the white rows are data of the user while the grey rows are data of the subordinates. In figure 9 it would mean that the user is in charge for business area “1311 – Central administration” and “13112 – Serviceprojektet”, while the rest of the listed business areas belong to subordinates. Assuming that a filter already is applied, the white rows would represent data that are displayed in the grid while grey rows are representing accessible data which is not displayed. 

It is possible to choose white rows as well as grey ones when filter. The choice is confirmed by clicking on the green check mark which appears after the choice or by clicking in the shadowed area (outside the boxes).  

![Filter](https://cloud.githubusercontent.com/assets/12063200/21004809/88532fb8-bd32-11e6-99b1-262d1546445e.png)

### 6.9 Remove filter 
The button Remove filter removes all filters but keeps data of subordinate’s (if any), which means that subordinate’s data could still be presented in the grid.

### 6.10 Information Tab
Status, Approver, Last changed, Last published and Components are presented in the information tab, see figure below. Possible status of the application is Unstarted, Ongoing, Submitted, Approved and Declined (more information about the statuses is found in the introduction of section 6). Approver refers to the user which approves the application, often called superior user in this document. Last changed and last published are self explaining while Components refers to different parts of the application. For example, in an application concerning employees could one component present monthly salaries while another presents vacation compensations.

![Information Tab](https://cloud.githubusercontent.com/assets/12063200/21004876/de069d64-bd32-11e6-9fd1-380beaa21ec7.png) 

### 6.11 Comment Tab
It is possible for a user to write a comment visible to everybody with access to that specific application, this is done in the comment tab which is presented in figure below. A comment could be regarding general questions that concerns all users in the application, like what a specific element of cost includes or similar. A new comment trigs a notification for every user with access to that application, furthermore it is possible to “comment on a comment”. Users have also the opportunity to erase their own comments, as long as someone hasn’t comment on their comment.

![Comment Tab](https://cloud.githubusercontent.com/assets/12063200/21004881/e423c0c8-bd32-11e6-9b65-7f1c09b154ed.png)

### 6.12 My Process Tab
In the My process tab is the user supposed to communicate with its superior user. The tab enables chat as well as submitting the application for approval. A submit of the application is performed when the user is done with the application and wants to get it approved by superior user. The submission forces a publish to ensure that the most recent data is always submitted. A user submits an application by clicking on the check mark above the chat field, followed by a confirmation in a new window with the opportunity to include a comment. After a submit the user will be directed to the overview page and the application will be unavailable until the submit process is completed, which usually takes a minute or two. Submitting an application requires that subordinate’s data are submitted and approved. The My process tab is presented in figure below.

![My Process Tab](https://cloud.githubusercontent.com/assets/12063200/21004887/e90ce740-bd32-11e6-80ae-5b17e2c8912e.png)

### 6.13 Subordinate Tab
In the subordinate tab are basically three functions available: chat with subordinates, approve/decline submitted applications and decide whose data to display in the grid. The chat is extracted by clicking on the name of the subordinate and gives the user the opportunity to communicate with subordinate users. A user approves an application by clicking on the check mark and declines on the cross, both placed above the chat as visualized in figure below.

There are checkboxes next to the name of the subordinates where it is possible to decide if you would like to see their data in the grid or not. The data of subordinates will not be editable given that the application is not submitted. It is also possible to hide own data by uncheck the box next to Show my figures. 

![Subordinate Tab](https://cloud.githubusercontent.com/assets/12063200/21004891/ee72e0ae-bd32-11e6-967d-a8a12b3c6056.png)

### 6.14 Component list
An application can consist of multiple components with separate grids, for example could an application for Personnel have components like salary, vacation days, pension cost etc. In the component list inside an application it is possible to navigate between the different components. 

### 6.15 Grid
The grid is the area where data is visualized and also where the user inserts data. A blue line at the top of a column indicates that the user is expected to insert data in that column, these cells are white. Grey cells are not editable and are often calculated upon other data in the grid. Besides the color of the cell is the number colored in one of the three following colors: blue, black or orange.  The color blue states that the number is suggested and not yet edited by the user, while a number in black has been edited by the user. An orange number on the other hand indicates that the value is a result of a calculation and therefore not editable.

Some cells could be aggregations of other cells in the grid, but in contrast to a calculated cell is the aggregated cell editable. An example of a column with cells containing aggregations could be a column that presents a value for a complete year, which would be an aggregation of the columns presenting the value for each month. An edit in an aggregated cell would affect the underlying cells following the existing distribution. 

Depending on settings it could be possible to leave a comment on specific cells, but a requirement is that these cells are not aggregated or calculated. Cells enabled for commenting are grey in the top right corner, and when one of these cells is selected a comment icon in blue appears next to the cell. A click on the comment icon would extract a field where the user can read, edit or create a comment. Cell comments are included when publishing so superior users are able to see them as well. 

The grid has support for the regular short commands:

![Short Commands](https://cloud.githubusercontent.com/assets/12063200/21005047/95a1aef0-bd33-11e6-9c54-f6826b9a4807.png)

## 7. Inspect
The Inspect function allows the user do a follow up and inspect the data in belonging QlikView application (if any).

## 8. Refresh
The Refresh function basically refreshes the overview page.

## 9. Sorting
Sorting makes it possible to order the applications in alphabetical order, either A-Z or Z-A.

## 10. Search
The search field at the overview page enables searching for certain applications by typing a part of the application name, just applications fulfilling the search criteria will then be displayed.



