## DALA-6312: Introducing Notifications through Monitored Portfolios

Monitored portfolios now support an optional newsletter. When activating monitoring, you can choose how often you’d like to receive updates about new or updated data for the companies and frameworks in the portfolio. Notification options are: no notifications, daily, weekly, or monthly updates.
For existing monitored portfolios, the notification frequency will be set to weekly by default.

## DALA-6706: Button to request the latest available data for a portfolio

Users can now select a button to request the latest available data for a portfolio. When activating portfolio monitoring, users can toggle "Extend Monitoring" to ensure data requests are created even when the fiscal year end was more than six months ago. This extended time window helps capture the latest available data for companies and covers up to 16 months.

## DALA-6715: Display currently available credits of a Member company in the Frontend

Administrators can now view the current balance of available credits directly within the frontend. By navigating to the company page, admins will see a new "Credits" tab which displays the remaining balance.
Please Note: This feature is currently in an early access phase and is restricted to administrators for data validation. We plan to expand access to all company members in a future update.

## DALA-6525: Change Representation of Fiscal Year End

The Fiscal Year End field in the company object has been simplified by removing the unused year component and representing it as a string in dd-MMM format (e.g. 31-Mar) instead of a date. Backend entities, DTOs, validation, and database schema have been updated accordingly.

## DALA-6672: Eu-Taxonomy Nuclear And Gas will be ignored by the Accounting Service

Requests for the Eu-Taxonomy Nuclear And Gas framework will be ignored by the accounting service. Therefore no bills will be created by those requests.

# Noteworthy API changes in v107.0

## DALA-6312
Portfolio monitoring includes a new field for setting the notification frequency. Therefore all API-endpoints patching or returning portfolio monitoring include this new field.

## DALA-6525

The Fiscal Year End field in the company object has been simplified by removing the unused year component and representing it as a string in dd-MMM format (e.g. 31-Mar) instead of a date. Backend entities, DTOs, validation, and database schema have been updated accordingly.