## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:ANAS Z** | | **Reg. No.:26018387** | |
|---|---|---|---|
| **Date:05-12-26** | | **Batch / Section:** | |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="1411" height="1004" alt="image" src="https://github.com/user-attachments/assets/60cdfaf8-8be6-451b-a0af-e19becca894c" />

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/3a9c3e57-e9db-4e96-af01-e87caeaa3e0a" />

## B. CROSS CONNECTION

### Circuit diagram

<img width="1600" height="993" alt="image" src="https://github.com/user-attachments/assets/e4095174-8b00-4a2d-932a-952477fb4c91" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/8149da16-2ce5-45a4-b1d0-5ac0a83305cc" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1105" height="588" alt="WhatsApp Image 2026-12-05 at 11 11 51 PM" src="https://github.com/user-attachments/assets/1f9fb3e7-da86-4fcf-a850-ed26c4134c3c" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="1160" height="685" alt="WhatsApp Image 2026-12-05 at 11 11 50 PM" src="https://github.com/user-attachments/assets/30c36647-b9ee-4070-9e0a-ea2b677c0ba7" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
