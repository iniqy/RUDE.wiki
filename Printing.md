## Tips

- RUDE: Make sure 98A (or harder) TPU is used. CC3D 72D works great if you can get a spool (see further down for additional TPU brand recommendations). Going above 72D gives diminishing returns in terms of durability.
- Dry TPU spool before printing to minimize stringing. 55-60 C for 6 hours if manufacturer recommendations are not available.
- Use cleaning filament or do a cold pull before printing TPU if printing after abrasive materials (such as PC-CF).
- Do not print directly from dryer as filament bends more easily when warm and that can jam more easily in extruder, place spool in a filament box after drying and print from that instead.
- For TPU, highly recommended to use a filament box with tuned RS bearings. To tune the bearings, remove rubber seals, clean with 91% IPA / compressed air, then lubricate with WD-40. Do not place back rubber seals. This procedure makes the bearings roll very freely (obviously cannot be used with heavy loads afterwards). You should reliably be able to get at least 8-10 mm^3/s volumetric speed with these changes, assuming a good extruder.
- Using the above tuning with a TUSH also works (but exposed filament spool can gather dust which over time might cause extruder jams). TUSH does not protect against the spool falling, take that into account.
- For PC parts, annealing immediately after printing is recommended. Poor man's annealing = once printing is finished, place cover on top of parts, set bed to 100 C for at least 2 hours (temperature / time depends on manufacturer recommendations, adjust as needed). Convection oven / air fryer may be able to be used, but do not use oven where food is cooked.
- For PC parts, enclosure and chamber temperature is critical. Do not use PC/PETG blends.
> - < 60 C => Prusament PC-CF
> - 60-100 C => PC-CF
> - 100+ C => Pure PC

***

## Calibration
- Make sure filament is properly tuned, calibrate temperature, Flow rate, PA and don't forget shrinkage rate! Tune retraction as needed, guide: https://ellis3dp.com/Print-Tuning-Guide/
- Use bearings to calibrate fitness, should be tight fit, i.e. not loose, and must fit.
- Adjust XY Hole compensation if bearing is too loose or too tight. Adjust in 0.1mm increments as a starting point.
- Adjust shrinkage rate for all axes. Z shrinkage rate can be different from XY (important for diff case center part in RUDE).
- Print just the first 3 mm of the calibration piece for a quick calibration.

***

## Filaments

### TPU

- Priline (98A), Ranki (98A), CC3D (72D). Easy to get in US, CC3D is preferred though it often goes out of stock.
- Extrudr Hard, Azurefilm (98A). Easy to get in EU.
- In practice, CC3D prints more like Nylon (it is a TPU-Nylon blend - confirmed with CC3D), for best results, dry filament before printing (no need to print from dryer as it may make the filament too soft which can cause jams), NO fan, 250-260 C nozzle (calibrate beforehand, do not print too hot or it will degrade and print weak parts), 70 C bed, use mouse ears if printing chassis. MVS seems to be between 5-6mm/s^3, so don't print too fast.
- Priline slightly preferred over Ranki, spool quality is better and has a bit more color palette.
- Regular Magigoo and mouse ears is recommended for large parts, i.e. chassis, top deck single piece.
- Did not try:
* KExcelled, 64D works well, whereas 77D is a bit too hard and may break in crashes. Easy to get in Canada.
* Bambulab TPU for AMS, multiple reports of suboptimal layer adhesion.

### PC
- PolyMax PC. Somewhat on the brittle side, crank chamber heating as much as the print supports or 90 C, annealing is critical to be done immediately after printing (otherwise parts will crack after use). 2 hrs at 90 C.
- Priline Superhard PC-CF. PC-CF/PLA blend (citation needed). Seems to have a bit of GF as well? It has the consistency of PETG-CF in terms of stiffness and temperature resistance. Not recommended for RUDE.
- Prusament PC-CF. Excellent results, but hard to get (most of the time it's out of stock so subscribe for availability notifications). Annealing is recommended for temperature resistance (but not really needed for Robak/RUDE motor plate), but annealing does not seem to improve other properties, so it's kinda optional.

### ASA/ABS

- As a general guideline, ASA benefits significantly from being printed enclosed, and with chamber heating (similar to PC, but to lower temperature target). Aim for minimum 50 C. Annealing not recommended (as it's not a crystalline polymer), let part cool down in chamber until ambient temperature instead.
- Polymaker ASA. Aim for 60 C chamber temperature if possible. Good impact resistance. 
- For motor plates and diff cases, ASA-Kevlar works better than plain ASA/ABS (ASA-CF may be similar in this regard).

### Others
- Matterhackers PA12-GF. Great to print Robak's chassis with once dialed in. Best time to buy is in Summer sale. Works very well for steering parts even on RUDE.
- Polymaker PA6-GF25. Filament absorbs moisture like crazy but prints great after drying (70 C for at least 24 hrs). Printing at 295 C nozzle / 45 C bed (yes, that low! needed for warp free tech). Using mouse ears and Magigoo PA is recommended. Still need to try annealing / moisture conditioning.