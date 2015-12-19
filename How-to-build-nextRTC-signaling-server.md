# SETUP
To build nextrtc signaling server you need:
- Java 1.8
- Maven 3.0.5

Then enter to project directory and in in command line you have to write:

`$ mvn install`

after a while you'll see:

`
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
`

Now jar with library is available in your local repository.


Why it's required?
It's still required because nextrtc-signaling-server is in SNAPSHOT version and wasn't deploy to central Maven repository. So If you want to use it in your project you have to provide this dependency in your local or organization maven repository.