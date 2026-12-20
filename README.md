# Tron-board

<img width="1920" height="1080" alt="BetterFinalRenderSplitKeyboard" src="https://github.com/user-attachments/assets/1bdfa7d0-0e99-4a18-b29f-7305d1449e38" />
A final render of keyboard made in blender.  
  
This is a 42-Key SplitKeyboard powered by a XIAO-nRF52840-SMD. It has 42 Kailh Choc V1 tactile clicky switches, 42 Neopixel SK6812 MINI-E RGB lights, a removable LiPO battery (3.7V 301230) and uses ZMK firmware.

The name and color theme was inspired by the latest Tron movie : Tron Ares
The layout is the Corne 42 Key ergonomic keyboard

This is my very first keyboard project I made for the Half-Life YSWS by HackClub!

## Features:
- Custom programmable keys
- 42 RGB lights to look and feel like a streamer!
- 42 Tactile Clicky switches again to look and feel like a streamer!
- A physical power switch to conserve battery while travelling
- A custom case to conceal the raw PCB

## How It Works

A custom **42-key wireless split ergonomic keyboard** inspired by the Corne (`crkbd`), powered by **Seeed Studio XIAO nRF52840** microcontrollers and **ZMK Firmware**.

* **Hardware & Matrix:** Each half has 21 keys (3×6 column-staggered layout + 3 thumb keys) wired electrically as a **5×5 diode matrix** (`col2row`) to fit the XIAO's compact GPIO count, plus 21 daisy-chained `SK6812MINI` RGB LEDs.
* **Power:** Driven by a rechargeable LiPo battery per half with a physical power switch and a high-impedance voltage divider (`806kΩ` / `2MΩ` on `D0`) for wireless battery-level reporting.
* **Wireless Split Firmware:** Runs **ZMK** over Bluetooth Low Energy, the right half (peripheral) sends keypresses wirelessly to the left half (central), which remaps the 5×5 matrix through a custom device-tree overlay and outputs HID keystrokes to the computer.


## CAD MODEL:

So the 2 keyboards fit inside their own case held together by 4 M2 2.2mm screws each
Each half has 2 pieces, 1 tray and 1 cover. The tray has a holder for the LiPO battery and stores the PCB inside of it, and the cover just covers the PCB so the keyboard looks nice and polished!

<img width="1741" height="992" alt="image" src="https://github.com/user-attachments/assets/e936eafa-e858-4c62-a0b4-631f0d973a06" />

Originally made in Autodesk Fusion, however due to performance reasons with my device, I switched to Onshape. It worked just as fine. Final render was made in Blender.

