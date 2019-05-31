## JSON Web Token

- Securely transmits information between parties as a JSON object.
- Can be trusted since it's digitally signed.
- Signed tokens can verify the integrity of claims contained within it.
- Encrypted tokens hide claims from other parties.
- Authorization: Once user is logged in, each subsequent request will include the JWT, allowing the user to access routes, services, and other resources while they have that token.
- Information Exchange: Good way of securely transmitting information between parties. 
- JWT structure separated by dots(Header Payload Signature)