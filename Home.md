This wiki will serve as a way of documenting stats and such about the various things in this repo in an easily digestible form.

### About the repo itself
This repo is a collection of structure files designed with Create 0.5 in Minecraft, and are intended for use with that mod. This is not a Minecraft mod in and of itself, just an easily-accessible place to store those files. The structures in question are various locomotives and rolling stock I have made and want to share with the world.

## General information
All vehicles in this repo are made with a width of 3 blocks + 2 trapdoors in mind - mechanically, this is a loading gauge of 5 blocks, though in practice it's closer to 4 blocks with a weird offset.

All cargo loading is aligned to the same height of 4 blocks above the cargo bed. Additionally, each freight car and cargo tram has its own loading/unloading interface. Use of a single interface for the whole train is something I'm not sure is possible yet. Besides, where would it go on the non-tram engines?

Platforms would ideally be set 1 or 2 blocks aboveground: each vehicle in this repo has its "deck" level with the tops of its bogies.

Apologies for any suboptimal superglue use when loading from Creative; I made the first few of these when I wasn't sure how 0.5 superglue worked, and even after I'd learned there was a lot of rolling stock duplicating going on; enough to say "eh, not sure it's worth the effort".

Fair warning, these NBTs all use a lot of spruce-wood components, and all the seats are red. Any changes to this I leave as an exercise to the user.

I haven't tested using these in Survival Mode yet, but the idea is that one makes a schematic of the train stuff they want to use, feeds it (plus materials) to a Schematicannon, and then comes back later to find a completed train component. As of the time of writing, I have no idea if the Schematicannon can print train bogies onto a train under construction.

# Locomotives

The locomotives in this repo fall into two broad categories: Engines and Trams.

I have done my best to make each loco "ambidextrous", placing driver's seats on each side, but this has had the effect that the user will need to make some small modifications to allow the trains to be driven by mobs or Blaze Burners. Apologies, both for the inconvenience and for the surplus of seats this may create.

## Engines
The Engines are streamlined, meant to evoke Gresley's A4s, and have functional whistles.

### Killer Whale 4-2-0
Named for its shape. Early versions had no tender; that came later once I realized how silly it looked without one.

![2022-07-21_00 10 15](https://user-images.githubusercontent.com/41384786/191163751-fa9f9418-0ed0-4db5-a378-1197937e7711.png)

### Dolphin 4-2-0
The tank-engine variant of the Killer Whale. Even a small coal bunker is better than nothing at all.

![2022-07-21_00 12 10](https://user-images.githubusercontent.com/41384786/191163739-b33ab5c5-b5a7-4b7e-a84a-5366a1a68a8f.png)

### Landshark 0-2-4
Essentially an early Killer Whale with a bunch of drills mounted to the back (note the engine is depicted here facing right). It bores holes big enough to drive one of this repo's trains through. I recommend coupling a vault car to it, and it should be noted that making this engine drivable by mobs or a Blaze Burner requires moving the chest for holding items and supplies.

![2022-07-21_00 12 24](https://user-images.githubusercontent.com/41384786/191163729-13b3a21f-b99a-4021-b177-faa909f0cc19.png)

## Trams
The Trams are boxy, designed more for shorter journeys within a base or city than racing through the wilderness. Function over form, you might say.

Each tram is more or less the same: 0-2-2-0, with some simple boards on the sides. Presets are available with a 3x3x3 Item Vault and a 3x3x3 Fluid Tank, but there's also a flatbed version in case you wanted to substitute your own cargo storage method. There's even a passenger variant with a bell, a light, and an enclosed cabin, which seats 8. It has a door in the rear for access to any coupled passenger cars.

# Rolling Stock

Also called "trucks" or "coaches" in Britain, depending on what it's meant to carry.

## Tankers
So named because I got tired of calling them "tank cars" in the filename. Carries fluids, obviously. Comes in three sizes: 5 blocks, 9 blocks, and 13 blocks. Each step up adds an additional 3x3x3 Fluid Tank.

![2022-07-14_20 03 55](https://user-images.githubusercontent.com/41384786/191164528-1f189f78-4c8a-4a75-8285-a9de24947dda.png)
The 13-block-long, three-tank tanker in all its glory.

## Vault Cars
Carries Items. Comes in three sizes: 5 blocks, 9 blocks, and 11 blocks. Unfortunately, the Vault reaches maximum size when the car is 11 blocks long. If enough interest is garnered (and/or I feel like it) I may make and add a 13-block-long vault car to the mix, to standardize it with the tank cars, or perhaps vice versa - I shrink the 13-block-long tank car down to 11 blocks. Probably the former, the latter feels too cursed.

## Flatcars
Allows for user customization of transport method. No stakes or extra glue are provided. Comes in sizes ranging from 3 blocks long to 13 blocks long.

## Carriages
Lets users ride the train. Comes in two sizes: 5 blocks long (seating 4) and 9 blocks long (seating 10). Both sizes come with lights and doors for travel between cars.