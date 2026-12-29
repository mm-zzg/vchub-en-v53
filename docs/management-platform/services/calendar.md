# Calendar

The Calendar feature allows you to define working days and non-working days for working scheduling. 

You can create multiple calendars to accommodate different working schedules.

## Create a Calendar

1. Navigate to Services > Calendar.

2. Click **Add** to create a new calendar.

   ![alt text](1.png)

3. Enter a name for the calendar.

4. Set the Default Working Days by selecting the days of the week that are normally considered working days.

5. Click Save to create the calendar.

The Default Working Days setting defines the initial working-day pattern for the calendar. Individual dates can be configured separately to override this default.

## Configure Working Days and Non-Working Days

After creating a calendar, you can configure specific dates as working days or non-working days.

![alt text](2.png)

Select the date(s) you want to configure, then click Working Day or Non-Working Day.

- Working Day: Marks the date as a working day, even if it is not included in the Default Working Days.

- Non-Working Day: Marks the date as a non-working day, even if it is included in the Default Working Days.

![alt text](3.png)

These date-specific settings override the Default Working Days and can be used to configure public holidays, company holidays, or special working days.

You can customize the colors for working days and non-working days. Choose colors according to your preferences.

## Use Calendar in Report Scheduling

When configuring a report schedule, if Day is selected as the rule and Every Working Day is selected as the type, you must also select a Calendar.

VC Hub uses the selected calendar to determine which dates are working days and generate reports accordingly.

![alt text](4.png)

The selected calendar is referenced by its ID. Changing the calendar name does not affect existing report schedules that use this calendar.

# Delete a Calendar

You can delete a calendar when it is no longer needed.

Before deleting a calendar, check whether it is referenced by any report schedules. 

![alt text](5.png)

Deleting a calendar will affect report schedules that use it.

Make sure to review and update any affected report schedules before deleting the calendar.