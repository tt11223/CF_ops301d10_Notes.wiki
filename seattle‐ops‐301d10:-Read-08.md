### Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

* I would explain the three A's of AAA to my father like this: "Authentication is like a bouncer at a club asking to see your ID to prove you are who you say you are. Authorization is deciding if the bouncer lets you into the VIP section once inside. And accounting is like getting a receipt for all the drinks you bought all night long."

### What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

* If the ACS server fails to authenticate a user during AAA implementation, the administrator should check the connectivity between the NAS device and the ACS server, verify user credentials on the ACS server, and check for any configuration issues on either device.

### What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

* The NAS (Network Access Server) acts as the client device, sending authentication requests to the ACS server on behalf of the user trying to access network resources; the ACS server then responds approving or denying access based on the user's credentials.

### What are the benefits of using RADIUS for authentication and authorization?

* The benefits of using RADIUS for authentication and authorization are that it enables centralization of user credentials in one database that can be shared by multiple network access servers, as well as tracking of usage for billing and statistics.

### What is RADIUS and what does it stand for?

* RADIUS stands for Remote Authentication Dial-In User Service, and it is a networking protocol that provides centralized authentication, authorization, and accounting management for network access.

### Research: What encryption algorithms does RADIUS use?

* Research shows that RADIUS uses MD5 hashing for encryption of the user's password in access-request packets, though there are also means to enable stronger encryption through technologies like IPsec.