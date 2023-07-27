This wiki will serve as a way of documenting stats and such about the various things in this repo in an easily digestible form.

### About the repo itself
This repo is a collection of structure files designed with Create 0.5 in Minecraft, and are intended for use with that mod. This is not a Minecraft mod in and of itself, just an easily-accessible place to store those files. The structures in question are various locomotives and rolling stock I have made and want to share with the world. They can be found in the [Code section](https://github.com/DetectiveSky/skys-trains) on the top left.

## General information
All vehicles in this repo are made with a width of 3 blocks + 2 trapdoors in mind - mechanically, this is a loading gauge of 5 blocks, though in practice it's closer to 4 blocks with a weird offset.

Platforms would ideally be set 1 or 2 blocks aboveground: each vehicle in this repo has its "deck" level with the tops of its bogies.

Fair warning, these NBTs all use a lot of spruce-wood components, and all the seats are red. Any changes to this I leave as an exercise to the user.

The idea is that one makes a schematic of the train stuff they want to use, feeds it (plus materials) to a Schematicannon, and then comes back later to find a completed train component. This has been verified to work - the Schematicannon is capable of printing train bogies onto valid track given train casings.

# Locomotives

## Tier 0

### Trams
The Trams are boxy, designed more for shorter journeys within a base or city than racing through the wilderness. Function over form, you might say.

Each tram is more or less the same: 0-4-0, with some simple boards on the sides. Presets are available with a 3x3x3 Item Vault and a 3x3x3 Fluid Tank, but there's also a flatbed version in case you wanted to substitute your own cargo storage method. There's even a passenger variant with a bell, a light, and an enclosed cabin, which seats 8. It has a door in the rear for access to any coupled passenger cars.

![2022-09-20_10 00 21](https://user-images.githubusercontent.com/41384786/191280478-7ea89231-0cdf-4697-91b6-e3a1a00589d3.png)
![2022-09-20_10 01 24](https://user-images.githubusercontent.com/41384786/191280507-2efe3c34-a50c-4647-bada-9e28c277c2b0.png)
![2022-09-20_10 02 38](https://user-images.githubusercontent.com/41384786/191280521-ef223d4b-6835-437e-a169-eda76d3fd8d9.png)
![2022-09-20_10 03 34](https://user-images.githubusercontent.com/41384786/191280585-56b6e38d-d550-41d8-aed8-fda9e2f0546c.png)
![2022-09-20_10 03 41](https://user-images.githubusercontent.com/41384786/191280611-adb3b975-12fc-4563-af6a-5e972544a41f.png)

## Tier 1
### Dolphin 4-2-0T
The tank-engine variant of the [Beluga](https://github.com/DetectiveSky/skys-trains/wiki#beluga-4-2-0). Even a small coal bunker is better than nothing at all.

![2022-11-10_10 10 41](https://user-images.githubusercontent.com/41384786/201132434-93c75da8-3282-4257-944c-0b89eb840b0d.png)

### Porpoise 0-4-0T
I wanted to make a little shunter to go with [Dolphin](https://github.com/DetectiveSky/skys-trains/wiki#dolphin-4-2-0t) - it's essentially Dolphin but smaller.

![2022-11-10_09 57 46](https://user-images.githubusercontent.com/41384786/201130398-02ebcb4a-4d23-46f5-9cf2-121ba53f0534.png)

## Tier 2
### Beluga 4-2-0
Named for its shape. Early versions had no tender; that came later once I realized how silly it looked without one. As of November 2022 a low-mounted item interface has been added to the tender to allow the engine to stock up on fuel. As of March 2023 I've added a cab to protect against the elements, and as of July 2023 the cab is now standard.

![2022-11-09_16 02 48](https://user-images.githubusercontent.com/41384786/200954320-8f8416b7-5655-478e-b59e-5359e06060dc.png)
![2023-03-08_13 49 36](https://user-images.githubusercontent.com/41384786/223807532-09770c32-f30e-4c8c-8a01-b240c9241529.png)

### Manatee 0-4-0
I decided to make a tender version of [Porpoise](https://github.com/DetectiveSky/skys-trains/wiki#porpoise-0-4-0t), like [Beluga](https://github.com/DetectiveSky/skys-trains/wiki#beluga-4-2-0) and [Dolphin](https://github.com/DetectiveSky/skys-trains/wiki#dolphin-4-2-0t). There's also a version with a cab. As of July 2023, the cab is now standard.

![2023-03-08_13 48 23](https://user-images.githubusercontent.com/41384786/223807950-e3f3e217-19ca-4b87-a708-05ae94e8d269.png)
![2023-03-08_13 48 34](https://user-images.githubusercontent.com/41384786/223807954-28d558d0-8d7d-4764-bf19-258c5981ee71.png)

### Landshark 0-2-4T
Landshark started as an early [Beluga](https://github.com/DetectiveSky/skys-trains/wiki#beluga-4-2-0) with a bunch of drills bolted to it, but this revision makes it an engine in its own right. The boiler has been moved and the cladding has been stripped off, it is now much cheaper to build, and it has its interfaces built into the frame now. It can also now be traversed to a connected carriage in the back, and it is now drivable by a mob out-of-the-box. It still requires drills glued to the bottom of the drill mounting, though, and its bridge builder is currently set to just cobblestone.

![2023-04-16_19 11 40](https://user-images.githubusercontent.com/41384786/232349144-eb45508a-5c6c-4a07-afc3-0b81e7ad9025.png)

## Tier 3
### Killer Whale 4-4-0
I felt like making one of those fancy shmancy trains that look like they're putting three or more bogies together, so i did, now there is a 4-4-0 for extra freight hauling power, or perhaps aesthetics. Probably just aesthetics. It's pretty much just a longer [Beluga](https://github.com/DetectiveSky/skys-trains/wiki#beluga-4-2-0). As of November 2022 there is now a low-slung item interface in the tender for loading fuel, and the tender's capacity has been increased to 54 stacks to make up for the extra bogie devoted to the engine. As of March 2023 I've added a cab, and as of July 2023 the cab is now standard.

![2022-11-10_09 39 41](https://user-images.githubusercontent.com/41384786/201129478-52ea1ef6-1707-4f03-ab84-8c128149cf24.png)
![2023-03-08_13 49 24](https://user-images.githubusercontent.com/41384786/223807625-10c6bfc8-a655-4a76-b738-01dbae2aa016.png)

### Dugong 0-6-0
Much like [Manatee](https://github.com/DetectiveSky/skys-trains/wiki#manatee-0-4-0), but the counterpart of the [Killer Whale](https://github.com/DetectiveSky/skys-trains/wiki#killer-whale-4-4-0). Also comes with a cab. As of July 2023 the cab is now standard.

![2023-03-08_14 35 29](https://user-images.githubusercontent.com/41384786/223825598-2644f53c-5d55-4049-bef5-2f0ca06b3e11.png)
![2023-03-08_14 33 14](https://user-images.githubusercontent.com/41384786/223825622-8f033dba-0c73-4825-8ba5-c5c7469fda7c.png)

### UK American 4-4-0 "Sting"
So named for the singer of "Englishman in New York". It's the [UK Ten Wheeler](https://github.com/DetectiveSky/skys-trains/wiki#uk-ten-wheeler-4-6-0) but smaller. The tender loads in a similar manner to the Ten Wheeler, but only holds one barrel of coal.

![2023-01-02_23 45 12](https://user-images.githubusercontent.com/41384786/210302115-338a474d-5bad-48e1-8861-82f2b9bad2dc.png)

### UK Six Coupled 0-6-0
After making the [UK American](https://github.com/DetectiveSky/skys-trains/wiki#uk-american-4-4-0-sting), I realized I could easily make it into an 0-6-0 as was somewhat common in England. It's functionally identical to the American but has no smoke deflectors.

![2023-01-11_12 43 28](https://user-images.githubusercontent.com/41384786/211879403-b05726b7-391c-4663-90dc-346ac2edbee9.png)
![2023-01-11_12 43 41](https://user-images.githubusercontent.com/41384786/211879409-c6f0d7b1-8449-4d17-9628-d321148cfd41.png)

### UK 0-4-4T
I had some inspiration to make an 0-4-4 tank engine. Note that it would realistically run bunker first - and also that it has 1 barrel of coal space, loading from above the rear. It's even got two control blocks to allow mobs to drive it in either direction. Fair warning, the floor might act weird.

![2023-02-19_17 34 31](https://user-images.githubusercontent.com/41384786/219980386-7d605d59-18ec-4847-bf0d-c6774c7f533b.png)
![2023-02-19_17 43 40](https://user-images.githubusercontent.com/41384786/219980391-702b684b-8dbb-4f26-a346-d922840ccce2.png)

### UK Six Coupled Tank 0-6-0T
It's the [0-4-4](https://github.com/DetectiveSky/skys-trains/wiki#uk-0-4-4t) but with the rear bogie replaced with an extra set of drivers.

![2023-02-19_17 37 34](https://user-images.githubusercontent.com/41384786/219980481-c7c287a7-5e36-4e06-a581-9564267eae07.png)
![2023-02-19_17 44 23](https://user-images.githubusercontent.com/41384786/219980482-6b132fd3-908f-4e3c-a84c-244e31f3b244.png)

## Tier 4
### Hammerhead Bo-Bo
So named for its double ended design. Inspired by the SR Leader class.

![2023-07-27_00 46 30](https://github.com/DetectiveSky/skys-trains/assets/41384786/32e0578d-393a-4ab2-a38c-063a01b3dca8)
![2023-07-27_00 46 40](https://github.com/DetectiveSky/skys-trains/assets/41384786/97adbfe7-2957-46b7-aea2-5f42c6977f20)
![2023-07-27_00 46 45](https://github.com/DetectiveSky/skys-trains/assets/41384786/be62e8be-ffb6-45eb-97c1-56c7f3c2af5d)

## Tier 5
### Great Blue 4-6-0
This is the largest engine I will ever build for this mod, and the only one with a bogie-mounted tender. It is taller, longer, and more complex than all of its peers, and its tender (with a built-in item interface for loading coal) has the highest fuel capacity of all of my engines at 108 stacks. In total, it has six bogies and is 22 blocks long. As of March 2023 I've added a cab, and as of July 2023 the cab is now standard.

![2022-11-10_09 47 21](https://user-images.githubusercontent.com/41384786/201129714-f926d588-a43f-485a-8ca7-83aa3d553460.png)
![2023-03-08_13 49 14](https://user-images.githubusercontent.com/41384786/223807710-c290f394-f147-48e6-825e-a2cba3da4968.png)

### UK Ten Wheeler 4-6-0
Someone on the Shalz discord wanted a big UK style engine a la Keralis' Flying Hermit. This was the result. There is also a variant with a corridor tender. It comes in red, green, and blue, too. Note it loads coal from an unorthodox spot - above the rear of the tender - but it holds 3 barrels of the stuff.

![2023-01-02_19 45 20](https://user-images.githubusercontent.com/41384786/210302138-e1726d16-aff2-4570-b84a-717b09bd47e4.png)
![2023-01-02_19 45 34](https://user-images.githubusercontent.com/41384786/210302143-a949280f-2c66-4191-ab77-85e2cbce7a89.png)