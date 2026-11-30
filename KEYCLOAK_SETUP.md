## KEYCLOAK SETUP
This is how to setup Keycloak after setting it up in docker-compose. We set the project up with SAML (Security Assertion Markup Language).


- Step 1. Login to the Keycloak service set up in docker-compose with the admin account listed.
- Step 2. Create a realm.
- Step 3. Create a user.
- Step 4. Create client with SAML
- Step 5. 


Get Keycloak's metadata from http://localhost:8080/realms/homeaway/protocol/saml/descriptor. Save the XML file with the SP cert and key.