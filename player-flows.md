flowchart TD

%% EC Player Registration (European Tournaments)
A1[EC Player Registration Form - European] --> A2[EC Player record created in Salesforce]
A2 --> A3[Update 1st, 2nd, 3rd Installment Dates & Total Installments]
A3 --> A4[Set First Installment Checkbox = True]
A4 --> A5[Send Email with First Installment Link]

%% Registration for European Tournaments
B1[Registration for European Tournaments Form] --> B2[123FB Team record created in Salesforce]
B2 --> B3{Event Connect Data Received?}
B3 -- Yes --> B4[Update 'Applied for Tournament']
B4 --> B5[Send Approval Email to Sebastian]
B3 -- No --> B6[Wait / No Update]

%% Team Application Form D1 Cancun
C1[Team Application Form D1 Cancun] --> C2[123FB Team record created in Salesforce]
C2 --> C3{Event Connect Data Received?}
C3 -- Yes --> C4[Update 'Applied for Tournament']
C4 --> C5[Send Approval Email to Sebastian]
C3 -- No --> C6[Wait / No Update]

%% Cancun Youth & Adults Forms
D1[Cancun Youth Form - Final] --> D2[123FB Player record created in Salesforce]
D2 --> D3[Send Email requesting additional info]

D4[Cancun Adults Form - Final] --> D5[123FB Player record created in Salesforce]
D5 --> D6[Send Email requesting additional info]

%% EC Player Registration (Non-European)
E1[EC Player Registration Form - Non-European] --> E2[EC Player record created in Salesforce]
E2 --> E3[Update Installment Dates & No. of Installments]
E3 --> E4[Set First Installment Checkbox = True]
E4 --> E5[Send Email with First Installment Payment Form]

%% EC Player Payment Forms
F1[EC Player Payment - 1st Installment] --> F2[Update EC Player: First Installment Received = True, Registered = True]
F2 --> F3[Update Fields: Date, Installments, Amounts]

F4[EC Player Payment - 2nd Installment] --> F5[Update EC Player: Second Installment Received = True]
F5 --> F6[Update Fields: Date, Installments, Amounts]

F7[EC Player Payment - 3rd Installment] --> F8[Update EC Player: Third Installment Received = True]
F8 --> F9[Update Fields: Date, Installments, Amounts]

F10[EC Player Payment - 4th Installment] --> F11[Update EC Player: Fourth Installment Received = True]
F11 --> F12[Update Fields: Date, Installments, Amounts]

%% Team OneHockey Commit
G1[Team OneHockey Commit Form] --> G2[Lead record created in Salesforce]
G2 --> G3[Send Email + Create Task]
G3 --> G4{Registration Completed?}
G4 -- No --> G5[Send Reminder Emails: 2h, 4d, 8d, Monthly, 30d]

%% Get Recruited – Players
H1[Get Recruited - Players Form] --> H2[OH Player record created in Salesforce]
H2 --> H3[Flow Automation Executes]

%% Tournament Payments
I1[Tournament Payment - 1st Installment] --> I2[Update OH TT Player fields: First Installment Received = Yes]
I2 --> I3[Update Positions on OH Tournament Team]
I3 --> I4[Send Confirmation Emails to Player & Coach]
I4 --> I5[Create Task]

I6[Tournament Payment - 2nd Installment] --> I7[Update OH TT Player fields: Second Installment Received = Yes]
I7 --> I8[Send Confirmation Email + Create Task]

I9[Tournament Payment - 3rd Installment] --> I10[Update OH TT Player fields: Third Installment Received = Yes]
I10 --> I11[Send Confirmation Email + Create Task]

I12[Tournament Payment - 4th Installment] --> I13[Update OH TT Player fields: Fourth Installment Received = Yes]
I13 --> I14[Send Confirmation Email + Create Task]

%% Player Invitation Form
J1[Player Invitation Form - Final] --> J2[OH TT Player record created in Salesforce]
