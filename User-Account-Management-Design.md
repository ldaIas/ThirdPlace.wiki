# Driving Issue

ThirdPlace faces a unique challenge in that all services are hosted by volunteers. This means that all the resources are located on the volunteer's machine. If we were to package the credentials to the database with the service download, then malicious volunteers could change user data. Additionally, because of the decentralized nature, there is really no room or resources for a cloud database with externally hosted credentials. This lead to the philosophy that users will _literally_ own their data, and only active authenticated users can make changes to data, and only to their data.

# User Profiles and Records

When users create a new account, the service hosting the user will create a new user record in its local database. 