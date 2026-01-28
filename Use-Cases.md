# Use Cases (Gherkin Style)

## Employee Time-In
Given the employee arrives at the workplace  
When the employee scans their fingerprint  
Then the system records time-in  
And displays a confirmation message

## Employee Time-Out
Given the employee has already timed in  
When the employee scans their fingerprint  
Then the system records time-out  
And displays a confirmation message

## Failed Authentication
When the employee scans invalid biometric data  
Then the system denies access  
And displays an authentication failed message

## Duplicate Time-In
Given the employee has already timed in for the day  
When the employee attempts to time in again  
Then the system rejects the request  
And displays a duplicate time-in warning

## System Unavailable
Given the device is offline or disconnected. 
When the employee scans their fingerprint. 
Then the device stores the log in its local memory. 
And allows the employee to pass (if controlling a door) or beeps success. 
Later, when the connection is restored, the Backend synchronizes (downloads) the stored logs. 

[Back to Home](Home)
