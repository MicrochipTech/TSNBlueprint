# TSN Blueprint

<a name="introduction"></a>
## Introduction

This document is a guide for learning Time Sensitive Networking (TSN) basic features using Microchip Velocity Switches and the Keysight Novus Mini. This document will cover hardware and software setup, TSN configuration, and TSN test results.

<a name="table-of-contents"></a>
## Table of Contents

- [Introduction](#introduction)
- [Blueprint Requirements](#blueprint-requirements)
- [Blueprint Prerequisites](#blueprint-prerequisites)
- [Blueprint Setup](#blueprint-setup)
  - [Hardware Setup](#hardware-setup)
  - [Software Setup](#software-setup)
- [Using the Blueprint](#using-the-blueprint)
  - [Testing the Endpoints](#testing-the-endpoints)
  - [TSN Features](#tsn-features)
    - [gPTP (IEEE 802.1AS)](#gptp-ieee-8021as)
      - [Description](#description)
      - [Simple Grandmaster/Slave Configuration Steps](#simple-grandmasterslave-configuration-steps)
    - [TAS (IEEE 802.1Qbv)](#tas-ieee-8021qbv)
        - [Description](#description-1)
        - [8 Queue Gates Configuration Steps](#8-queue-gates-configuration-steps)
    - [CBS (IEEE 802.1Qav)](#cbs-ieee-8021qav)
      - [Description](#description-2)
      - [Shaping Queue 0 using VelocityDrive CT GUI](#shaping-queue-0-using-velocitydrive-ct-gui)
- [Design Overview](#design-overview)
- [Appendix A: Troubleshooting Guide](#appendix-a-troubleshooting-guide)
  - [LED Status Decoding](#led-status-decoding)
  - [Serial and UART Issues](#serial-and-uart-issues)
  - [Hardware Setup Issues](#hardware-setup-issues)
- [Documentation and Support](#documentation-and-support)
- [Glossary](#glossary)

<a name="blueprint-requirements"></a>
## Blueprint Requirements
Components required for this blueprint are found in ***Table 1*** below. 
<div>
  <p align="center"><b>Table 1.</b> Blueprint Requirements</p>
<div align="center">

| Category | Requirement | Description |
| :---: | :--- | :--- |
| **Hardware** | **Keysight Novus Mini** | Network Endpoint |
| **Hardware** | **Microchip Switch EV23X71A** | Network Switch (Firmware Version: PelocitySP-v2026.06-1LAN969x)|
| **Hardware** | **(4x) Ethernet Cables** | Ethernet Connection Cables |
| **Hardware** | **(2x) USB Cables** | USB Connection Cables |
| **Hardware** | **Linux Computer** | Linux Computer Capable of Elevated Permissions (Ubuntu 22.04 was used for guides in this blueprint)|
| **Software** | **VelocityDrive SP** | VelocityDrive Software Support Package (SP) (Commit #7101733)|
| **Software** | **VelocityDrive CT** | VelocityDrive Configuration Tool (CT) (V. 2025.07.12)|
| **Software** | **Serial Communication** | (Minicom or other) Software for Serial Communication with the Network Switch |
| **Documentation** | **VelocityDrive CT User Guide** | User guide for VelocityDrive CT |
| **Documentation** | **VelocityDrive SP Guide** | User guide for VelocityDrive SP |

</div>
</div>

<a name="blueprint-prerequisites"></a>
## Blueprint Prerequisites

It is assumed that Docker, Git, and Wireshark are already installed and available on your machine.

To verify that docker is installed run the following command and verify the output.

```
$ docker --help
Usage:  docker [OPTIONS] COMMAND

A self-sufficient runtime for containers

Common Commands:
  run         Create and run a new container from an image
  exec        Execute a command in a running container
  ps          List containers
  build       Build an image from a Dockerfile
  pull        Download an image from a registry
  push        Upload an image to a registry
  images      List images
  login       Authenticate to a registry
  logout      Log out from a registry
  search      Search Docker Hub for images
  version     Show the Docker version information
  info        Display system-wide information

  ...
  ```

To verify that git is installed run the following command and verify the output.

```
$ git --help
usage: git [--version] [--help] [-C <path>] [-c <name>=<value>]
           [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
           [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--bare]
           [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
           [--super-prefix=<path>] [--config-env=<name>=<envvar>]
           <command> [<args>]

...
```

To verify that wireshark is installed run the following command and verify the output.
```
$ wireshark --help
...

Usage: wireshark [options] ... [ <infile> ]

Capture interface:
  -i <interface>, --interface <interface>
                           name or idx of interface (def: first non-loopback)
  -f <capture filter>      packet filter in libpcap filter syntax
  -s <snaplen>, --snapshot-length <snaplen>
                           packet snapshot length (def: appropriate maximum)
  -p, --no-promiscuous-mode
                           don't capture in promiscuous mode

...
```
If you do not have docker and git utilities installed and are running a Linux distribution that has ``apt`` you can run the following commands to install the utilities.

```
$ sudo apt install docker.io

$ sudo apt install git

$ sudo apt install wireshark
```

<a name="blueprint-setup"></a>
## Blueprint Setup

To configure the blueprint, follow these steps:

1. Hardware setup
1. Software setup


<a name="hardware-setup"></a>
### Hardware Setup

This section defines how to set up the hardware. The Keysight Novus Mini acts as the endpoints. The Microchip Switch EV23X71A is the network switch. Use the following diagrams and instructions to set up the hardware. 

![TSN_TOPOLOGY](./resources/blueprint_topology.png)
<h4 align="center">Blueprint Schematic</h4>

<br>
<br>

![switch_connections](./resources/ethernet_connector_faces.png)
<h4 align="center">Recommended Microchip Switch EV23X71A Ports</h4>
<br>
<br>

![switch_USB](./resources/switch_usb.png)
<h4 align="center">USB Port callout on Microchip Switch EV23X71A Network Switch</h4>
<br>
<br>

1. Use the USB C port of the Microchip Switch EV23X71A to connect to the Linux Computer via USB.

1. Use the maintenance port of the Keysight Novus Mini to connect to the Linux Computer via Ethernet.

1. Connect the Keysight Novus Mini Port 3 to the Velocity Switch EV23X71A using Ethernet as shown above. 

1. Connect the Keysight Novus Mini Port 4 to the Velocity Switch EV23X71A using Ethernet as shown above. 

1. Supply power to the Keysight Novus Mini.

1. Press the reset button on the Keysight Novus Mini.

1. Supply power to the Velocity Switch EV23X71A using the barrel jack.

1. Actuate the power switch to turn on the Velocity Switch EV23X71A.

1. Supply power the the Linux Computer. 

1. Turn on the Linux Computer.

<a name="software-setup"></a>
### Software Setup

<a name="verify-switch-firmware"></a>
#### Verify Switch Firmware

The serial terminal can be used to confirm the firmware version of the switch. The communication protocol used, MUP1CC, is not human readable, but can still be used to confirm the firmware version. 

To begin, open a serial connection the switch using minicom. The user may use any serial monitor of their choice, but the serial monitor must be set up to use a 115200 baud rate, no parity or flow control, 8 data bits, and 1 stop bit. For the purpose of this guide Minicom was used. Copy and paste the command below: 

``$ sudo minicom -b 115200 -D /dev/ttyACM0``

Once in Minicom, enter ``>p<<8553`` into the console (either by typing or copy and pasting). If you choose to type it out, you will not be able to see what you are typing as you type it. Once finished you should see a message from the switch appear in the terminal automatically. The firmware version of the switch is defined by the text characters between the ``>`` and ``<``. the characters following the ``<`` is a four digit checksum. Beyond this it is practically impossible to use the MUP1 interface with a classic terminal emulator (like Minicom). If your firmware is not up to date, refer to the documentation that details updating the network switch firmware [here](https://microchip-ung.github.io/velocitydrivesp-documentation/vd-docs/doc-sw-packets.html).

![P8553_result](./resources/p8553_result.png)

#### VelocityDrive SP Install & Verification
In order to gain access to the VelocityDrive SP you will need to clone the Git repository using a series of linux commands. To clone the repository, copy the command below: 

Clone the VelocityDrive SP repository: 

``$ git clone https://github.com/microchip-ung/velocitydrivesp-support -b main``

Once the repository is cloned and installed on your local machine, enter the cloned repository changing to it's directory. 

Enter the Velocity Drive SP directory: 

``$ cd velocitydrivesp-support/``

Verify that VelocityDrive SP is functioning by getting the running configuration using the command below. By getting the running configuration from the EV23X71A Network switch, we confirm that VelocityDrive SP is able to communicate directly with the network switch.

``dr mup1cc -d /dev/ttyACM0 -m get``

Once run, if successful, the terminal will display a message stating that a serial port has been opened, and will be followed by various lines of configuration text.



### Setting up the VelocityDrive Configuration tool (CT)

In order to set different configurations at large, or configure patches to the switch, you will use the VelocityDrive CT. Download the tool [here](http://mscc-ent-open-source.s3-website-eu-west-1.amazonaws.com/?prefix=public_root/velocitydrivect/2025.06/). Once you have access to download the VelocityDrive CT, download the most recent tarball of the VelocityDrive CT (UI, not CLI). The image shown below shows the version downloaded for this Blueprint from the download site.

![CT_Download](./resources/which_ct.png)

After you have downloaded the correct VelocityDrive CT, move the tarball file to the directory of your choice, and then run the following command to extract the tarball.

Command: 

``$ tar -xf Microchip_VelocityDRIVE_CT-UI-linux-2025.07.12.tgz``

Once you have extracted the program, open a graphic based file explorer, and navigate to the newly created directory with the same name as your downloaded tarball. The newly created folder shares the same name, but does not have the .tgz appended at the end. 

![sw_folder](./resources/software_folder.png)

Once you have opened the correct software folder, go ahead and run the software. Select and run the  file shown below.

![run_sw](./resources/runner.png)

From here, the software setup is complete. Refer to the TSN Features setup for further guidance on feature configuration. Below is what the running VelocityDrive CT should look like initially when running.

![CT_running](./resources/ct_running.png)

<a name="using-the-blueprint"></a>
## Using The Blueprint

### Testing the Endpoints

Before configuring TSN on the network switch, a basic ethernet test with the endpoints will be completed to verify their operation. The Keysight Novus Mini is used for the feature configuration in this guide; if you are utilizing a different endpoint configuration, or you have already confirmed the proper operation of your endpoints, you can skip to the [TSN Features](#tsn-features) section of this guide to begin configuring TSN features on the network switch. To begin endpoint operation verification, the user must first enter the Keysight Novus Mini platform suite. To enter the suite, the user must enter the address of the network switch (format example: "172.16.0.2") in the address bar of any web browser like Google Chrome, or Firefox. Once in the platform the user must then select **IxNetwork**, the leftmost option of the three center options, to enter the appropriate setup suite for this configuration. 

![login_dashboard_novus](./resources/novus_dash.png)

Once in the appropriate suite, select the **Files** button in the top left corner of the suite.

![Files_Button](./resources/files_button.png)

From there, select the **New** button.

![New_Button](./resources/new_button.png)

After selecting ***New**, select the **New Config** button.

![New_Configuration](./resources/new_config.png)

The suite will prompt you to confirm that you would like to create a New Configuration (Config). Select **OK**.

![New_Config_OK](./resources/ok_new_config.png)

After the new configuration menu has been brought up, select the **Samples** tab on the left area of the suite.

![Samples](./resources/samples_button.png)

Once in the **Samples** tab menu, select the **Basic** dropdown menu.

![Basic](./resources/basic_dropdown.png)

Select **Ethernet** and the suite will display the **Ethernet Topology** view.

![Ethernet_Topology_View](./resources/eth_topology_view.png)


From within the **Ethernet Topology** view, select the icon with the red **X** through it above **1 port**. 

![Port_Sel](./resources/port1_view.png)

Select Port **3**

![Sel_Port_3](./resources/select_port_3.png)

Select **OK**

![Confirm_Port_3](./resources/okay_button_port_sel.png)

After selecting **Port 3**, return your attention to the **Ethernet Topology** area of the suite and select the icon with the red **X** through it above **2 port**. 

![Ethernet_Topology_View](./resources/eth_topology_view.png)

Select Port **4**

![Sel_Port_4](./resources/select_port_4.png)

Select **OK**

![Confirm_Port_4](./resources/okay_button_port_sel.png)

The port configuration for standard best effort ethernet has been completed, it is now time to test that the configuration has been set properly. Select the **Traffic** tab in the top right area of the suite.

![Traffic_Tab](./resources/traffic_tab.png)

Before running the best effort operation test, **left click** on the box below the **Frame Rate** column label (The box to select will be pre-populated with some line rate as a percentage). Once the box has been selected, a menu will pop up, change the value of the **Line Rate** row to **100%**, this allows best effort traffic to flow at the maximum rate possible. 

![Line_Rate_Change](./resources/max_line_rate.png)

Select **OK**

![Line_Rate_OK](./resources/line_rate_okay.png)

Once finished setting the Line Rate to 100% the ethernet test test is ready to begin. Select the **Statistics** tab at the top right of the suite before beginning the test to open the **Statistics** view.

![Statistics](./resources/statistics_view.png)

Once in the **Statistics** view, move your attention to the top left area of the suite and select the **Test** button with the green triangle arrow to the left of it. This will begin testing the best effort ethernet configuration. 

![Test_Button](./resources/test_button.png)

If this is the first time selecting **Test** in the current user session (and on the current configuration), there is a chance the system may take some time to prepare the test. System test preperation progress can be monitored at the top right area of the suite. 

The configuration test results are outputted in the center of the testing suite becuase the **Statistics** page is active. The user may move to other tabs during the test, but cannot modify the test while running, and the user cannot view test statistics without being on the **Statistics** page.

![Verify_Results](./resources/results_verify.png)

<a name="tsn-features"></a>
## TSN Features

### gPTP (IEEE 802.1AS)
#### Description
The Generalized Precision Time Protocol (gPTP), specified by IEEE 802.1AS, provides sub-microsecond time synchronization between network devices. Operating directly at Layer 2 Ethernet for maximum speed and determinism, gPTP avoids standard PTP (IEEE 1588) Layer 3 overhead. The network automatically elects a primary time source—the Grandmaster Clock—via the automated Best Master Clock Algorithm (BMCA). Precise alignment is achieved through strict hardware-timing constraints and a localized peer-to-peer delay measurement mechanism.

#### Simple Grandmaster/Slave Configuration Steps

In this set-up, there will be 2 endpoints with the LAN969x switch in between. One endpoint will act as the grandmaster (GM) and the other endpoint will act as the slave. 

In the VelocityDrive CT, click on the Configurations tab on the top:
![alt text](./resources/config_menu.png)

Then click the **+** on the right hand side to create a new Configuration.

Open the new configuration and click the bookmark icon to make a local copy of the configuration currently running on the switch:
![alt text](./resources/data_store.png)

Open the configuration and select **ptp** to configure gPTP:

![alt text](./resources/config_list.png)

Click into **instances -> instance**, then click **Add Item**. The instance index should be 0:

![alt text](./resources/ptp_instance.png)

Click into **instance[instance-index='0']** and add **default-ds**, **ports**, and **servos**:

![alt text](./resources/ptp_instance_fields.png)

Now we will configure each part starting with default-ds. Ensure the domain number is 0, external-port-config-enable is false, instance-enable is true. Ensure priority1 and priority2 are set to 150 and 255 respectively. Compared to the Novus Mini, priority1 and priority2 on the switch must be higher than the setting on the Novus to allow the Novus to be the grandmaster (GM).

![alt text](./resources/ptp_instance_config.png)


In servo, open servos, then click **Add Item** to add a servo. Then click into **servo[servo-index='0']**. Ensure that servo-index is set to 0, ltc-index is set to 0 and the servo-type is set to pi:

![alt text](./resources/ptp_servo_config.png)

In ports, open port then click **Add Item** twice to add two ports. Open the first one. Set the port index to the port number that is connected to the master endpoint. In this case, the port number is 11. Add **port-ds** by checking the box below and clicking **Add Selected**:

![alt text](./resources/ptp_port_config.png)

Open **port-ds** and add **port-enable** to the configuration. Ensure this is enabled by setting it to true:

![alt text](./resources/ptp_port_portds_config.png)

Repeat the same steps for port 12 by setting the port index connected to the slave endpoint to 12 and ensuring port 12 is enabled:

![alt text](./resources/ptp_port_list.png)

Now on the IxNetwork, add the **AS2020 Master and Slave 2 domains** sample in Files->Samples->TSN.

![alt text](./resources/ixnetwork-test-sample.png)

Map the master port to a port, in this example, it is mapped to port 3. Map the slave port to a different port, in this example, it is port 4.

![alt text](./resources/ixnetwork-ports.png)

Ensure the multipier is set to 1 on both the master and slave.

Click the Protocol tab, and select PTP on the left-hand side under **Protocol Selection**. Then click the **gPTP** tab. Uncheck **Enable CmIds** for both the master and slave:

![alt text](./resources/ixnetwork-protocol-tab.png)

Then click **Test** to run the test:

![alt text](./resources/ixnetwork-test-button.png)

The passing result is shown here:

![alt text](./resources/ixnetwork-gptp-passing.png)

Click the Statistics tab and select **PTP Drill Down** to see PTP statistics. The offset on the slave should be within a few milliseconds from the GM, which is the exact difference in time between the local clock on the slave and the GM clock. The path delay should also be low, in this case, 23 ns, which is the tavel time the packet spends in the physical cable.

![alt text](./resources/ixnetwork-gptp-ptpdrilldown.png)

### TAS (IEEE 802.1Qbv)
#### Description

The Time Aware Shaper (TAS) coordinates with gPTP (IEEE 802.1AS) as a shared time reference to open and close virtual queue gates. This creates dedicated windows for uninterrupted, high-priority Ethernet traffic while blocking lower-priority traffic. The gates control this flow based on an ever-repeating, programmable timetable.

#### 8 Queue Gates Configuration Steps

In this setup, there will be 2 endpoints with the LAN969x switch in between. The switch will be configured to have 8 queue gates or traffic classes running on roughly a 1 ms cycle. Each gate will be open for approximately 125 microseconds.

![alt text](./resources/tas_timeline.png)

Note: Traffic Class 0 (TC0) must remain open for gPTP traffic to continue as the timing relies on gPTP sychronization. Closing it will cause the timing to be unreliable and unexpected behavior in TAS can occur.

To begin, make sure you have the configuration loaded from the [Simple Grandmaster/Slave Configuration Steps](#simple-grandmasterslave-configuration-steps) section. If you have not done so, you can either go to gPTP section and follow the steps there or load the gPTP configuration that is in the configuration directory.

First, click into **ptp->instances->instance-instance[instance-index='0']->servos->servo->servo[servo-index='0']** and set the **ltc-index** to 1:

![alt text](./resources/tas_ptp_ltc_index.png)

Go back to the root by clicking **/ (root)**. Next, click into **bridges->bridge->bridge[name='b0']->component->component[name='c0']->filtering-database->vlan-registration-entry** and click **Add Item**:

![alt text](./resources/tas_vlan_registration_entry.png)

Click into the new item and add **port-map** and **entry-type** and set the vids to **1000** and entry-type to **static**:

![alt text](./resources/tas_vlan_registration_type_id.png)

Next, click into **port-map** and click **Add Item** twice. Click into the first one and set the **port-ref** to 11, then click into **static-vlan-registration-entries** and ensure it is set to **tagged**:

![alt text](./resources/tas_vlan_tagged_entry.png)

Do the same step for the other port on port 12 in the port map.

Go back to the root by clicking **/ (root)**.

Click into **interfaces->interface->interface[name='11']->bridge-port** and set the port-type to **c-vlan-bridge-port**:

![alt text](./resources/tas_interface_bridge_port_type.png)

Next, click into **pcp-decoding-table->pcp-decoding-map** and click **Add Item**. This should add a map with type of 8P0D:

![alt text](./resources/tas_pcp_map_type.png)

Click into **pcp-decoding-map[pcp='8P0D']** and click **Add Item** 8 times to add 8 entries into the PCP mapping table. It should look like this (with priority 7 also there):

![alt text](./resources/tas_pcp_map_list.png)


In each item in the mapping, ensure that the **priority-code-point** and **priority** matches. In the image below, a sample for priority 3 is shown:

![alt text](./resources/tas_pcp_map_item_sample.png)

After that, repeat the same steps for port 12 for setting the port-type to **c-vlan-bridge-port** and setting up the **pcp-decoding-table**.

Now, we are going to switch to using the CLI. This was done earlier in the blueprint when using `dr mup1cc` to access the device. The rest of the TAS configuration is going to take place there.

**Note:** Make sure you have the TAS YAML files that are in the repo on your machine as these yaml files will be used to configure the TAS on the switch.

In the terminal, pull the current TAS configuration:

`$ dr mup1cc -d /dev/ttyACM0 -m fetch -i tas_baseline.yaml`

You should see TAS disabled with **gate-enabled** set to false.

In order to set-up TAS properly, the current clock time must be fetched and the TAS configuration must configured to be enabled in a future time.

Fetch the current TAS time:

`$ dr mup1cc -d /dev/ttyACM0 -m fetch -i tas_current_time.yaml`

Copy the current time and edit the `tas_configure_patch.yaml` file. Set the **admin-base-time** with the current time with 120 seconds added to it:

![alt text](./resources/tas_set_admin_base_time.png)

Save the changes to the yaml. Next, we are going to enable the TAS configuration by entering:

`$ dr mup1cc -d /dev/ttyACM0 -m ipatch -i tas_configure.patch.yaml`

Then immediately after, fetch the TAS configuration:

`$ dr mup1cc -d /dev/ttyACM0 -m fetch -i tas_baseline.yaml`

You should see the configuration loaded and `config-pending` set to true. This means that the configuration has been loaded and is waiting for the clock to reach the set admin base time that was set. Once this happens, TAS will be enabled.

Once the TAS has been enabled, the IxNetwork can be set-up for testing. Load the 802.1Qbv - Talker and Listener sample (the second one) in **Files->Samples->TSN**:

![alt text](./resources/ixnetwork-tas-sample-test.png)

Map the master port to a port, in this example, it is mapped to port 3. Map the slave port to a different port, in this example, it is port 4.

![alt text](./resources/ixnetwork-ports.png)

Now you can begin the test by clicking the **Test** button and you should see traffic coming into the Novus Mini's RX ports at the correct time intervals.

To verify this, click Capture:

![alt text](./resources/ixnetwork-tas-capture-button.png)

Then click **Ethernet - 002** and ensure that **Enable Data Capture** is enabled:

![alt text](./resources/ixnetwork-tas-capture-set-up.png)

Then click the Play Capture button:

![alt text](./resources/ixnetwork-tas-play-capture.png)

Let this run for about 5-10 seconds, then click the same button to end the capture. Then expand the Captured Files tab to download the data capture:

![alt text](./resources/ixnetwork-tas-data-capture-file.png)

Open the file in Wireshark and you can see the packets in each gate come in at about 125 microseconds apart:

![alt text](./resources/ixnetwork-tas-wireshark.png)


When finished, in the terminal, ensure that you clean up the TAS configuration by entering:

`$ dr mup1cc -d /dev/ttyACM0 -m ipatch -i tas_teardown.patch.yaml`

### CBS (IEEE 802.1Qav)
#### Description:

The Credit Based Shaper (CBS) is in compliance with IEEE 802.1Qav. Credit Based Shaping is a data processing algorithm set by the IEEE that allows different queues (VLAN groupings/traffic classes) to transmit data frames using "credits". Frames will only be sent when the number of credits available is greater than or equal to zero. When frames are transmitting, credits decrease at a set rate; when frames are not being sent, available credits increase at a set slope. The two slopes which modify credits are referred to as "Idle" and "Send" slopes. If a queue (port grouping) is the process of sending data and the credit balance drops into the negative, then the queue will finish its transmission and then wait for the Idle slope to recover the credit balance to something greater than 0. The CBS also allows for seperation of high priority traffic classes from regular best effort traffic. When high priority traffic classes are put into "credit debt" from a recent data transmission, best effort traffic is allowed to send its frames until interupted by the higher priority, credit based traffic.

#### Shaping Queue 0 using VelocityDrive CT GUI

In this setup, there will be 2 endpoints with the LAN969x switch in between. One endpoint will send best effort traffic, and the other will recieve the credit shaped output of the best effort traffic from the Network Switch. 

In the VelocityDrive CT, click on the Configurations tab on the top:

![alt text](./resources/config_menu.png)

Then click the **+** on the right hand side to create a new Configuration.

Open the new configuration and click the bookmark icon to make a local copy of the configuration that is currently running on the switch:

![alt text](./resources/data_store.png)

To follow this setup, enable CVLAN and PVID for ports 11 and 12. To enable CVLAN and PVID click into **/ (root) -> interface -> interface[name='11'] -> bridge-port**. Click on the **port-type (identityref)** and the **pvid (dot1qtypes:vlan-index-type -> uint32)**, then click **Add Selected**. Modify the **port-type** field to be the item that says "c-vlan-bridge", and the pvid field to be "2". 

![alt text](./resources/cvlan_pvid_enable.png)

Repeat the steps above to enable and set CVLAN and PVID for interface 12.

![alt text](./resources/cvlan_pvid_enable_12.png)

Then, add the **filtering database** by traveling to **/ (root) -> bridges -> bridge[name='b0'] -> component -> component[name='c0'] -> filtering-database -> vlan-registration-entry -> vlan-registration-entry[database-id='x'][vids='y']**. Set the vids to "2", and the entry type to "static".

![alt text](./resources/filtering_db_entry.png)

Once the filtering database entry is added, the **PCP Decoding Map** will need to be added for ports 11 and 12. Click into **/ (root) -> interfaces -> interface[name='11'] -> bridge-port -> pcp-decoding-table -> pcp-decoding-map -> pcp-decoding-map[]** and set the **pcp (pcp-selection-type -> enumeration)** **value** field to "8P0D". Repeat for interface 12.

![alt text](./resources/8P0D.png)

Then, click into **/ (root) -> interfaces -> interface -> interface[name='11'] -> bridge-port -> pcp-decoding-table -> pcp-decoding-map -> pcp-decoding-map[pcp='8P0D'] -> priority-map -> priority-map[priority-code-point='0']**. Set the **priority-code-point (priority-type -> uint8)** and **priority (priority-type -> uint8)** fields to "0", and ensure that **drop-eligible (boolean)** is disabled. Repeat steps for interface 12. 

![alt text](./resources/pcp_tc_map_0.png)

Now, click into **/ (root) -> interfaces -> interface -> interface[name=11] -> eth-qos ->config -> traffic_class_shapers**:

![alt text](./resources/config_list.png)

Click **Add Item** then click into **traffic_class_shapers[traffic-class=0]**:

![alt text](./resources/traffic_class_shapers.png)

Select **credit-based** and then click **Add Selected**:

![alt text](./resources/add_credit_based.png)

Click into **credit-based**. Select **Idle-slope** and then click **Add Selected**:

![alt text](./resources/add_idle_slope.png)

Enter the desired Idle-Slope for traffic class 0 in Kbps, or follow this example by clicking on ``No Value`` and entering 500 in the box:

![alt text](./resources/modify_idle_slope.png)

To configure more traffic classes, return to the **traffic-class-shapers** section of the resources tree, and select **Add Item** until you have your desired number of traffic classes, and then click into the desired traffic class and follow the steps as previously seen to configure each class individually. Repeat the steps for interface 12.

Now, on the IxNetwork select the **Files** button in the top left corner of the suite:

![Files_Button](./resources/files_button.png)

From there, select the **New** button:

![New_Button](./resources/new_button.png)

After selecting **New**, select the **New Config** button:

![New_Configuration](./resources/new_config.png)

The suite will prompt you to confirm that you would like to create a New Configuration (Config). Select **OK**.

![New_Config_OK](./resources/ok_new_config.png)

After the new configuration menu has been brought up, select the **Samples** tab on the left area of the suite:

![Samples](./resources/samples_button.png)

Once in the **Samples** tab menu, select the **Basic** dropdown menu:

![Basic](./resources/basic_dropdown.png)

Select **Ethernet** and the suite will display the **Ethernet Topology** view:

![Ethernet_Topology_View](./resources/eth_topology_view.png)


From within the **Ethernet Topology** view, select the icon with the red **X** through it in the box below **Ethernet Topology 1**: 

![Port_Sel](./resources/port1_view.png)

Select Port **3**:

![Sel_Port_3](./resources/select_port_3.png)

Select **OK**:

![Confirm_Port_3](./resources/okay_button_port_sel.png)

After selecting **Port 3**, return your attention to the **Ethernet Topology** area of the suite and select the icon with the red **X** through it in the box below **Ethernet Topology 2**. Then select port **4**:

![Sel_Port_4](./resources/select_port_4.png)

Select **OK**:

![Confirm_Port_4](./resources/okay_button_port_sel.png)

Select the **Ethernet 1** button within the **Ethernet Topology 1** box. On the menu that is brought up, click into **VLAN-1** and click the check-box to enable VLAN. Set the VLAN ID-1 box to "2", and the Priority-1 box to "3". Repeat for the **Ethernet 2** button within the **Ethernet Topology 2** box.

![alt text](./resources/packet_vlan_pcp_enable.png)

Select the **Traffic** tab in the top right area of the suite:

![Traffic_Tab](./resources/traffic_tab.png)

Before testing the CBS functionality, **left click** on the box below the **Frame Rate** column label (The box to select will be pre-populated with some line rate as a percentage). Once the box has been selected, a menu will pop up, change the value of the **Line Rate** row to **100%**, this allows traffic to flow at the maximum rate possible:

![Line_Rate_Change](./resources/max_line_rate.png)

Select **OK**:

![Line_Rate_OK](./resources/line_rate_okay.png)

Once finished setting the Line Rate to 100%, the ethernet test is ready to begin. Select the **Statistics** tab at the top right of the suite before beginning the test to open the **Statistics** view:

![Statistics](./resources/statistics_view.png)

Once in the **Statistics** view, select the **Test** button with the green triangle arrow to the left of it. This will begin testing the best effort ethernet configuration.

![Test_Button](./resources/test_button.png)

The configuration test results are outputted in the center of the testing suite. The left side of the suite displays the number of bits sent to the switch, and the right side displays the number of bits recieved from the switch. The number of bits recieved from the switch should match the the Idle-Slope configured in the VelocityDrive CT. Confirm that the output has converged to the Idle-Slope that was set to 500 Kbps. 500 Kbps is represented as 0.5 Mbps in the VelocityDrive CT configuration due to automatic scaling.

![Verify_Results](./resources/results_veridy_cbs.png)
<a name="design-overview"></a>
## Design Overview

This section provides a description of the design.


TODO: Put an overview of the design using div and img css tags


TODO: Explainer of the design


<a name="appendix-a-troubleshooting-guide"></a>
## Appendix A: Troubleshooting Guide

TODO: ADD MORE AS NEEDED
This appendix lists common issues seen while bringing the TSN Blueprint "up" and how to resolve them.

<a name="led-status-decoding"></a>
### LED Status Decoding

TODO if needed, make a table like above with LED labels, color meanings etc

<a name="serial-and-uart-issues"></a>
### Serial and UART Issues

TODO if needed, make a table like above with Symptom, Likely Cause and Fix headers

<a name="hardware-setup-issues"></a>
### Hardware Setup Issues

TODO if needed, make a table like above with Symptom, Likely Cause and Fix headers


<a name="documentation-and-support"></a>
## Documentation and Support

### Microchip VelocityDrive SP Download
[VelocityDrive SP Download](https://github.com/microchip-ung/velocitydrivesp-support)

### Microchip VelocityDrive CT Download
[VeloctiyDrive CT Download](http://mscc-ent-open-source.s3-website-eu-west-1.amazonaws.com/?prefix=public_root/velocitydrivect/2025.06/)

### Microchip VelocityDrive SP Guide
[VelocityDrive SP User Guide](https://microchip-ung.github.io/velocitydrivesp-documentation/vd-docs/doc-getting-started.html)

### Microchip VelocityDrive CT Guide
[VelocityDrive CT User Guide](https://www.microchip.com/en-us/software-library/velocitydrive-sp)

### Microchip EV23X71A Network Switch Firmware
[Download Version: 2026-07-10T07:22:21.000Z](http://mscc-ent-open-source.s3-website-eu-west-1.amazonaws.com/?prefix=public_root/velocitydrivesp/bin)
### Microchip FPGA Support
Microchip FPGA Support: Contact the Technical Support Center at www.microchip.com/support. Mention the FPGA Device Part number, select an appropriate case category, and upload design files while creating a technical support case.

### Microchip Customer Service
Customer Service (non-technical product support): 

North America: call 800.262.1060. 

Outside of North America: call 650.318.4460. 

Fax (Global): 650.318.8044.


<a name="glossary"></a>
## Glossary
TODO:

| Term | Definition |
| --- | --- |
| **Velocity Drive CT** | Velocity Drive Configuration Tool |
| **Velocity Drive SP** | Velocity Drive Support Package    | 
| **Network Switch**    | A Layer II Network Routing Device | 
| **Time Sensitive Networking** | Deterministic Networking | 
| **IEEE** | Institute of Electrical and Electronics Engineers | 
| **Hardware** | Electronic Hardware/Physical Electronic Device | 
| **Git** | Version Control Tool |
| **Docker** | Virtual Environment Software |
|