If you want to see the project in Onshape,  here is the [link](https://cad.onshape.com/documents/870f6e3904e1644e4eaace78/w/99e31ba0c7ff4060f19f18c1/e/a80d9c7debd575203fc2e7bb?renderMode=0&uiState=6b21fa664ed7dc97d6013ab7)

# https://cad.onshape.com/documents/870f6e3904e1644e4eaace78/w/99e31ba0c7ff4060f19f18c1/e/a80d9c7debd575203fc2e7bb?renderMode=0&uiState=6b21fa664ed7dc97d6013ab7

# PCB:

Schematics and PCB were made in KiCad 10.0

<img width="1581" height="648" alt="image" src="https://github.com/user-attachments/assets/8f028cca-8647-4da7-a953-8d5eddcd0593" />

**Left Side**

<img width="1248" height="861" alt="image" src="https://github.com/user-attachments/assets/cbf15c86-6f47-4a62-a74d-5ccc05be682a" />

**Right Side**

<img width="1255" height="865" alt="image" src="https://github.com/user-attachments/assets/96e1c1b5-43d1-45e4-a28a-26d8d7a30366" />

# Firmware Overview

The firmware I will use is ZMK firmware. I installed the Cli and adjusted the default code to adjust to my pin layout. One small mishap I realised was that in the schematics I used a 5x4 button layout but in the PCB design process I wanted it to be a Corne themed keyboard, so I unknowingly changed it without realising the repercussions in the future. In the end, it wasn't that big of a deal, just remapped the layout and key functionality.

# BOM:


| Item | Qty | Supplier | Cost/item | Total Cost | Link |
| :--- | :---: | :--- | :---: | :---: | :--- |
| Seeed Studio XIAO nRF52840 | 2 | Aliexpress | $10.98 | $21.96 | [Link](https://www.aliexpress.com/item/1005008326858009.html?src=google&src=google&albch=shopping&acnt=742-864-1166&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en1005008326858009&ds_e_product_merchant_id=5852244380&ds_e_product_country=AU&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=21819463808&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=21819486122&gbraid=0AAAAA99aYpcgBdErUwVc_T1BPT69TQ8o_&gclid=Cj0KCQiAxP7YBhDGARIsAGY43cNznhEtP4DVvpXQMvrEhHKlEbqLT6K4RkH8RfW2xxOAFCg5iA9nD_gaAlSEEALw_wcB) |
| 3.7V 301230 LiPo Battery | 2 | Aliexpress | $5.77 | $11.54 | [Link](https://www.aliexpress.com/item/32732458079.html?src=google&src=google&albch=shopping&acnt=742-864-1166&isdl=y&slnk=&plac=&mtctp=&albbt=Google_7_shopping&aff_platform=google&aff_short_key=UneMJZVf&gclsrc=aw.ds&albagn=888888&ds_e_adid=&ds_e_matchtype=&ds_e_device=c&ds_e_network=x&ds_e_product_group_id=&ds_e_product_id=en32732458079&ds_e_product_merchant_id=5852244380&ds_e_product_country=AU&ds_e_product_language=en&ds_e_product_channel=online&ds_e_product_store_id=&ds_url_v=2&albcp=21819463808&albag=&isSmbAutoCall=false&needSmbHouyi=false&gad_source=1&gad_campaignid=21819486122&gbraid=0AAAAA99aYpcgBdErUwVc_T1BPT69TQ8o_&gclid=Cj0KCQiAxP7YBhDGARIsAGY43cMGt-hABWNEgF0rsKKAXm4KWIRYqZVmI2q_l95VhCrbRTo5R3x-edIaAk0vEALw_wcB) |
| Kailh Low Profile Keyboard Switches Hot-swap PCB Socket | 1 | Aliexpress | $5.79 | $5.79 | [Link](https://www.aliexpress.com/item/1005011887359428.html?spm=a2g0o.productlist.main.9.20b6269eHMwtp7&algo_pvid=a8ca1f9d-b8c2-43a5-9062-a09d92135acb&algo_exp_id=a8ca1f9d-b8c2-43a5-9062-a09d92135acb-8&pdp_ext_f=%7B%22order%22%3A%22240%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%212.01%210.99%21%21%2113.37%216.59%21%402101c68a17972992566387952e0dc1%2112000056896445782%21sea%21AU%218535555342%21X%211%210%21n_tag%3A-29911%3Bd%3Ad566ee45%3Bm03_new_user%3A-29895%3BpisId%3A5000000218624652&curPageLogUid=ENDwjW4kDlgX&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005011887359428%7C_p_origin_prod%3A) |
| Kailh 1350 Choc V1 Switch | 50 | Aliexpress | $0.29 | $14.50 | [Link](https://www.aliexpress.com/item/1005012826040037.html?spm=a2g0o.productlist.main.1.3afa4f8cHl6lbk&algo_pvid=dbe48c48-2ae3-470c-a721-cf482ffafe90&algo_exp_id=dbe48c48-2ae3-470c-a721-cf482ffafe90-0&pdp_ext_f=%7B%22order%22%3A%22303%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%214.69%210.99%21%21%214.69%210.99%21%402103138417972991553884008e1045%2112000059425505118%21sea%21AU%218535555342%21X%211%210%21n_tag%3A-29911%3Bd%3Ad566ee45%3Bm03_new_user%3A-29895%3BpisId%3A5000000218624652&curPageLogUid=AWNX1YgeOzOs&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005012826040037%7C_p_origin_prod%3A) |
| MSK-12C02 SMD Toggle Slide Switch | 50 | Aliexpress | $0.05 | $2.50 | [Link](https://www.aliexpress.com/item/1005009888862573.html?spm=a2g0o.productlist.main.1.789f586bMMB8wG&algo_pvid=42185c99-148b-4da8-941a-1c5e3317ff09&algo_exp_id=42185c99-148b-4da8-941a-1c5e3317ff09-0&pdp_ext_f=%7B%22order%22%3A%22302%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%214.07%210.99%21%21%2127.08%216.62%21%402103119c17972996167773912e1026%2112000050487012797%21sea%21AU%218535555342%21X%211%210%21n_tag%3A-29911%3Bd%3Ad566ee45%3Bm03_new_user%3A-29895%3BpisId%3A5000000218624652&curPageLogUid=9yTZWpUnoluU&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009888862573%7C_p_origin_prod%3A) |
| JST PH 2.0 Female | 10 | Aliexpress | $0.08 | $0.80 | [Link](https://www.aliexpress.com/item/1005005310099140.html?spm=a2g0o.productlist.main.22.48c59a25wKQsal&algo_pvid=aec0351c-eee3-4605-b259-c51dd978f9b6&algo_exp_id=aec0351c-eee3-4605-b259-c51dd978f9b6-21&pdp_ext_f=%7B%22order%22%3A%2241%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%212.62%212.62%21%21%2117.50%2117.50%21%402103128817974509289963406e0e6b%2112000032580951106%21sea%21AU%218535555342%21X%211%210%21n_tag%3A-29911%3Bd%3Ad566ee45%3Bm03_new_user%3A-29895&curPageLogUid=7Ej5BqMRRcNt&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005005310099140%7C_p_origin_prod%3A) |
| 1N4148W T4 SOD-123 Diode | 100 | Aliexpress | $0.02 | $2.00 | [Link](https://www.aliexpress.com/item/1005007160563285.html?spm=a2g0o.productlist.main.1.4dbd38ed2KE0IQ&algo_pvid=55895ba7-f04d-4d98-8b35-51040019f6e2&algo_exp_id=55895ba7-f04d-4d98-8b35-51040019f6e2-0&pdp_ext_f=%7B%22order%22%3A%222318%22%2C%22spu_best_type%22%3A%22price%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%212.53%210.99%21%21%2116.80%216.56%21%402103128917973000082613033e0ffa%2112000039653324544%21sea%21AU%218535555342%21X%211%210%21n_tag%3A-29911%3Bd%3Ad566ee45%3Bm03_new_user%3A-29895%3BpisId%3A5000000218624652&curPageLogUid=fwya6tY9XyB1&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007160563285%7C_p_origin_prod%3A) |
| M2 Pan head screws 8mm | 50 | Aliexpress | $0.03 | $1.50 | [Link](https://www.aliexpress.com/item/1005008512900059.html?spm=a2g0o.cart.0.0.31a838daRNHySL&mp=1&pdp_npi=6%40dis%21USD%21USD+3.21%21USD+3.07%21%21USD+2.35%21%21%21%402101ef5e17974653165666517e1003%2112000045495593378%21ct%21AU%218535555342%21%211%210%21) |
| SK6812 MINI-E RGB | 100 | Aliexpress | $0.033 | $3.33 | [Link]([https://aliexpress.com](https://www.aliexpress.com/item/1005008474122359.html?spm=a2g0o.cart.0.0.13f738daWKpfuj&mp=1&pdp_npi=6%40dis%21USD%21USD+3.59%21USD+3.33%21%21USD+3.02%21%21%21%402103274a17973260697624117e0cf0%2112000045303411282%21ct%21AU%218535555342%21%211%210%21)) |
| Lot 0603 1% Resistor 806K ohm | 100 | Aliexpress | $0.02 | $2.00 | [Link](https://www.aliexpress.com/item/1005005459557840.html?spm=a2g0o.cart.0.0.13f738daWKpfuj&mp=1&pdp_npi=6%40dis%21USD%21USD+1.73%21USD+1.73%21%21USD+1.57%21%21%21%402103274a17973260697624117e0cf0%2112000033166884234%21ct%21AU%218535555342%21%211%210%21) |
| 1210 SMD Resistor 1% 0.5W 2M | 50 | Aliexpress | $0.05 | $2.50 | [Link](https://www.aliexpress.com/item/1005007286921812.html?spm=a2g0o.cart.0.0.13f738daWKpfuj&mp=1&pdp_npi=6%40dis%21USD%21USD+4.79%21USD+2.25%21%21USD+2.04%21%21%21%402103274a17973260697624117e0cf0%2112000040073419955%21ct%21AU%218535555342%21%211%210%21) |
| 10K ohm 1% F 1002 1/8W SMD Resistor Chip | 200 | Aliexpress | $0.01 | $2.00 | [Link](https://www.aliexpress.com/item/2011573653.html?spm=a2g0o.cart.0.0.13f738daWKpfuj&mp=1&pdp_npi=6%40dis%21USD%21USD+1.33%21USD+1.33%21%21USD+1.20%21%21%21%402103274a17973260697624117e0cf0%2112000027829387814%21ct%21AU%218535555342%21%211%210%21) |
| AO3401A MOSFET P-CH 30V | 50 | Aliexpress | $0.04 | $2.00 | [Link](https://www.aliexpress.com/item/1005005356340720.html?spm=a2g0o.cart.0.0.13f738daWKpfuj&mp=1&pdp_npi=6%40dis%21USD%21USD+2.16%21USD+2.16%21%21USD+1.96%21%21%21%402103274a17973260697624117e0cf0%2112000032728793449%21ct%21AU%218535555342%21%211%210%21) |
| 0603 50V SMD Ceramic Capacitor | 100 | Aliexpress | $0.01 | $1.00 | [Link](https://www.aliexpress.com/item/4000092679242.html?spm=a2g0o.cart.0.0.13f738daWKpfuj&mp=1&pdp_npi=6%40dis%21USD%21USD+1.15%21USD+1.15%21%21USD+1.04%21%21%21%402103274a17973260697624117e0cf0%2110000000244581397%21ct%21AU%218535555342%21%211%210%21) |
| PCB | 1 | JLCPCB | $15.20 | $15.20 | [Link](https://cart.jlcpcb.com/shopcart/cart/?_t=1797450375978&spm=cart.2001&up_spm=Jlcpcb.Loginpage.1003) |
| Estimated total shipping | 1 | - | - | $19.89 | - |
| **Total** | 14 Items | | | **$105.18** | |

**Note you may see extremely high amounts like, 50, 100, 200, these are just the quantity in the pack of which you want to order*
