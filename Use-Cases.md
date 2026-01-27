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
Given the biometric device is disconnected or offline  
When the employee attempts to time in or time out  
Then the system displays a device unavailable message  
And no record is saved

[Back to Home](Home)
