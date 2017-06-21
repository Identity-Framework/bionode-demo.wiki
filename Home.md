# Welcome to the bionode-demo wiki!

Bionode-Demo is simply a demonstration of WebID + Biometrics for user authentication on the Web. It's built with Node.js and Angular4. 

## At a high level the authentication flow is as follows:

1. Application requests client WebID certificate.
2. Server validates the WebID cert and dereferences the WedID URI to get the profile.
3. The client application then captures biometric information (facial recognition).
4. The server then compares the captured feature vector to a previously enrolled feature vector.
5. Access is either granted or denied.

