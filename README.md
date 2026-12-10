### Churn Prediction Chile

This project is about finding which broadband customers are likely to leave (voluntary churn). We look at two things: how good their WiFi
has been, and how many support tickets they raised.

### Datasets used
WiFi data (daily_wifi_qoe_3071.csv): daily WiFi quality per device. Has signal strength, SNR, errors, bytes, packets, associations, quality of experience, and device details like model, software version and city.
Ticket data (ticket_location_latest.csv): customer support tickets. Has the device serial, ticket creation date and whether a work order was raised.
Churn data (Excel file, sheet result): list of customers who left. Has the device serial number and churn type. Only voluntary churn (CHURN VOL) is used.

### Workflow

Churn_model.ipynb prepares the data in these steps:

Load data: reads the ticket CSV, the churn Excel file and the daily WiFi quality CSV. Only voluntary churn (CHURN VOL) records are kept.
Clean WiFi data: keeps one row per device per day. Numbers like signal strength, errors and traffic are averaged. Text fields like model and software version take the last value. Signal strength and SNR are also grouped as Poor, Fair, Good or Excellent.
Clean ticket data: counts tickets and work orders per device per day.
Join: merges WiFi and ticket data on device and date.
Label: a device in the voluntary churn list gets 1 (churn), all others get 0 (not churn).
90 day window: every device gets exactly 90 days of rows. Missing values are filled, and running totals of tickets and work orders are added.
One row per device: the 90 days are flattened into columns, so each device becomes a single row.
Balance: non-churn devices are randomly reduced so both groups have the same count.
Probability (dummy): after preprocessing, a churn probability is assigned to every device for every day of the 90 day window. This is placeholder logic for the dashboard, not a model output.
  - Churn devices get random values between 70% and 95%, sorted so the probability keeps increasing day by day as the churn date comes closer.
  - Non-churn devices get random values between 20% and 65%.
Further , we create X and Y variable and various models are tested. 
