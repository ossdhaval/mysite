# Modern TLS works

Modern Handshake (TLS 1.3): Signature + Ephemeral Key Puzzle

In TLS 1.3, the server’s permanent PKI certificate key pair is used exclusively for the signature, while a brand-new, temporary key pair is generated on the fly for the encryption puzzle (giving you "Forward Secrecy").

1. Client Hello (Browser → Server):
	• Your browser sends a random number (Client Random), lists the cryptographic algorithms it supports, and includes a temporary public key share (a point on an elliptic curve) to start the encryption puzzle.
2. Server Hello & Puzzle Setup (Server → Browser):
	• The server picks its own random number (Server Random), generates its own temporary private/public key pair, and sends its temporary public key back to your browser.
	• Solving the puzzle (both sides independently): Your browser combines its temporary private key with the server's temporary public key. The server combines its temporary private key with your browser's temporary public key. Because both keys came from the same elliptic curve math, both sides arrive at the exact same secret number—without ever sending that secret over the internet. An eavesdropper only sees the two public points and cannot solve the curve math to find the secret.
3. Certificate & Digital Signature (Server → Browser):
	• Now that the channel is encrypted with that temporary secret, the server proves who it actually is. It sends its X.509 certificate (containing its permanent PKI public key).
	• The server takes a hash of the entire handshake transcript so far and signs it using its permanent PKI private key.
4. Verification & Payload Encryption (Browser):
	• Your browser checks that the certificate was issued by a trusted Certificate Authority (CA), extracts the server's PKI public key, and uses it to verify the handshake signature. Because the math aligns, your browser knows the server truly owns the private key—and wasn't an imposter intercepting the temporary puzzle.
	• Both sides now derive fast AES session keys from the shared secret and begin sending encrypted website traffic.
