# User Management Screen - UI Specification Document

## 1. Overview

User Management Screen allows system administrators to add, update and view user details, as well as enable/disable users and assign user roles.

## 2. UI Components and Layout

### 2.1 Toolbar
* New User Button: Opens the new user form on the right panel.
* Save User Button: Saves the user details in the new user form.
* Hide Disabled Users Button: When checked hides disabled users in the user list.

### 2.2 User List Table
Displays the following details about users.

* User ID
* Username
* Email
* Enabled/Disable State

Following functionalities should be supported:

* Users can be sorted by a column by clicking on that columns name.
* Users can be filtered according to the properties of a column by clicking to the filter icon next to the column name.
* User details can be edited by clicking on a row, which populates the new user form with that row's details.

### 2.3 New User Form

This form allows creating or updating the following user details:

* Username: Text Field
* Display Name: Text Field
* Phone: Text Field
* Email: Text Field
* User Roles: Dropdown Menu
  * Options: Guest, Admin, SuperAdmin
* Enabled: Checkbox


