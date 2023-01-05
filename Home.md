This wiki will serve as a way of documenting stats and such about the various things in this repo in an easily digestible form.

### About the repo itself
This repo is a collection of structure files designed with Create 0.5 in Minecraft, and are intended for use with that mod. This is not a Minecraft mod in and of itself, just an easily-accessible place to store those files. The structures in question are various locomotives and rolling stock I have made and want to share with the world.

## General information
All vehicles in this repo are made with a width of 3 blocks + 2 trapdoors in mind - mechanically, this is a loading gauge of 5 blocks, though in practice it's closer to 4 blocks with a weird offset.

All cargo loading is aligned to the same height of 4 blocks above the cargo bed (but note this has been deviated from since it has been written). Additionally, each freight car and cargo tram has its own loading/unloading interface. Use of a single interface for the whole train is something I'm not sure is possible yet.

Platforms would ideally be set 1 or 2 blocks aboveground: each vehicle in this repo has its "deck" level with the tops of its bogies.

Apologies for any suboptimal superglue use when loading from Creative; I made the first few of these when I wasn't sure how 0.5 superglue worked, and even after I'd learned there was a lot of rolling stock duplicating going on; enough to say "eh, not sure it's worth the effort".

Fair warning, these NBTs all use a lot of spruce-wood components, and all the seats are red. Any changes to this I leave as an exercise to the user.

The idea is that one makes a schematic of the train stuff they want to use, feeds it (plus materials) to a Schematicannon, and then comes back later to find a completed train component. This has been verified to work - the Schematicannon is capable of printing train bogies onto valid track given train casings.

# Locomotives

The locomotives in this repo fall into two broad categories: Engines and Trams.

I have done my best to make each loco "ambidextrous", placing driver's seats on each side, but this has had the effect that the user will need to make some small modifications to allow the trains to be driven by mobs or Blaze Burners. Apologies, both for the inconvenience and for the surplus of seats this may create.

## Engines
The Engines are streamlined, meant to evoke Gresley's A4s, and have functional whistles.

### Beluga 4-2-0
Named for its shape. Early versions had no tender; that came later once I realized how silly it looked without one. As of November 2022 a low-mounted item interface has been added to the tender to allow the engine to stock up on fuel.

