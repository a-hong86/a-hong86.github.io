# Bike Lock Adapter
**Summer 2026**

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

Attached to the left shell is a large barrel where the adapter provided with the bike lock fits around. Around this barrel is a TPU ring so the provided adapter can securely clamp around my adapter. 

## Analysis & Design Improvements
