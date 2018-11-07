# User Story
Buy + Sell Journey

# Problem
### The idea is to solve all the “identity checks” at once. 
### How to hack a solution on the following

* How can we ensure that supporting identity verification evidence is valid
* How can we share verified identity among parties throughout the process

# Proposed Solution

- Land registry receives identification from stakeholders in form of JSON web tokens (JWT);
- A transaction is started;
- The land registry oracle validates each token against tampering and against each issuer and the tokens are recorded on DLT;
- Now we can continue the buy + sell journey with all identities validated.

# Use Case Example (needs revision)
* A buyer wants to buy a home.
* Buyer goes to a mortgage bank to assess their buying capacity. 
* Mortgage bank conducts KYC / AML using Land Registry compliant standards found in the oracle identity node API 
* Land Registry can accept / reject with changes the signature sign off to Mortgage Bank 
* Land Registry’s oracle identity node creates the JWT-style token
* JWT Token is maintained on the ledger as a point for reference to remove duplication of ID process
* Buyer continues down the Buy + Sell Journey with the Land Registry’s token being triggered by other stakeholders on an as to know basis regarding the request for ID verification on buyer



