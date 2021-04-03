Let's talk about mana, shall we? 

Botania doesn't like to show you numbers and such, which is both a blessing and a curse. Much like Vanilla Redstone mechanics, it leaves it up to the player to figure it out, only laying out the basic rules. Some of us have an easier time with said rules than others. Ask me to build a CPU with Redstone and I'll just walk away, even though it's _entirely possible_.

This tends to frighten people away, especially in the beginning, as they simply have no idea where to start. So let's cover some basic mana generation.

## Endoflames

![2021-04-03_14 53 24](https://user-images.githubusercontent.com/9543430/113488483-71c4fe80-948c-11eb-95b6-232d7c53237c.png)

Endoflames will likely be where you start with mana generation. They're decently inexpensive to craft and offer better returns than the alternative.

These flowers are pretty simple in terms of what they need:
1. Any furnace fuel
2. A place to send their mana
3. Time

They'll happily eat any burnable items that are dropped in the area and slowly convert them to mana. Once they've finished burning an item, they'll grab a new one. 

#### The setup: 
![2021-04-03_14 48 45](https://user-images.githubusercontent.com/9543430/113488753-eba9b780-948d-11eb-8288-450867726685.png)

What we need:
* Some Endoflames
* Pressure Plate
* Any Solid Block
* 2 Redstone Dust
* Mana Spreader
* Mana Pool
* Open Crate
* Hopper
* Fuel

Above we see a really basic setup of Endoflames being fed by an Open Crate, which drops any items it receives on the the ground. 

The Endoflames themselves are placed at their very limits for reference. This is as far as they can be from the charcoal in the middle and still pick it up. Consequently the mana spreader is similarly as far as possible from the Endoflames. These can all move around as desired, however we're going to use this current orientation to our advantage.

So the way this is working is fairly simple. The Hopper is full of Charcoal and feeds it into the Open Crate, which consequently drops it on the pressure plate. The pressure plate then sends a signal along the dust and up the block, locking the hopper. This prevents it from spewing out all of the fuel on the ground. Not only is this server friendly, it also means your fuel isn't despawning before it's consumed.

But, what happens when the pool fills up? Well, it just slowly drops all the fuel, each piece despawning after five minutes and being replaced. That's no good, right? Let's fix that.

#### The setup:
![2021-04-03_15 24 43](https://user-images.githubusercontent.com/9543430/113489192-c5394b80-9490-11eb-9a01-8dfa5bdf04bc.png)

What we need:
* Some more solid blocks
* A bit more Redstone
* A Redstone Comparator
* A Redstone Repeater
* An Analog Lever

For anyone that's played Vanilla for a while, this shape may seem familiar: It's the same setup used for most Vanilla Filtering systems. Except here, we're using this as a master shut-off circuit for mana production.

The Comparator reads the fullness level of the mana pool and would output that as a signal down the line of Redstone. We're putting a limit on that, however:

![2021-04-03_15 24 50](https://user-images.githubusercontent.com/9543430/113489200-cc605980-9490-11eb-99e1-ab2eb53ee3e5.png)

By sending a signal into the side of the Comparator, we're effectively telling the it "Only output a signal if your signal is greater than the signal from the side". In this case, the signal from the side is 14. This is handily provided by the Analog Lever which allows you to set an exact signal strength. It could also be provided with another comparator and an inventory mostly full of items. 

This means, we'll only get a signal running down the line of Redstone if the pool is full. That runs down, powers the block that the repeater is against and which in turn relays the signal into our original circuit, locking the hopper and stopping production entirely. 

![2021-04-03_15 28 49](https://user-images.githubusercontent.com/9543430/113489271-4d1f5580-9491-11eb-9039-51432501c928.png)

And to get a bigger buffer of fuel, simply attach another hopper on the front, pointing into the first, and add a chest of some sort on top. 

Now... yes, you can fit 45 flowers on the ground here. And _technically_ you could fit three more layers of floating flowers for a total of 180 around this... but you wouldn't right? Right? 

Just like with FE generation, there are better ways than spamming Coal burning generators. Let's explore a few.

## Rosa Arcana

![2021-04-03_15 50 59](https://user-images.githubusercontent.com/9543430/113489841-902ef800-9494-11eb-9df9-56751664c031.png)

Once you've mastered the Runic Altar and started generating some Runes, a couple new generating flora open up to you. One of the cheapest to make is the Rosa Arcana. 




