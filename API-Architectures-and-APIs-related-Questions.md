# What is difference between HTTP and TCP?
**TCP (Transmission Control Protocol)** is a foundational, connection-oriented transport protocol ensuring reliable, ordered data delivery. HTTPS (HyperText Transfer Protocol Secure) is an application-layer protocol that runs over TCP, adding SSL/TLS encryption for secure, private communication between web browsers and servers. 

**Key Differences and Relationship:**

**Layer:** TCP operates at the transport layer (Layer 4), ensuring packets arrive. HTTPS operates at the application layer (Layer 7), managing user-readable data.

**Security:** TCP does not provide encryption. HTTPS encrypts data to protect against eavesdropping.

**Function:** TCP sets up the connection session between machines. HTTPS defines how to request and transfer data (web pages) over that secure connection.

**Relationship:** HTTPS typically uses TCP to transmit data, acting as a secure layer on top.

**Port:** TCP is a protocol, not a port. HTTPS uses port 443, whereas HTTP uses port 80. 

In summary, TCP is the "delivery truck" ensuring packets get there, while HTTPS is the "armored car" that protects the valuable data inside.

# What is difference between SSL and TLS?
SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are cryptographic protocols that secure communication over a network, usually the internet. They encrypt data transferred between a client (e.g., a web browser) and a server, preventing eavesdropping and tampering. While SSL is the original technology, it is deprecated, and TLS is its modern, secure successor. 

**Key Details About SSL and TLS:**

**Purpose:** Both protocols provide data encryption, integrity, and authentication for web browsing (HTTPS), email, and VoIP.
The Transition: TLS 1.0, released in 1999 as an upgrade to SSL 3.0, corrected security flaws in the older protocol. All SSL versions are now deprecated and considered insecure.

**Common Usage:** Despite being obsolete, "SSL" is still commonly used to refer to "TLS" in marketing and technical jargon, such as in "SSL Certificates".

**How They Work:** They use a "handshake" process to establish a secure session between a browser and a server. During this process, they exchange keys to encrypt future communication.

**Certificates:** Websites must have an SSL/TLS certificate installed to enable this encryption. 

**Differences Between SSL and TLS:**

**Security:** TLS uses more advanced, robust cryptographic algorithms, while SSL supports older, less secure algorithms.

**Handshake Process:** TLS handshake is faster and more efficient than the older, more complex SSL handshake.

**Alert Messages**: TLS provides more comprehensive, encrypted alert messages when errors occur, enhancing security compared to SSL's limited, unencrypted messages. 

In summary, you are likely using TLS, even if it is still called "SSL." Modern security standards require the use of TLS 1.2 or 1.3.