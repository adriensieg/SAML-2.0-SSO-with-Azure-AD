# SAML-2.0-SSO-with-Azure-AD
Azure Entra ID - SAML SSO Integration in Python

# How SAML SSO Flow Works (Web Browser Profile)

- **Situation**: User logs in to App A (Salesforce), but authentication is handled by **:Okta (IdP)**:.
- **Step 1**: User tries to access SP (Service Provider)
    - User goes to *https://salesforce.com*.
    - Salesforce doesn’t know who the user is yet.
- **Step 2**: **SP** generates **<mark>AuthnRequest</mark>**
    - Salesforce creates a **<mark>SAML AuthnRequest XML</mark>**: *“Please authenticate this user.”*
    - It redirects the user (via browser) to Okta with that request.
- **Step 3**: User authenticates with IdP
    - If the user is not already logged in, Okta shows him a login page.
    - Once authenticated, Okta creates a **<mark>SAML Response containing the Assertion**</mark>.
- **Step 4**: IdP signs the **<mark>Assertion**</mark>
    - Okta uses its **private key to digitally sign the assertion**.
    - Assertion includes your username/email, **<mark>attributes**</mark>, and **<mark>session info**</mark>.
- **Step 5**: Browser delivers Response to SP
    - Okta posts the **<mark>signed XML response**</mark> back to Salesforce (often via a hidden form POST).
    - Salesforce reads it, verifies the signature with **<mark>Okta’s X.509 certificate**</mark>.
- **Step 6**: SP grants access
    - If valid, Salesforce says: “Welcome Adrien SIEG!”
    - The user is now logged into Salesforce without creating a Salesforce password.

Now let's say - the user wants now to access Workday
Both Salesforce and Workday are separately configured to trust our company’s **IdP as the authority** for **authentication**.

- **Step 7**: The user goes to Workday:
    - Workday also doesn’t have **a session** for the user.
    - So Workday redirects the user to the **IdP**.
    - User's browser again sends the **IdP cookie**.
    - The IdP sees the user is still logged in → no password prompt.
    - The IdP issues a **<mark>SAML assertion</mark>** for Workday.
    - Workday accepts it and creates its own **<mark>Workday session cookie</mark>**
 
- **<mark>Artifact Resolution**</mark> → Instead of sending the full assertion via browser, IdP sends a “small artifact” (like a reference). SP then retrieves the full assertion directly from IdP over backchannel.
- **<mark>Assertion Query/Request**<mark> → SP can directly ask IdP for extra attributes about the user.
- **<mark>Name Identifier Management**<mark> → Changing user identifiers (e.g., switching from adrien to adrien.sieg@example.com).
- **<mark>SAML Attribute Profiles**</mark> → Defines how attributes like email, group, department are structured in assertions.

## The Sequence Diagram

```mermaid
sequenceDiagram
    participant User as User Browser
    participant SP as Your FastAPI App<br/>(Service Provider)
    participant IdP as Azure Entra ID<br/>(Identity Provider)

    Note over User,IdP: 1. Initial Access Attempt
    User->>SP: GET http://localhost:8000
    SP->>User: Redirect to /login (not authenticated)
    
    Note over User,IdP: 2. SAML Authentication Request
    User->>SP: GET /login
    SP->>SP: Generate SAML AuthnRequest<br/>(includes Request ID)
    SP->>User: HTTP 302 Redirect to Azure<br/>with SAMLRequest parameter
    
    Note over User,IdP: 3. User Authentication at Azure
    User->>IdP: Follow redirect to<br/>login.microsoftonline.com
    IdP->>User: Show login page
    User->>IdP: Submit credentials<br/>(username + password + MFA)
    IdP->>IdP: Validate credentials<br/>Check user assignment to app
    
    Note over User,IdP: 4. SAML Assertion Creation
    IdP->>IdP: Create SAML Assertion (XML)<br/>- User attributes<br/>- NameID<br/>- Session Index<br/>- Expiration time
    IdP->>IdP: Sign assertion with<br/>Azure's private key
    IdP->>IdP: Base64 encode the<br/>signed XML assertion
    
    Note over User,IdP: 5. Return to Service Provider
    IdP->>User: HTTP POST to /acs<br/>with SAMLResponse
    User->>SP: POST /acs<br/>(SAMLResponse in body)
    
    Note over User,IdP: 6. Assertion Validation
    SP->>SP: Decode Base64 SAMLResponse
    SP->>SP: Parse XML assertion
    SP->>SP: Verify signature using<br/>Azure's public certificate
    SP->>SP: Check assertion expiration
    SP->>SP: Extract user attributes
    
    Note over User,IdP: 7. Session Creation
    SP->>SP: Create local session<br/>Store user data
    SP->>SP: Generate session cookie
    SP->>User: HTTP 302 Redirect to /<br/>Set-Cookie: session_id
    
    Note over User,IdP: 8. Access Granted
    User->>SP: GET / (with session cookie)
    SP->>SP: Validate session cookie
    SP->>User: Return authenticated page<br/>Display user info & SAML data
    
    Note over User,IdP: 9. Logout Flow (Optional)
    User->>SP: GET /logout
    SP->>SP: Create SAML LogoutRequest<br/>Include NameID & SessionIndex
    SP->>User: HTTP 302 Redirect to Azure<br/>with SAMLRequest
    User->>IdP: Follow redirect with<br/>LogoutRequest
    IdP->>IdP: Terminate SSO session
    IdP->>User: HTTP Redirect to /sls<br/>with LogoutResponse
    User->>SP: GET /sls (with LogoutResponse)
    SP->>SP: Destroy local session
    SP->>User: Show logout confirmation
```

