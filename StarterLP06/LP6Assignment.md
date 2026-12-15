### Step 1 (Error Guessing Analysis of BookingForm.tsx)
Three things that might go wrong: 
- "Number of guests" input has a minimum of 1 guest, but there is no upper limit. There might be an issue if you try to book a rental with an unreasonable amount of guests 
- "Date" input doesn't have guardrails for booking for dates that aren't possible (e.g. booking in 2025-02-04 when the current date is 2026-11-13). Bookings would make almost no sense if there's no limit to the range of dates
- "Rental" input doesn't have anything in the '<select>' tag, the dropdown rendered on the page doesn't have any options. Creating bookings will lead to the Rental field being an empty string.

### Step 2 (Exploratory Testing)

Exploring BookingForm.tsx by launching the site locally to discover what potential errors could occur in booking a stay.

| What I Tried                                | What Happened                                        | What I Decided to Try Next           |
| ------------------------------------------- | ---------------------------------------------------- | ------------------------------------ |
| Regular booking w/ 1 guest                  | Booking confirmed, displayed in "Bookings" page      | Test "Rental" input                  |
| Trying to configure "Rental" pull-down menu | The pull-down menu doesn't display any options       | Test "Guest" input ranges            |
| Testing "Guest" numbers that are < 1        | Got an error: "value must be >= 1"                   | Test "Guest" input ranges            |
| Testing "Guest" numbers that are > 100      | Booking confirmed, displayed in "Bookings" page      | Test "Date" input ranges             |
| Booking dates that already passed           | Booking confirmed, displayed in "Bookings" page      |  N/A                                 |


### Step 3 (Checklist-Based Testing)

| Check                                                       | Result                | Notes                                                                                       |
| ----------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------- |
| Confirm booking filling out every input                     | Passed                | N/A                                                                                         |
| Booking shouldn't confirm if "Rental" isn't filled          | Failed                | Booking got confirmed despite the rental field not being filled out                         |
| Booking shouldn't confirm if "Number of Guest" isn't filled | Passed                | Number of Guest field was empty, but there was no error when trying to confirm booking      |
| Booking shouldn't confirm if "Date" isn't filled            | Passed                | Trying to confirm booking resulted in the error: "Please fill out this field"               |
| Booking shouldn't confirm if "Number of Guests" is < 1      | Passed                | Trying to confirm booking resulted in the error: "Value must be greater than or equal to 1" |

### Step 4 (Acceptance Testing) 
| Given, When, Then                                                                                                                          | Result  | Notes                            |
| ------------------------------------------------------------------------------------------------------------------------------------------ | ------- | -------------------------------- |
| Given I am on the booking form, when I fill out every input and confirm booking, then the reservation should appear in my list of bookings | Passed  | N/A                              |
| Given I am on the booking form, when I don't fill out the "Date" input and confirm booking, then an error should occur                     | Passed  | N/A                              |
| Given I am on the booking form, when I don't fill out the "Rental" input and confirm booking, then then an error should occur              | Failed  | "Rental" pull-down menu is empty |