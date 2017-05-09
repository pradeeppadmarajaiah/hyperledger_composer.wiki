Business Network Creation is modelled technically as follows

* **asset** : As the First step, asset is created. Can be tangible or non-tangible.

**Syntax for creating asset**

`asset product identified by productId {`

  `o String   productId`

  `--> Member   productOwner`

  `o String   productName`

  `o Boolean  productStatus `

`}`

Here the asset is the product which has the unique id. It contains 
* Id of the product (productId)
* Product who owns it (owner)
* Name of the product (productName)
* Status of the product(Yes for Available or No for not available)

Raw Syntax of asset creation will look like 

`asset <asset name> identified by <asset id> {`

  `o <variable definition>`

  `--> <reference definition>`

`}`

* **participant** : As the Second step, the participant is created who will part of the network.

**Syntax for creating participant**

`participant Member identified by memberId {`

  `o String memberId`

  `o String firstName`

  `o String lastName`

`}`


Here the Member is the participant which has the unique member id. It contains 
* unique member id (memberId)
* First Name (firstName)
* Last Name (lastName)


Raw Syntax of participant creation will look like 

`participant <participant name> identified by <participant id> {`

  `o <variable definition>`

  `--> <reference definition>`

`}`


