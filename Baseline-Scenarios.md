The idea is to find simplest possible scenarios that demonstrate the basic roles and transactions of parties using these systems.  The roles include the main functions of each role and relationships between each role and other role. 

For instance:

# Scenario One: Employee Applies for City Business License
Employee of a business uses identity credential to login to their City website and apply for a license to serve liquor in the commercial establishment where they work.

## Roles:  

| Letter | Role Name | Notes |
|--------|-----------|-------------|
|   A    | Individual natural person who Applies for the License |   |
|   A    | UMA Core: resource owner | |
|   B    | Identity Provider | |
|   C    | City Office Issuing License | requesting party |
|   D    | Other Governmental Agencies Queried About the Employee by Licensing Office | |

**Role of Employee who Applies for the License** 

**Role of Identity Provider** 

**Role of City Office Issuing License** 

**Role of Other Governmental Agencies Queried About the Employee by Licensing Office** 

## Transactions:

**Application for Liquor License is a Transaction Between Employee and City Department** 

**Criminal Records Check is a Transaction Between the City Department and Criminal Justice Agency** 

**Login With Federated Identity Credential is a Transaction Between City Department (as RP) and the IdP (as IdP).  [This is two step transaction first with the RP and second the user and the IdP to auth the RP to use the credential]** 

**Employee Consent to conduct a Criminal Records Check is a Transaction Between Employee the Criminal Justice Agency (holds the records) and the City Department (authorized to access the records). ** 

## Data:

## Systems: 

# Scenario Two: Individual eCommerce Purchase of Goods
Individual consumer logs into eCommerce site to purchase a book which is shipped to the ship-to address associated with their login. 

## Roles:

## Transactions:

## Data:

## Systems: 

# Scenario Three: Healthcare  
Healthcare related scenario reflecting the UMA and HEART Workgroup intended contexts.

Person request that their primary doctors office send their records to a specialist.

## Roles:

## Transactions:

## Data:

## Systems: 

-----
# Parking Lot:

* Be sure to have one or more scenarios that show what is different about the VA state law.
  - IE: Postulate a situation that would incur liability for an IdP but for which the IdP is not liable under the VA law.  To trigger the VA law liability limitation the scenario must apply to the misuse of the identity credentials.  
* Find a 