![2022-11-09_16 02 48](https://user-images.githubusercontent.com/41384786/200954320-8f8416b7-5655-478e-b59e-5359e06060dc.png)

### Dolphin 4-2-0T
The tank-engine variant of the Beluga. Even a small coal bunker is better than nothing at all.

![2022-11-10_10 10 41](https://user-images.githubusercontent.com/41384786/201132434-93c75da8-3282-4257-944c-0b89eb840b0d.png)

### Landshark 0-2-4T
Essentially an early Beluga with a bunch of drills mounted to the back (note the engine is depicted here facing right). It bores holes big enough to drive one of this repo's trains through. I recommend coupling a vault car to it, and it should be noted that making this engine drivable by mobs or a Blaze Burner requires moving the chest for holding items and supplies.

![2022-07-21_00 12 24](https://user-images.githubusercontent.com/41384786/191163729-13b3a21f-b99a-4021-b177-faa909f0cc19.png)

### Killer Whale 4-4-0
I felt like making one of those fancy shmancy trains that look like they're putting three or more bogies together, so i did, now there is a 4-4-0 for extra freight hauling power, or perhaps aesthetics. Probably just aesthetics. It's pretty much just a longer Beluga. As of November 2022 there is now a low-slung item interface in the tender for loading fuel, and the tender's capacity has been increased to 54 stacks to make up for the extra bogie devoted to the engine.

![2022-11-10_09 39 41](https://user-images.githubusercontent.com/41384786/201129478-52ea1ef6-1707-4f03-ab84-8c128149cf24.png)

### Great Blue 4-6-0
This is the largest engine I will ever build for this mod, and the only one with a bogie-mounted tender. It is taller, longer, and more complex than all of its peers, and its tender (with a built-in item interface for loading coal) has the highest fuel capacity of all of my engines at 108 stacks. In total, it has six bogies and is 22 blocks long.

![2022-11-10_09 47 21](https://user-images.githubusercontent.com/41384786/201129714-f926d588-a43f-485a-8ca7-83aa3d553460.png)

### Hammerhead Steam-Electric
So named for its double ended design. Inspired by the SR Leader class. It can carry two barrels of fuel (or 54 stacks), the highest capcity-to-bogie ratio of the repo. 

![2022-11-09_22 19 58](https://user-images.githubusercontent.com/41384786/200993676-441d9ef3-b46e-4697-8893-1884bda2a6f6.png)
![2022-11-09_22 19 02](https://user-images.githubusercontent.com/41384786/200993684-a3bd71e3-758e-46d6-8221-bd8c106638d3.png)

### Porpoise 0-4-0T
I wanted to make a little shunter to go with Dolphin - it's essentially Dolphin but smaller.

![2022-11-10_09 57 46](https://user-images.githubusercontent.com/41384786/201130398-02ebcb4a-4d23-46f5-9cf2-121ba53f0534.png)

### UK Ten Wheeler
Someone on the Shalz discord wanted a big UK style engine a la Keralis' Flying Hermit. This was the result. There is also a variant with a corridor tender. It comes in red, green, and blue, too. Note it loads coal from an unorthodox spot - above the rear of the tender - but it holds 3 barrels of the stuff.

![2023-01-02_19 45 20](https://user-images.githubusercontent.com/41384786/210302138-e1726d16-aff2-4570-b84a-717b09bd47e4.png)
![2023-01-02_19 45 34](https://user-images.githubusercontent.com/41384786/210302143-a949280f-2c66-4191-ab77-85e2cbce7a89.png)

### UK American "Sting"
So named for the singer of "Englishman in New York". It's the UK Ten Wheeler but smaller. The tender loads in a similar manner to the Ten Wheeler, but only holds one barrel of coal.

![2023-01-02_23 45 12](https://user-images.githubusercontent.com/41384786/210302115-338a474d-5bad-48e1-8861-82f2b9bad2dc.png)

## Trams
The Trams are boxy, designed more for shorter journeys within a base or city than racing through the wilderness. Function over form, you might say.

Each tram is more or less the same: 0-4-0, with some simple boards on the sides. Presets are available with a 3x3x3 Item Vault and a 3x3x3 Fluid Tank, but there's also a flatbed version in case you wanted to substitute your own cargo storage method. There's even a passenger variant with a bell, a light, and an enclosed cabin, which seats 8. It has a door in the rear for access to any coupled passenger cars.

### Gallery
![2022-09-20_10 00 21](https://user-images.githubusercontent.com/41384786/191280478-7ea89231-0cdf-4697-91b6-e3a1a00589d3.png)
![2022-09-20_10 01 24](https://user-images.githubusercontent.com/41384786/191280507-2efe3c34-a50c-4647-bada-9e28c277c2b0.png)
![2022-09-20_10 02 38](https://user-images.githubusercontent.com/41384786/191280521-ef223d4b-6835-437e-a169-eda76d3fd8d9.png)
![2022-09-20_10 03 34](https://user-images.githubusercontent.com/41384786/191280585-56b6e38d-d550-41d8-aed8-fda9e2f0546c.png)
![2022-09-20_10 03 41](https://user-images.githubusercontent.com/41384786/191280611-adb3b975-12fc-4563-af6a-5e972544a41f.png)

# Rolling Stock

## Tankers
So named because I got tired of calling them "tank cars" in the filename. Carries fluids, obviously. Comes in three sizes: 5 blocks, 9 blocks, and 13 blocks. Each step up adds an additional 3x3x3 Fluid Tank. As of November 2022 a second version with a low mounted interface (similar to the vault car alternates) have been added.

### Gallery
![2022-11-15_21 19 50](https://user-images.githubusercontent.com/41384786/202069983-199de528-c0e4-472a-b532-0c35b5f8d130.png)

![2022-11-15_18 46 19](https://user-images.githubusercontent.com/41384786/202053767-69c5bfec-7d14-414d-9207-f5c5c1c712b5.png)

## Vaultflats
Carries Items. Comes in three sizes: 5 blocks, 9 blocks, and 11 blocks. Unfortunately, the Vault reaches maximum size when the car is 11 blocks long. If enough interest is garnered (and/or I feel like it) I may make and add a 13-block-long vault car to the mix, to standardize it with the tank cars, or perhaps vice versa - I shrink the 13-block-long tank car down to 11 blocks. Probably the former, the latter feels too cursed.

As of November 2022, there is now a second vault car design with the storage interface embedded into the flatcar, to allow for unloading setups lower to the ground and to match a bit more with the plank cars and hopper car.

### Gallery
![2022-11-15_20 55 48](https://user-images.githubusercontent.com/41384786/202066948-df2888eb-59b7-40fd-96ca-295d1e01cc45.png)

![2022-11-15_18 51 01](https://user-images.githubusercontent.com/41384786/202053736-18d37353-2350-44a3-beb5-67254c1fb6e2.png)

## Flatcars
Allows for user customization of transport method. Comes in sizes ranging from 3 blocks long to 13 blocks long. On the 5-block and larger cars, some extra glue and endplanks are provided.

### Gallery
![2022-11-15_21 33 07](https://user-images.githubusercontent.com/41384786/202070096-a0f28d50-aa1b-4e7f-a288-8098e1b06a82.png)
![2022-09-20_10 03 57](https://user-images.githubusercontent.com/41384786/191281183-20994da7-eb4f-496b-b2af-fc5e2b23bfac.png)

## Carriages
Lets users ride the train. Comes in two sizes: 5 blocks long (seating 4) and 9 blocks long (seating 10). Both sizes come with lights and doors for travel between cars.

### Gallery
![2022-09-20_09 58 34](https://user-images.githubusercontent.com/41384786/191279746-74080125-1459-4841-8d3e-f0f514d04f7c.png)
![2022-09-20_09 59 35](https://user-images.githubusercontent.com/41384786/191280007-2dff74c3-4090-4ce6-ba2d-d503d3630598.png)
![2022-09-20_09 58 46](https://user-images.githubusercontent.com/41384786/191280191-60fae653-55a6-4bb5-a3fb-10a60e3ea51b.png)
![2022-09-20_09 59 01](https://user-images.githubusercontent.com/41384786/191280197-2df3eb92-56ef-4180-b7f3-e9158bc09454.png)
![2022-09-20_09 59 49](https://user-images.githubusercontent.com/41384786/191280199-3a32ec7c-5e1f-43f7-8ab4-a9afd0c885e4.png)

## Boxcars
Functions similar to the vault car, but allows for a more aesthetic train, at the cost of storage space. Comes in two-axle and four-axle variants, measuring 7 and 11 blocks each, with two different variants, one with barrels, one with Item Vaults.

### Gallery
![2022-11-09_11 10 25](https://user-images.githubusercontent.com/41384786/200889037-71048c0f-ee4b-4b2d-908a-0a19dc4b652d.png)
![2022-11-09_11 10 15](https://user-images.githubusercontent.com/41384786/200889060-00922c9b-7c5f-4aa4-87f4-3a52dc87f60a.png)
![2022-11-09_11 11 19](https://user-images.githubusercontent.com/41384786/200889153-8c11902a-f50c-45a8-bd0d-83e765c6a68e.png)
![2022-11-09_11 11 35](https://user-images.githubusercontent.com/41384786/200889155-aade0f6d-57ee-4183-85a6-9d8f7a8e8d16.png)
![2022-11-09_11 21 47](https://user-images.githubusercontent.com/41384786/200889200-4df5c1f2-bb68-47b9-a556-ca1571c94856.png)
![2022-11-09_11 22 02](https://user-images.githubusercontent.com/41384786/200889205-839e6ace-edc4-479b-a4aa-9c94ee4bccb4.png)

## Plank Cars
Much like the Boxcars, allowing for more aesthetic trains at the cost of storage space. Due to size limitations, these do not come equipped with the standard interface, having only the lower one mounted to the car bed.

The 1-plank car has additional presets filled with barrels, chests, Item Vaults, and hoppers. 
The 2-plank car contains hoppers on the bottom, and can be built with the top full of chests, with the hoppers mostly removed and replaced with a 5x3x3 Item Vault, or with only the lower row of hoppers. It should be noted that the vault prefab is the only car to mix vaulted and unvaulted inventory space.

### Gallery
![2022-11-09_16 58 42](https://user-images.githubusercontent.com/41384786/200955551-d14e64b6-fcac-4a6a-8d52-ab3dc61ecd8c.png)
![2022-11-09_16 58 53](https://user-images.githubusercontent.com/41384786/200955555-d0102d60-dfb7-4ccb-9760-17bc38bb8985.png)
![2022-11-09_22 17 29](https://user-images.githubusercontent.com/41384786/200993761-9bc7a707-6da4-4dcc-bb31-e394e4309ff3.png)

![2022-11-09_22 11 24](https://user-images.githubusercontent.com/41384786/200993774-bab867d0-957b-42f1-b553-85d269e551ad.png)

## Hopper
Much like the Boxcars, styled after a modern hopper car. It only has low-mounted interfaces.

### Gallery
![2022-11-09_11 11 06](https://user-images.githubusercontent.com/41384786/200890769-869d740e-a87c-4b86-ae44-70314be207ba.png)

## Stakeflats
Again, these are more aesthetically oriented, but with this many barrels they're able to contend with the vaultflats.

### Gallery
![2022-11-15_18 37 59](https://user-images.githubusercontent.com/41384786/202053676-2dd99335-dceb-4e86-9021-55fc1f2e4ddf.png)

## GWR Carriages
The user that spurred me to make the UK Ten Wheeler and the UK American asked for carriages like the BR Mark 1s, so I started making similar stuff in GWR colours (it's the easiest to replicate in Minecraft at the scale I'm working at). Along the way I also discovered some more antique style stuff I could easily replicate. The corridor carriages come with decorative luggage racks and the option for a clearstory (in most cases).

Antique 1st class, open table carriage and compartment carriage seat 8 (4 per compartment), antique 2nd class and 3rd class seat 12 (3 per row), open carriage seats 10 (2 per row), open mass carriage seats 18 (9 per column).

### Gallery: Antique Carriages
![2023-01-05_01 19 56](https://user-images.githubusercontent.com/41384786/210716320-fb5e5309-2a56-4f7c-a9fd-fd073624af9e.png)
![2023-01-05_01 20 11](https://user-images.githubusercontent.com/41384786/210716327-e3f450b8-f529-4078-a525-75737bd66c04.png)
![2023-01-05_01 20 30](https://user-images.githubusercontent.com/41384786/210716331-3ed778a2-a31d-46fc-9c1b-46505464cbb8.png)

### Gallery: Bogie Carriages
![2023-01-05_17 34 35](https://user-images.githubusercontent.com/41384786/210893615-72b59dbd-9dd6-44b9-9b83-0e011d62115d.png)
![2023-01-05_17 34 48](https://user-images.githubusercontent.com/41384786/210893623-fb15013d-1f04-4dd1-ae0f-0ec59929e568.png)
![2023-01-05_17 35 05](https://user-images.githubusercontent.com/41384786/210893628-159cecfc-778b-4ac8-8433-708582448e26.png)
![2023-01-05_17 36 35](https://user-images.githubusercontent.com/41384786/210893630-e9a7664c-0d77-43bb-a831-0e1a1c1c7766.png)
![2023-01-05_17 36 53](https://user-images.githubusercontent.com/41384786/210893631-0b6ee058-ef48-423f-9ee1-66739b8656ab.png)
![2023-01-05_17 37 01](https://user-images.githubusercontent.com/41384786/210893632-5d4f6aac-ed92-48e0-bd31-ec0321cc3ca2.png)
![2023-01-05_17 37 33](https://user-images.githubusercontent.com/41384786/210893633-11cc6fee-b8bf-49a8-ad9e-da51a2421140.png)

## GWR Parcel Van
While reading up on the GWR's old coaches, I decided to make a small parcel van for freight transport within passenger trains. Interfaces are above the doors, it's not equipped with corridors, and it uses vaults to prevent anything from happening to the cargo. I might make a second version (since this one was made without any reference images, just the general style of the GWR antique carriages).

![2023-01-05_17 34 14](https://user-images.githubusercontent.com/41384786/210894178-db5cc3ff-47c6-4245-8bf2-cd76c8216828.png)
