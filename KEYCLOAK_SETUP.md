## KEYCLOAK SETUP
This is how to setup Keycloak after setting it up in docker-compose. We set the project up with SAML (Security Assertion Markup Language).


- Step 1. Login to the Keycloak service set up in docker-compose with the admin account listed.
- Step 2. Create a realm.
- Step 3. Create a user.
- Step 4. Create and wire the Django cert and key
- Step 5. Save the IdP's metadata XML file in the same folder as Django's key and cert
- Step 6. Create the SAML client on the IdP's service.
    - The Client ID should match the Django wiring.
    - The Master SAML Processing URL is the same as the ACS URL.
- Step 7. Enable IdP to sign assertions.
- Step 8. From the backend, migrate: `uv run python manage.py migrate`
- Step 9. Add users to the realm


Get Keycloak's metadata from http://localhost:8080/realms/homeaway/protocol/saml/descriptor. Save the XML file with the SP cert and key.