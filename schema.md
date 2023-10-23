# Schema 1.0.0

## Table of Contents

* [1. Users](#1-users)
* [2. Drivers License](#2-drivers-license)

# 1. Users

column name|data type|description
---------|-------|-----------
firstName|String|
lastName|String|
email|String|
hashedPassword|String|
bio|String|
profilePic|String|
driversLicense|String
phone|String
trips|Schema|ref: 'Trip'
rides|Schema|ref: 'Ride'
cars|Schema|ref: 'Car'
driverLicense|licenseSchema
address|addressSchema

# 2. Drivers License (licenseSchema)
column name|data type|description
---------|-------|-----------
licenseNumber|String|
dateIssued|Date
dateExpiration|Date
stateIssued|String

# 3. Address (addressSchema)
column name|data type|description
---------|-------|-----------
street|String
city|String
state|String
postalCode|String


