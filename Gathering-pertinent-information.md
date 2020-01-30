# Example 1: ATM Machine
An automated teller machine (ATM) is an electronic telecommunications device that enables customers of financial institutions to perform financial transactions, such as cash withdrawals, deposits, transfer funds, or obtaining account information, at any time and without the need for direct interaction with bank staff.
Using an ATM, customers can access their bank deposit or credit accounts in order to make a variety of financial transactions, most notably cash withdrawals and balance checking, as well as transferring credit to and from mobile phones. ATMs can also be used to withdraw cash in a foreign country. If the currency being withdrawn from the ATM is different from that in which the bank account is denominated, the money will be converted at the financial institution's exchange rate.[10] Customers are typically identified by inserting a plastic ATM card (or some other acceptable payment card) into the ATM, with authentication being by the customer entering a personal identification number (PIN), which must match the PIN stored in the chip on the card (if the card is so equipped), or in the issuing financial institution's database.

##  Hardware
An ATM is typically made up of the following devices:

*CPU (to control the user interface and transaction devices)
* Magnetic or chip card reader (to identify the customer)
* a PIN pad for accepting and encrypting personal identification number EPP4 (similar in layout to a touch tone or calculator keypad), manufactured as part of a secure enclosure
* Secure cryptoprocessor, generally within a secure enclosure
* Display (used by the customer for performing the transaction)
* Function key buttons (usually close to the display) or a touchscreen (used to select the various aspects of the transaction)
* Record printer (to provide the customer with a record of the transaction)
* Vault (to store the parts of the machinery requiring restricted access)
* Housing (for aesthetics and to attach signage to)
* Sensors and indicators

## How ATM Works?
There are mainly two types of ATM’s which differ according to the way they operate. They can be called as
1. Leased-line ATM
1. Dial-up ATM machines
Any ATM machine needs a data terminal with two inputs and four output devices. Of course, for this to happen there should also be the availability of a host processor. The host processor is necessary so that the ATM can connect and also communicate with the person requesting the cash. The Internet Service Provider (ISP) also plays an important role in this action. They act as the gateway to the intermediate networks and also the bank computer.

A leased-line ATM machine has a 4-wire, point to point dedicated telephone line which helps in connecting it with the host processor. These types of machines are preferred in places where the user volume is high. They are considered high end and the operating costs of this type of a machine is very high.

The dial-up ATM machines only has a normal phone line with a modem and a toll free number. As these are normal connections their initial installation cost is very less and their operating costs only become a fraction of that of a leased-line ATM.

The host is mainly owned by the bank. It can also be owned by an ISP. If the host is owned by the bank only machines that work for that particular bank will be supported.
  


#  Example 2: Coffee Vending Machine

Automatic regular coffee vending machine including ground coffee powders or coffee beans of different varieties stored in different chambers, separately. When one or more varieties are selected by selection-key operation, coffee powder or powders of the selected variety or varieties are supplied by a predetermined amount into a coffee extractor together with hot water of a predetermined amount, so that a cup of straight coffee of the selected variety or a cup of blended coffee of the selected varieties can be served from the machine. The coffee concentration can be selected by operation of concentration-selection keys, and coffee with cream and/or sugar also can be obtained by cream and/or sugar selection keys which are controlled by a memory storing data on the various supply amounts. When coffee beans are stored in the chambers, the selected amounts of beans are ground in a coffee mill before delivery to the coffee extractor.

 Description of the Prior Art

A vending machine has been well known and used in the prior art wherein instant coffee, tea and/or cocoa powders are stored in respective canister and are selectively supplied by a predetermined amount into a cup together with hot wwater in response to a purchaser's request to serve a desired coffee, tea or cocoa.
An automatic vending machine for regular coffee has also been known wherein ground coffee powder is stored in a canister and is supplied by a predetermined amount to a coffee extractor together with hot water in response to a vending request to serve a regular coffee.
In a certain type of such a regular coffee vending machine, coffee beans are stored in a canister and a predetermined amount of coffee beans is ground by a coffee mill at a vending operation.
In various known coffee vending machines, only one powder can be selected from different kinds of powders or beans contained in canisters at one vending request.
However, if various varieties straight coffees and various blended coffees are selectively available from a vending machine, the vending machine would be quite convenient for purchasers.

 ## Components of Coffee Vending machine.
* Vending Milk Pump, Capacity: 1.5 - 3.5 Lit/min. 
* 80w PTC Heater For Coffee Vending Machines. 
* Vending Machine Controller BoardAsk Price. 
* Vending Machine Heating Element.

