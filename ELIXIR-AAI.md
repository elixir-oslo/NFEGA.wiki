FEGA authentication is based on OpenID. NFEGA is using ELIXIR AAI.

The procedure of signing up for the ELIXIR AAI project is thoroughly described [here](https://docs.google.com/document/d/1vOyW4dLVozy7oQvINYxHheVaLvwNsvvghbiKTLg7RbY/edit).

In case of any questions/issues, ELIXIR AAI support can be contacted at aai-contact@elixir-europe.org

OpenID scopes to be requested:
* `openid`
* `ga4gh_passport_v1`

Two configuration elements should be retrieved from this project:
* OpenID client ID.
* OpenID secret key.

These elements will be used in the microservices configuration at a later step. 

Useful [link to admin ELIXIR AAI Relaying services](https://spreg.aai.elixir-czech.cz).