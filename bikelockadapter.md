# Bike Lock Adapter
**Summer 2026**

<div align="center">
  <img src="bikelockadapter/IMG_3384.png" alt="Picture 1" width="48%">
  <img src="bikelockadapter/IMG_3385.png" alt="Picture 2" width="48%">
</div>

---

## Introduction

Coming to Georgia Tech, I took a new interest in cycling around campus. A main reason for this is to avoid having to walk to classes in the hot Georgia sun, but the feeling of flying down a road with the wind against your entire body is really nice. Anyways, being in Atlanta, that meant buying a bike lock. 

I bought my current bike sometime around my early years of high school. My old one had completely non-functional handle bars (not very safe!) and two flat tires, so getting a new bike was a welcome change. Anyways, I bought a pretty standard bike lock, which came with an adapter that screws onto your bike for easy storage of the lock. Unfortunately, my bike is a big fat mountain bike, making that useless for me for the time being.

My bike came with a quick-release front wheel, a "feature" I have used exactly 0 times. Nonetheless, that meant also getting a cable to secure the front wheel in place against any potential thieves. As you can imagine, having to cycle around campus while holding a heavy bike lock and cumbersome cable made the riding experience quite displeasurable, leading to the creation of this bike lock adapter.

## Conceptual Design

I intially wanted to place the bike lock inside the frame between the pedals. This setup keeps the lock mostly away from the pedals and maintains the left/right balance. More importantly, it lets me utilize the water bottle mount in my design. However, my water bottle needs somewhere to go, and the space inside the frame is a bit too tight to easily slide the lock into, so a different location would have to do.

I eventually decided to use the top bar of the main frame as the mount, which meant designing a piece around it from where the lock and cable can be mounted. Without access to a 3D scanner, I took a couple of rough measurements using a pair of calipers and churned out a simple CAD model. I originally planned to have a main outer shell from PETG with all mating surfaces printed from Formlabs Silicone 40A resin.

The choice of PETG for the shell was mainly driven by the desire for UV resistance, as the bike would be spending most of its time outside. The silicone was mainly to improve the clamping contact area that's crucial for keeping the adapter attached to the bike. However, as PETG is a somewhat flexible material, I ultimately decided to forego the silicone.

The outer shell comes in two parts joined together by 4 screws, 2 on the top and 2 on the bottom. I initially decided on #10-24 screws, not for any particular reason, but just because I had them. In between the two halves of the shell are some TPU spacers. I was originally going to make them in silicone, but TPU is able to do the same job while avoiding the mess of SLA printing. Plus, the TPU also comes in a neon green color, matching my bike, which might have been what won me over.

Attached to the left shell is a large barrel where the adapter provided with the bike lock fits around. Around this barrel is a TPU ring so the provided adapter can securely clamp around my adapter. Attached to the right shell is a small C-shaped clip where the cable is able to snap right in. I decided to have the bike lock hanging on the left side due to the bike's gearing being on the right side. In retrospect however, having a large weight suddenly being added to one side still took a lot of time to become accustomed to.

<div align="center">
  <img src="bikelockadapter/LockF.png" alt="Front View" width="48%">
  <img src="bikelockadapter/LockR.png" alt="Rear View" width="48%">
</div>

## Analysis & Design Improvements
I printed out the two halves on a Bambu Lab X1E using gray/black PETG Translucent filament and standard print settings. Overall, the print went smoothly. The first thing I noticed was the supports were not great, leaving a rough and ugly texture on the part surfaces. Also, because I enabled variable height in hopes of achieving smoother curves, there was visible color banding in both pieces, where the thinner layers appeared much darker and more opaque. There is also a very obvious seam line on the barrel of the left piece, but that was fine as it would be covered up anyways.

The three TPU pieces were printed out using a neon green 95A durometer filament using the same model of printer, and the pieces printed with no issues. A lot of people religiously preach on the internet that both PETG and TPU need to be dried before printing and that TPU needs a special apparatus to print successfully, but I've never had issues with either filament just treating them as any other filament, so I'd say this "advice" is quite overblown.

I originally designed the TPU spacers to be the same thickness as the gap between the shells, but they ended being compressed quite a bit. Besides that, the shells fit perfectly around the bike and so did the provided adapter. After taking my bike out on a rough gravel trail at my local park as a stress test, I noticed that the screws had loosened quite a bit, but the adapter worked perfectly otherwise. 

Something that was bothering me though was the placement of the adapter. I initially had it placed at the far back of the top frame, right underneath the seat. I mainly chose this location because it was near the gears and center of rotation, minimizing the effects to riding dynamics. However, my left leg would constantly brush against the bike lock while riding.

To get around this issue, I shifted the placement all the way to the front. Unfortunately, this caused yet another issue, as the bike lock was hanging down far enough to interfere with the front wheel steering, and the cable was also getting caught up in the front wheel. The solution to this was to flip the lock so that it sits upwards rather than downwards, and tie the cable in a way that's away from the wheel.

Still, a bigger issue was that the cable clip had too small of an opening for the cable to comfortably slot in with minimal effort. I had wanted the C-shape tight so the cable does not inadvertantly slide around or fall out while riding, but since the cable is made out of steel, it cannot be compressed much, meaning the clip opening would have to be very close in size to the diameter of the cable while still keeping the cable in place.

## Version 2
I decided to print version 2 out of PETG-CF filament. This was mainly because I wasn't really enjoying the look of the PETG Translucent and I also wanted to try out PETG-CF before another project of mine. The darker black definitely matches my bike. PETG-CF is stiffer than standard PETG due to the composite filling, so getting the pieces clamped together was a bit more of a challenge. The stiffer material also made the cable clip less pliable, but thankfully it still functioned.

Since the supported surfaces didn't come out clean the first time. I decided to use a PLA support interface for the final product. PLA and PETG don't bond together very well, meaning the PLA support interface should come right off. With this change, I decided to switch to a Bambu Lab H2D printer. Since this printer has two nozzles, purging filament is no longer needed between material swaps, speeding up printing and reducing waste significantly. The supports ultimately did not come off effortlessly as I had hoped, mainly due to the distance between supports and objects being automatically set to 0 in the slicer, but thankfully the supported surfaces came out extremely clean as desired.

The TPU spacers from version 1 were being compressed significantly when fitting the two shells together, so I decided to halve the thickness and increase the infill. There wasn't really any problem with the old design, but the new design (high compressive modulus) should hold up much better under the immense clamping forces being applied.

Lastly, to address the screws loosening while riding. I decided to swap to #10-32 screws, which are the UNF analog to #10-24 screws. The finer thread pitch should make them more resistant to loosening from vibrations, and I haven't had issues with them after months of riding. I guess I could've used Loctite, but I didn't have access to it at the time.

<div align="center">
  <img src="bikelockadapter/IMG_3101.png" alt="Finished Print" width="48%">
</div>

## Conclusion
Overall, I'm very happy with the bike lock adapter. It's survived about a half year of beating in various conditions outdoors and is still holding up strong. Most importantly, I'm finally able to ride around campus without having to lug my heavy bike lock and cable around in my hand, making riding both safer and more enjoyable now. The design is definitely super sleek, but I will admit the altered weight balance still catches me off guard. I'm definitely planning on doing a lot more with my bike in the future, so stay tuned.
