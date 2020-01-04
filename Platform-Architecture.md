The platform is separated into multiple projects:

### NitroxModel
A basic library containing components common to the client and server.  An example is the different packets sent between the two.

### NitroxClient
Library that is used directly by Subnautica.  Contains monobehaviours, tcp client, and packet handlers.

### NitroxServer
Server code library that knows about the packets sent between client and server. It should not reference any code of Subnautica directly.

### NitroxServer-Subnautica
Server application that is started by the NitroxLauncher project. It has serialization logic for Subnautica game entities which makes it easier to communicate with Nitrox clients. A future plan is to abstract away serialization to custom Nitrox objects instead of Subnautica game objects.

### NitroxPatcher
Library that is injected into Subnautica.  Handles modifying internal data structures and bootstrapping the client. It depends on the Harmony library. 

### NitroxUnity
Asset library for UI/Game components introduced by Nitrox.

### NitroxTest
Core unit testing project for all of the other projects.

### Harmony
OpenSource library that helps modding games. Allows all kinds of cool stuff to modify original code.

### Lidgren-Network
OpenSource network library that facilitates all networking operations between clients and server.