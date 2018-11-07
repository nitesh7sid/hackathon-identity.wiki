# User Story
Buy + Sell Journey

# Problem
### The idea is to solve all the “identity checks” at once. 
### How to hack a solution on the following

* How can we ensure that supporting identity verification evidence is valid
* How can we share verified identity among parties throughout the process

# Proposed Solution
Land Registry runs oracle identity node to issue JWT style identity tokens and supplies as an API to stakeholders across the current work in progress Buy + Sell Journey 

# Use Case Example
* A buyer wants to buy a home.
* Buyer goes to a mortgage bank to assess their buying capacity. 
* Mortgage bank conducts KYC / AML using Land Registry compliant standards found in the oracle identity node API 
* Land Registry can accept / reject with changes the signature sign off to Mortgage Bank 
* Land Registry’s oracle identity node creates the JWT-style token
* JWT Token is maintained on the ledger as a point for reference to remove duplication of ID process
* Buyer continues down the Buy + Sell Journey with the Land Registry’s token being triggered by other stakeholders on an as to know basis regarding the request for ID verification on buyer



