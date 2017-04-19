Welcome to the crestron-tec-hd wiki!
# This page discusses the Feature Set and Business Logic programmed into the DMPS-300-C

## Configuration:
The DMPS has a built in AV switcher with 7 major inputs 3 of which have sub switchers feeding them. Inputs 1 & 2 are HDMI inputs. Inputs 3 and 4 are HDMI/VGA inputs. Input 5 sub switches between component/composite video, VGA, and HDMI. Inputs 6 & 7 are HDbaseT and can be used for a variety of purposes. Associated with these inputs is a 5 input analog audio switch. Also in the DMPS is an audio DSP with 6 Mic/Line inputs.

The TEC HD system configuration is stored in NVRAM in the DMPS. The configuration is normally accessed from the touch panel. The access was implemented using some buttons that have to be touched in the correct sequence within a set time.
Upon entering the "Setup Mode" you are given the opportunity to go back to Normal operation mode or to continue, the code file name, compile date and time, and DMPS firmware version are displayed. Continuing, leads to the "Input Configuration" page.

### Input Configuration
HDMI Input 1 can be configured as: NONE, TEC PC, Department Device, Apple TV, Document Camera(desk), also Audio can be selected a coming in Analog on Audio input 1, or coming in Digital with the Video on HDMI input 1. We have plans to add the ability to have a custom label for this input.

HDMI Input 2 can be configured as: IPTV(HDMI), or Computer 2.

Multi-Input 3 can be configured as: Blu-ray(HDMI), or Computer 3.

Multi-Input 4 is always configured as: HDMI Cable(HDMI), and VGA Cable(VGA).

Multi Input 5 is always configured as: HDMI Jack(HDMI), and A/V Input(Composite).

DM Input 6 can be configured as: None, TEC PC2, Document Camera(ceiling), Department Device, Table Input, Apple TV, Overflow, Document Camera(desk), or you can add a Custom Text label.

DM Input 7 can be configured as: None, TEC PC2, Document Camera(ceiling), Department Device, Table Input, Apple TV, Overflow, Document Camera(desk), or you can add a Custom Text label.

Configuring the Inputs engages logic to display the appropriate UI mode for the inputs selected.

Continuing takes you to the "Output Configuration" page.
### Output Configuration
HDMI Output 1 is always configured for "Crash Cart HDMI" for the service port output of the system. It can have audio either enabled or disabled.

HDMI Output 2 can be configured as: Display 3, or None. When selecting Display 3 you are given the choice of the display models: None, Sony Z65 Laser, NEC E series FPD, Epson G5450, G5750, G6750, Panasonic PT-EZ570, PT-EZ770, PT-DZ770, PT-DZ10K, TH-XXLF6, Sharp PN-E702, PN-E802, AQUOS (CEC).

DM Output 3 is always configured as Display 1. You are given the choice of the display models: None, Sony Z65 Laser, NEC E series FPD, Epson G5450, G5750, G6750, Panasonic PT-EZ570, PT-EZ770, PT-DZ770, PT-DZ10K, TH-XXLF6, Sharp PN-E702, PN-E802, AQUOS (CEC).

DM Output 4 Can be configured as: Display 2, Overflow, Surround Receiver, or None. When selecting Display 2 you are given the choice of the display models: None, Sony Z65 Laser, NEC E series FPD, Epson G5450, G5750, G6750, Panasonic PT-EZ570, PT-EZ770, PT-DZ770, PT-DZ10K, TH-XXLF6, Sharp PN-E702, PN-E802, AQUOS (CEC).

Selecting the display type to be used engages logic to: 
1. use the appropriate method to communicate (RS-232, IP (Crestron Connected), or CEC over HDMI) with the selected display.
2. select the correct input on the display.

Selecting a display also engages logic for display security.

Continuing takes you to the "Touchpanel Configuration" page.

### Touchpanel Configuration
Touchpanel 1 is always selected as a "TSW-750". (We have successfully used a: TSW-750, TSW-760, FT-TS600).

Touchpanel 2 can be configured as a "TSW-750" or "None". When "None" is selected logic is engaged that prevents unwanted behavior that occurred when a second touch panel did not exist. When the second touch panel is selected logic is engaged that detects when either touch panel goes off line.

Continuing takes you to the "PA Input Configuration" page.

### PA Input Configuration
For the six inputs you are given the opportunity to select a preset label or "None". The labels are: Podium Mic, Lectern Mic, Wireless, Wireless 1, Wireless 2, Wireless 3, Wireless 4, Mic 1, Mic 2, Mic 3, Mic 4, Floor Mic, Overhead Mic, Line Input. There are plans to add the ability to input custom labels.

On this page also there are buttons to turn Wireless Mic Monitoring On or Off. When On is selected,