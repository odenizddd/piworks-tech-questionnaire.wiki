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

## Page Behavior

### 3.1 Initial State

* User list table displays the existing users.
* New user form is empty.
* Hide disabled users button is unchecked.

### 3.2 Adding a New User

* When new user button is clicked, new user form is emptied.
* When save user button is clicked all the fields are validated. If any field has improper form, inform the user. If every field is properly formatted, create a new user and show a success message.

### 3.3 Update an Existing User

* When a row is clicked in the user list table, populate new user form with the details of that user.
* When save user button is clicked, validate details and save the new user.

### 3.4 Filter Users

* When filter icon is clicked, a text field appears and users are filtered by the input of this field.
* When hide disabled users button is clicked, only enable users are shown.

### 3.5 Validation

* All fields in the new user form are required.
* Email should be validated to be in the proper format.
* At least one user role should be selected. Multiple selections are allowed.
* Appropriate error messages should be shown if validation fails.
