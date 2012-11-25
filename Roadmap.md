#The planned features of Kingdomforge#

##Short term goals

These are features that are being worked on either right now, or are planned to be implemented next.

* Map assets.

_The current map generator is able to produce more tile types than the client side is able to render. This would involve creating more terrain sprites._

* 2-player networking.

_The current `nodejs` branch is a mixture of two engines in conflict. The native Akihabara game engine and a networking engine taken from an online example. This involves reformatting data structures in the engine code, copying client side code to server side that is needed to be shared (i.e.: map instance), and finally using the network messages to render a client side remote player._

* Expand settlement generation.

_Implement a more detailed terrain generation in the [terrain_generator](https://github.com/sashman/terrain_generator) module. Use the output to render individual houses._


##Long term goals

These features are planned for the game in the distant future and are likely to be dissolved into multiple short term goals.