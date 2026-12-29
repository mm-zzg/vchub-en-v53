# New in this Version

## Report

Introduced a new Reporting solution to replace the legacy AR Report. The new Reporting feature provides a complete workflow for creating, configuring, and generating reports.

Key capabilities include:

- **Parameters**: Define report parameters, including time ranges and other input values, to control report data and presentation.

- **Data Sources**: Retrieve data from historical tag records, saved SQL queries in the project, and REST APIs.

- **Report Designer**: Design report layouts and configure how data is presented.

- **Scheduling**: Configure automatic report generation on a hourly, daily, weekly, monthly, or yearly basis, including schedules based on working days.

- **Export and Delivery**: Generate reports in supported file formats and deliver them by email.

- **Version Management**: Maintain report versions, switch between different versions, and restore previous versions when needed.

## Calendar

Introduced Calendar management to define working days and non-working days for report scheduling.

Users can create multiple calendars, configure default working days for each calendar, and override individual dates to accommodate public holidays, company holidays, and special working days. These calendars can be assigned to report schedules to determine when reports are generated.

## Notification Services

Introduced centralized Notification Services to manage notification channels and email delivery across VC Hub.

The new feature replaces the separate Alarm Notification Service and Password Reset Email Service, bringing the following notification and email capabilities together:

- Alarm Notifications: Configure services and channels for delivering alarm notifications.
- Password Reset Emails: Use the configured email service to send password reset emails.
- Report Delivery: Send generated report files by email according to configured report schedules.

## Script Network Access

Introduced network access control for scripts, allowing administrators to configure which network resources scripts can access.

Two access modes are available:

- **WhiteList**: Restricts script network access to the hostnames specified in the Allowed Hostnames list. Administrators can add, edit, and delete hostnames to control which network services scripts are allowed to access.

- **Unrestricted**: Allows scripts to access local network services and the public Internet without hostname restrictions. The Allowed Hostnames list is inactive in this mode.

This feature provides more control over script network access and helps administrators restrict access to trusted network resources when required.

## Modbus Communication With TLS Support

Added TLS support for Modbus communication to protect data exchanged between VC Hub and Modbus devices. This provides encrypted communication and helps improve the security of device connections.

## VC Hub runs with least privilege

Improved the security of VC Hub by applying the principle of least privilege. VC Hub services run with only the minimum permissions required to perform their functions, reducing unnecessary system privileges and the potential impact of security vulnerabilities.

## ClickHouse

Integrated ClickHouse as a database for storing and querying historical data and historical alarms. This provides an efficient data storage and query solution, supporting improved performance when working with large volumes of historical data.