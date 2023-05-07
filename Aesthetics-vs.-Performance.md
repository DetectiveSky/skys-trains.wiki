As a user of this repo, absolutely nobody is stopping you from loading a flatcar to the maximum allowed capacity of blocks for incredible transport density and throughput. That's partially why the empty flatcars are there, after all. However, for the more aesthetically-minded, performance is just as important as, or perhaps even takes a backseat to, aesthetics; the latter is the reason this entire repo even exists. What follows is some notes on how engines and rolling stock might be used and leveraged for aesthetics.

## Engine Roles

Even from the beginning of the Tech Tree, there are engines with different intended roles. The Trams, with only four powered wheels, are best used for slow local freight services; likewise for Porpoise.
Dolphin and Beluga, Crampton-type engines both, are best suited to light passenger services with their leading bogie.
As technology advances, the Killer Whale comes into play, allowing heavier freight and passenger trains, a do-it-all workhorse.
Later on, the heaviest and fastest of trains are ideally reserved for a Ten-Wheeler like Big Blue, but where speed is less important than power, Hammerhead can take over, with its boxy design and brand-new electric bogies.

In addition, the advantage of tank engines over tender engines on smaller lines is that there is no tender to get in the way: thus, they can pull trains going backwards. There is also precedent for passenger trains to be pulled one way and pushed in the other - so if you are not averse to making extra control blocks, you can set up push-pull services instead of laying down turning loops.

In summary, the engines' weight and speed limits are as follows:

### Tier 0
* Trams --------------- 3 bogies in tow, 25% speed
### Tier 1
* Porpoise ------------ 6 bogies in tow, 25% speed
* Dolphin ------------- 3 bogies in tow, 50% speed
### Tier 2
* Beluga -------------- 6 bogies in tow, 50% speed
* Manatee ------------- 10 bogies in tow, 25% speed
* Landshark ----------- 2 bogies in tow, 10% speed (It is not meant to pull trains)
### Tier 3
* Killer Whale -------- 10 bogies in tow, 75% speed
* Dugong -------------- 14 bogies in tow, 50% speed
* UK American --------- 10 bogies in tow, 75% speed
* UK 0-4-4T ----------- 10 bogies in tow, 75% speed
* UK Six Coupled ------ 14 bogies in tow, 50% speed
* UK Six Coupled Tank - 14 bogies in tow, 50% speed
### Tier 4
* Hammerhead ---------- 18 bogies in tow, 50% speed
### Tier 5
* Great Blue ---------- 14 bogies in tow, 100% speed
* UK Ten Wheeler ------ 14 bogies in tow, 100% speed

## Choosing Freight Cars

When choosing the freight cars to assign to a train, it is most important to consider what it might be carrying: Unfortunately, Create trains will consume fuel from their consist to speed up the train, so if it can be used to fuel a furnace, it needs to be stored in vaults - meaning 1-planks or boxcars or even vaultflats. Other than this, it is important to consider real railways and their solutions: Most particulates are ideally carried in hoppers or plank cars, large articles like logs are carried on flatcars with stakes, and boxcars are typically used more for palettes of finished goods. However, boxcars used like hoppers are not unheard of. In addition, it is a good idea to mix up the consist wherever possible - using only one car can get boring to look at! That being said...

## Capacities and Freight Density

For those looking to optimize their railways, I will post below a small list of cargo capacities and freight densities - and remember to leave sufficient space between cars! The freight density figures will not have this accounted for. The list below is sorted by total capacity.

* 1-plank with aesthetic coal cargo ----------------------------- 40 stacks - 5.714 stacks/block
* 1-plank with aesthetic cargo ---------------------------------- 54 stacks - 7.714 stacks/block
* Small stakeflat with iron/copper/zinc/brass ------------------- 81 stacks - 9.000 stacks/block
* Small stakeflat with logs/planks ----------------------------- 120 stacks - 13.33 stacks/block
* Empty 2-plank ------------------------------------------------ 129 stacks - 18.43 stacks/block
* Medium stakeflat with iron/copper/zinc/brass ----------------- 135 stacks - 12.27 stacks/block
* Brake carriage ----------------------------------------------- 160 stacks - 14.55 stacks/block
* Large stakeflat with iron/copper/zinc/brass ------------------ 189 stacks - 14.54 stacks/block
* Medium stakeflat with logs/planks ---------------------------- 200 stacks - 18.18 stacks/block
* Flatbed tram with 8 barrels ---------------------------------- 216 stacks - 30.86 stacks/block
* Works carriage ----------------------------------------------- 240 stacks - 21.82 stacks/block
* Small stakeflat with barrels --------------------------------- 243 stacks - 48.60 stacks/block
* Large stakeflat with logs/planks ----------------------------- 280 stacks - 21.54 stacks/block
* 1-plank with vaults ------------------------------------------ 300 stacks - 42.86 stacks/block
* Postal carriage ---------------------------------------------- 320 stacks - 29.01 stacks/block
* Boxcar with vaults ------------------------------------------- 320 stacks - 45.71 stacks/block
* 2-plank with aesthetic coal cargo ---------------------------- 340 stacks - 48.57 stacks/block
* Medium stakeflat with barrels -------------------------------- 405 stacks - 36.81 stacks/block
* 1-plank with barrels & chests -------------------------------- 405 stacks - 57.86 stacks/block
* Bogie hopper ------------------------------------------------- 429 stacks - 39.00 stacks/block (Inaccurate, needs recalculation)
* Boxcar with barrels ------------------------------------------ 432 stacks - 61.61 stacks/block
* 2-plank with aesthetic cargo --------------------------------- 459 stacks - 65.57 stacks/block
* 2-plank with barrels & chests -------------------------------- 534 stacks - 76.29 stacks/block
* Small stakeflat with vault ----------------------------------- 540 stacks - 77.14 stacks/block
* Large stakeflat with barrels --------------------------------- 567 stacks - 63.00 stacks/block
* Bogie boxcar with vaults ------------------------------------- 640 stacks - 58.18 stacks/block
* GWR Parcel Van, Bogie ---------------------------------------- 720 stacks - 48.00 stacks/block
* GWR Parcel Van, Antique -------------------------------------- 720 stacks - 65.45 stacks/block
* Bogie boxcar with barrels ------------------------------------ 864 stacks - 78.55 stacks/block
* Bogie hopper with aesthetic cargo ---------------------------- 891 stacks - 81.00 stacks/block
* 2-plank with vault ------------------------------------------- 954 stacks - 136.3 stacks/block
* Medium stakeflat with vault --------------------------------- 1260 stacks - 140.0 stacks/block
* Large stakeflat with vault ---------------------------------- 1620 stacks - 147.3 stacks/block

And for the passenger cars...

* 5-block carriage --------------------------------------- 4 seats - 0.80 seats/block
* 9-block carriage -------------------------------------- 10 seats - 0.90 seats/block
* Passenger tram ----------------------------------------- 8 seats - 1.00 seats/block
* GWR Antique Second Class/GWR Antique Third Class ------ 12 seats - 1.20 seats/block
* GWR Antique First Class -------------------------------- 8 seats - 0.89 seats/block
* GWR Open Carriage ------------------------------------- 10 seats - 0.66 seats/block
* GWR Mass Open Carriage -------------------------------- 18 seats - 1.20 seats/block
* GWR Compartment Carriage/GWR Open Carriage with Tables - 8 seats - 0.53 seats/block