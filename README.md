# BikeShare: Digital Solution for Bike Rental Services

BikeShare is a web-based system that replaces the paper notebook of a bike rental shop. Customers can see which bikes are free, book one online, and get it delivered to their home. Shop staff manage bikes, bookings, deliveries and reports in one place.

University project for Software Engineering, American International University-Bangladesh (AIUB), Department of Computer Science, Spring 25-26.

## Project report

The full report is here: [Final Version2.pdf](Final%20Version2.pdf)

It includes the proposal, Gantt chart, requirements (PRD), use case, activity and class diagrams, Figma UI design, Git workflow and test cases.

## The problem

Many bike rental shops still use notebooks. This causes mistakes in rental cost, no clear view of free bikes, lost records, confusion in busy hours, and no updates on bookings or deliveries.

## Users

| Role | What they do |
|---|---|
| Customer | Registers, browses bikes, books a bike, requests home delivery, tracks the booking |
| Admin | Verifies customer licenses, manages staff accounts, views reports |
| Rental Manager | Manages bikes, approves or rejects bookings, assigns deliveries, completes rentals |
| Sales Staff | Delivers bikes, handles pickup and return, updates delivery status |

## Features

- Register and log in, with password reset
- License check by the admin before a customer can book
- Live bike availability with category filter
- Online booking with automatic cost calculation
- Home delivery with delivery tracking
- Manager approval flow and late-fee handling
- Admin reports: revenue, bike usage and staff performance

## Process

- Process model: Incremental model
- Planning: Trello board and Gantt chart
- Version control: one Git branch per member, pull requests before merging
- Testing: manual test cases for login, sign up, booking, delivery and dashboards

## UI / UX Design

The interface was designed in **Figma** as mobile-first screens, then built as HTML pages (Login.html, SignUp(Customer).html, Edit Profile.html and others).

**Design approach**

- **One screen per role:** Customer, Admin, Rental Manager and Sales Staff each get their own dashboard, so users only see what they need.
- **Bottom navigation:** each role has a tab bar for its main pages. For example, the manager has Dashboard, Bikes, Bookings, Active Rentals and Logs.
- **Status colours:** green means Available, Active or Approved. Yellow means Pending. Red means Rejected or Cancelled. This lets staff read a booking at a glance.
- **Cards and lists:** bikes, bookings, deliveries and tasks are shown as simple cards.
- **Empty states:** screens with no data show a clear message, such as "No bikes yet" or "No bookings yet".
- **Short forms:** sign up, add bike, add customer, add staff and add manager are single-column forms with clear labels and Add / Cancel buttons.
- **Quick access:** the admin dashboard has shortcut buttons to Customers, Staff, Inventory, Bookings and Reports.

**Screens designed**

| Role | Screens |
|---|---|
| Customer | Login, Create Account, Browse Bikes (with category filter), Dashboard, Confirm Booking |
| Admin | Dashboard, Customer Management, Add Customer, Staff Management, Add Manager, Add Staff, Booking & Rental Monitoring, Reports |
| Rental Manager | Dashboard, Bike Inventory, Bookings, Active Rentals, Activity Logs, Report & Analytics |
| Sales Staff | Dashboard, Delivery Management, My Tasks, Profile & Settings |

The wireframes are in the project report, Section 4 (pages 22 to 28): [Final Version2.pdf](Final%20Version2.pdf)

## Team (Group, Section U)

| Name | ID |
|---|---|
| Md Ajizul Islam Ifti | 23-52227-2 |
| Marzan Ebadi | 23-52507-2 |
| Feedia Momtahna Mim | 23-52484-2 |
| Farhan Labib | 23-50960-1 |
| Rayhan M Razit | 24-56624-1 |