##  Mechanism
A vending machine works on the inherently very simple principle of making a payment to receive the appropriate product.
An article dispenser for dispensing articles from a vending machine includes an article storage area which has a bottom opening through which articles are dispensed and a front opening through which articles are loaded in a manner to form two vertically adjacent stacks. An article dispensing mechanism successively dispenses the lowermost articles stacked in the storage area through such bottom opening by the mechanism including a rotatable shaft which vertically extends within the storage area to divide the storage area into the two vertical stacks or columns. A control plate is fixed to the lower end of the rotatable shaft to control the operation of a pair of pivotally mounted doors positioned below the two vertical stacks of articles, respectively. As these doors open and close upon rotation of the rotatable shaft, the lowermost articles in the storage area are successively dispensed. The article dispensing mechanism further includes an article holder mechanism located at the lower end of the storage area to hold the articles in one stack, except for the lowermost article, in a stacked position during the opening of the door. The holder mechanism includes a holding surface portion which extends from one side of the rotatable shaft to frictionally engage the adjacent article in one stack to hold this article between the holding surface portion and the inner surface of the storage area, and a projection extending from the rotatable shaft at a level disposed below the holding surface portion. The holder mechanism further includes a pushing member extending from the rotatable shaft in a direction opposite to the direction of such projection, the pushing member acting to guide the lowermost article in a stack toward the outside of storage area bottom opening.
# Example 3: Vending machine
A vending machine is an automated machine that provides items such as snacks, beverages, cigarettes and lottery tickets to consumers after money, a credit card, or a specially designed card is inserted into the machine.The first modern vending machines were developed in England in the early 1880s and dispensed postcards. Vending machines exist in many countries, and in more recent times, specialized vending machines that provide less common products compared to traditional vending machine items have been created.
 # MDB (Multi drop bus)
The mechanism behind any vending machine is The multidrop bus used by vending machine controllers to communicate with the vending machine's components, such as a currency detector, is also called MDB (for Multi-Drop Bus). In use since the 1980s, it is now an open standard of the National Automatic Merchandising Association, or NAMA. The devices communicate in a single-master, multiple-slave configuration using the MDB protocol, which is based on a Motorola[specify] 9-bit UART implemented as an 8-bit data value with an additional mode bit. The mode bit differentiates between ADDRESS and DATA bytes. The master sends messages containing one address byte and a variable number of data bytes. The bus "slave devices" listen for an address, and if it matches their address that slave device will process the message and respond to the master.[3] Though 9-bit compliant UARTs are not popular in PCs, they can be found in many microcontrollers.
The physical connection is realized as a serial bus with a fixed data rate of 9600 baud. There are just 2 communications signals plus the essential common-ground reference signal. The TX signal goes from the MASTER to every SLAVE device. The RX signal goes from every SLAVE device to the MASTER device. Both signals have pull-ups. The bus is driven at every transmitter by an open collector transistor driver, and isolated at each receiver with an opto-isolator - though cable harnesses carrying the communication signals may also carry 24-volt power and ground signals to devices, meaning the devices may not be isolated from each other as they share the same power bus. Some devices, however, may have alternate power supplies, especially devices with motors and high current needs such as vintage bill acceptors or currency detector devices.
## design of a vending machine
![](https://www.vendnetusa.com/Conlux/CCM5G_Series/CCM5G_Series_Manual/images/029.jpg)
![](https://www.vendnetusa.com/Conlux/CCM5G_Series/CCM5G_Series_Manual/images/032.jpg)
# EXAMPLE 4 MILK VENDING MACHINE:
## Parts:
* Bill validator.
* Coin mechanism.
* Control board.
* Money safe.
* Power reset button.
* Storage label.
* Electrical label.
* Bill acceptor.
* Select button.
* Product outlet.
* Sensors.
## Features:
* The machine outer body is made up of AISIS.S.304foodgrade
* Electronic push button operated with separate button for dispensing 200ml,500m1 and 1000m1
* ProgrammableTankcleaningwithshowertypeforcedhotwaterspraycleaning100degrees,
* with special S.S.304 rotating spray nozzle,separate boiler with a cut of the system for hot water
cleaning
* Special high-speedmotorpumpwithpressureisusedtowaterforcleaningprocessandalsofor
milk for dispensing
* SS304 agitator blade for even distribution and to avoid any ice formation
* SS304 doors with locking arrangements
* Provision for water & milk in let and draining of waste milk provided
* The speed of vending in 200m1 in 1 seconds and 500m1 in 2.5 seconds and 1000m1 in 4.5
seconds
* Control panel is provided for controlling refrigeration,water heating,on & off of machines
* GPRS system is also attached
## Other Details:
* Construction :All S.S.304 Including Pipe & Frming5
* Working Through : Push Button System & Coin System
* Machine Control System :Electrical Controls
* Vending Range: 200ml To 1000ml
* Vending Speed Of 1000ml :4351 Ms
* Vending Speed Of 5ooml: 2451 Ms
* Vending Speed Of 200ml :1101 Ms
* Vending System :Digital Timer Controller
* Cleaning System :Through Water Heating Process
* Led Bulb Provided
* Milk Pump Provided
## Working:
Vending machines measure coins and read paper money. Each machine differs slightly,but
in general,it identifies each coin with an electromagnetic field which measures thickness
and diameter .Dollar bills are scanned with a laser,which transmits to a small computer that
deciphers each denomination....Collect the money .We have firm allegiance in developing
finest grade Milk Vending Machine . We have developed a state of art infrastructure to develop
the innovative range of milk vending machine that is widely popular for its robust design and
ease of use . The offered machine is widely installed at dairy farms and milk dispenser shops.
Designed and developed a tour well-integrated setup the offered machine comes in various milk
capacity.Further,we are sourcing the best-suited components for developing the high
performing machine which is accessible from us with dispenser options









