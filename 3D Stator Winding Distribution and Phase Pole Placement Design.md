Virtual Lab

Electrical Engineering › Electrical Machines › Experiments

[Aim](#aim) [Theory](#theory) [Pretest](#pretest) [Procedure](#procedure) [Simulation](#simulation) [Posttest](#posttest) [References](#references) [Feedback](#feedback)

# 3D Stator Winding Distribution and Phase Pole Placement Design

To study and design the distribution of a three-phase stator winding and the placement of its phases and poles using a 3D model.

### Objectives

- Relate slots (S), poles (P) and phases (m).
- Place phase belts and pair coil sides.
- Calculate pitch, distribution and winding factors.
- Observe the rotating magnetic field.

### Stator and winding

The stator is the stationary part of the machine. Its laminated steel core reduces eddy-current loss, and insulated conductors sit in slots on the inner periphery. In a double-layer winding each slot holds two coil sides. A distributed winding spreads each phase over several slots per pole, which improves the MMF waveform.

### Slots, poles and phases

Slots per pole per phase: q = S / (mP)\
Electrical slot angle: β = 180° × P / S\
Pole pitch: τ = S / P slots

### Phase placement

Phase belts span 60 electrical degrees and repeat as A+, C−, B+, A−, C+, B−. Each coil’s return side lies y slots away with opposite polarity.

### Winding factors

Pitch factor: kp = cos(ε/2), ε = chording angle\
Distribution factor: kd = sin(qβ/2) / (q sin(β/2))\
Winding factor: kw = kp × kd

### Rotating field and EMF

Synchronous speed: Ns = 120f / P rpm\
Phase EMF: Eph = 4.44 f Φ T kw

**1. Which part of an AC machine is stationary?**\
Rotor Stator Shaft

**2. Why is the stator core laminated?**\
To reduce eddy-current loss To add weight To raise frequency

**3. Three-phase windings are displaced by**\
90° electrical 120° electrical 180° electrical

1. Open Simulation and choose slots, poles and coil pitch.
2. Drag the model to rotate it; scroll or use the zoom slider.
3. Switch phases on or off to see each distribution.
4. Play the animation and watch the N and S poles rotate.
5. Note q, β, kp, kd, kw and Ns, then compare full pitch with short pitch.
6. Check the winding table slot by slot.

Slots\
Poles\
Coil pitch\
Frequency 50 Hz\
Zoom

[x] Phase A [x] Phase B [x] Phase C [x] Core [x] Magnetic poles

Red arrows are N poles, blue arrows are S poles. Coils glow with their phase current. The animation is slowed so you can follow it.

Slots/pole/phase q **2**

Slot angle β **30°**

Pole pitch **6 slots**

Pitch factor kp **1.0000**

Distribution kd **0.9659**

Winding factor kw **0.9659**

Synchronous speed **1500 rpm**

### Winding schedule

| Slot | Top layer | Bottom layer | Top side connects to |
| --- | --- | --- | --- |
| 1 | A+ | A+ | Slot 7 bottom |
| 2 | A+ | A+ | Slot 8 bottom |
| 3 | C− | C− | Slot 9 bottom |
| 4 | C− | C− | Slot 10 bottom |
| 5 | B+ | B+ | Slot 11 bottom |
| 6 | B+ | B+ | Slot 12 bottom |
| 7 | A− | A− | Slot 13 bottom |
| 8 | A− | A− | Slot 14 bottom |
| 9 | C+ | C+ | Slot 15 bottom |
| 10 | C+ | C+ | Slot 16 bottom |
| 11 | B− | B− | Slot 17 bottom |
| 12 | B− | B− | Slot 18 bottom |
| 13 | A+ | A+ | Slot 19 bottom |
| 14 | A+ | A+ | Slot 20 bottom |
| 15 | C− | C− | Slot 21 bottom |
| 16 | C− | C− | Slot 22 bottom |
| 17 | B+ | B+ | Slot 23 bottom |
| 18 | B+ | B+ | Slot 24 bottom |
| 19 | A− | A− | Slot 1 bottom |
| 20 | A− | A− | Slot 2 bottom |
| 21 | C+ | C+ | Slot 3 bottom |
| 22 | C+ | C+ | Slot 4 bottom |
| 23 | B− | B− | Slot 5 bottom |
| 24 | B− | B− | Slot 6 bottom |

**1. For S = 24, P = 4, m = 3, q equals**\
1 2 4

**2. β for S = 24, P = 4 is**\
15° 30° 60°

**3. Short pitching mainly**\
Reduces selected harmonics Increases slot count Changes supply frequency

**4. Ns at 50 Hz with 4 poles is**\
1000 rpm 1500 rpm 3000 rpm

1. Fitzgerald, Kingsley and Umans, *Electric Machinery*, McGraw-Hill.
2. I. J. Nagrath and D. P. Kothari, *Electric Machines*, McGraw-Hill.
3. A. K. Sawhney, *A Course in Electrical Machine Design*, Dhanpat Rai.
4. M. G. Say, *Performance and Design of AC Machines*, CBS.
5. P. C. Sen, *Principles of Electric Machines and Power Electronics*, Wiley.
6. IEC 60034, Rotating Electrical Machines.

Write your feedback. It is saved only in this browser and is not sent to anyone.