## Other concepts

**SAML SSO** is a mechanism that allows users to log into **multiple web applications** after initially **logging in to an identity provider**. Users only need to **log in once**, providing a faster and smoother user experience.

- SAML defines XML-based protocols, profiles, bindings, and assertions. 
- SAML Core is the general SAML assertion semantics and syntax. It includes the protocol used for requesting and transmitting assertions between system entities. It defines bare assertions and elements of SAML requests and responses. 
- SAML is the transmission content (“the what” rather than “the how”).

- SSO profiles (Web Browser SSO, Enhanced Client or Proxy (ECP), Identity Provider Discovery, Single Logout, Name Identifier Management).
- Artifact resolution.
- Assertion query/request.
- Name identifier mapping.
- SAML attribute profiles.

The binding determines the mechanism of transmission. SAML Core defines “bare” SAML assertions along with SAML request and response elements.
SAML Providers
SAML Flows
SAML Assertions
SAML Protocols
SAML Bindings
SAML Profiles


SAML = XML-based, IdP ↔ SP trust, enterprise SSO.

Assertions = signed identity documents.

Bindings = how messages move.

Profiles = what scenario we’re solving.

X.509 cert = trust seal.

SSO works because SP trusts IdP’s signature, not the user’s password.
https://frontegg.com/guides/saml

SAML SSO transfers a user’s identity from the identity provider to the service provider by exchanging digitally-signed XML documents. Here is an example of how this process works:

An end-user is logged into a system that serves as an identity provider. The user wants to log in to a remote application (the service provider).
The end-user attempts to access the remote application via an intranet link or a bookmark, and the application loads.
The application attempts to identify the end user’s origin via application subdomain, user IP address, or other methods.
After the application identifies the origin, it redirects the end-user to the identity provider and asks for authentication. 
The end-user can use an active browser session or establish a new one by logging in to the identity provider.
The identity provider builds an authentication response—an XML document that contains the end user’s email address or username. Next, the identity provider uses an X.509 certificate to sign the document and posts this information to the service provider.
The service provider retrieves the authentication response and uses the certificate fingerprint to validate the response.
The end user’s identity is now established. The user is granted access to the application.

Extensible Markup Language (XML)—SAML typically expresses exchanges in a standardized XML form. It is the basis for the name, Security Assertion Markup Language (SAML).
XML Schema (XSD)—SAML assertions and protocols are specified (in part) using XML Schema.
XML Encryption—SAML 2.0 uses XML Encryption to provide elements for encrypted attributes, name identifiers, and assertions. SAML 1.1 does not offer encryption. XML Encryption has significant security issues.
XML Signature—SAML (1.1 and 2.0) uses XML Signature-based digital signatures to authenticate and maintain message integrity.
Hypertext Transfer Protocol (HTTP)—SAML uses HTTP as the primary communications protocol.
Simple Object Access Protocol (SOAP)—SAML uses SOAP 1.1.
- Active Directory (AD)
- AD FS
- Azure AD Connect
- Domain Joint

<img width="1166" height="667" alt="image" src="https://github.com/user-attachments/assets/66c11457-85d2-4b0c-be86-595787c4975e" />

