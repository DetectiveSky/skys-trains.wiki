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