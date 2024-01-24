# -blog-WSC-DEV-UG
WSC User Guide for Developers blog: notes on the attached sample code.


* GITHUB: Today that code is published in a repo that I own. I’m going to adjust its applicationID and move it under the ZebraDev account.
* ANNOTATIONS: Cleaning/Adding inline code annotations
* ZVA INTERFACES: Remove any references to the legacy (com.zebra.workstationconnect.IZVAService) interface, if any. I think we want developers to use the latest (com.zebra.valueadd.IZVAService) interface, right?
* APIs: Adding a richer .json configuration file, so more settings are included in the sample code. I think I counted 23 APIs offered to developers.
* Wondering why we document shortcutImportFile API for developers since we are not sharing (as far as I know) the MC Tool needed to build the input string for it.



Title: "Streamlining Workstation Connect Configuration: A Step-by-Step Guide for Developers"

## Foreword
This blog is an annex to the Zebra Workstation Connect User Guide for Developers (wsc-dev-ug.pdf) and is published at the following address https://developer.zebra.com/blog/streamlining-workstation-connect-configuration-step-step-guide-developers

It aims to support developers with an annotated sample project that sits at https://github.com/xxxx/ABDC

A more thorough introduction to Zebra Workstation Connect (ZWC or WSC) is found in the Zebra DevCon 2023 archive. For slides and videos, visit

- https://www.zebra.com/content/dam/zebra_dam/en/presentation/customer-facing/zebra-devcon2023-presentation-customer-facing-workstation-connect-nicola-de-zolt-en-us.pdf
- https://www.zebra.com/content/dam/zebra_dam/en/video/web-production/zebra-devcon2023-video-website-emc-power-pos-and-workstations-with-workstation-connect-nicola-de-zolt-en-us.mp4




## A high-level view of the Developer's perspective

When you need to add WSC support to your app, you have to master the following architecture

![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/9544a294-cfe9-433f-8c33-8d9dfc326fe6)

At a high level, these are the facts you need to know:
* The WSC restrictions APIs are exposed to developers through a Zebra Value Added service (ZVA), utilizing the standard Android Interface Definition Language (AIDL).
* Despite being aware of the specific WSC AIDL, the service is not accessible out of the box.
  * An Administrator must allow your app to access the ZVA by granting the appropriate permission. This happens through Stagenow and the Access Manager feature type.
* Once the circuit is closed (permission granted), your app can send WSC a configuration in the JSON format.



## Setting up Stagenow, Granting permission

ABCD

PEODEPO

## Discovering WSC AIDL

DJEIODJ

DEJIODJ



## Your first JSON Configuration

edede

deded


## Sample project structure

Here is how the sample project unfolds. For simplicity, it was kept at a bare minimum

![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/0280bb4f-a600-4c12-957c-110287e384b8)

Two folders were specifically added, ```aidl``` and ```asset```: such folders are key to WSC interfacing and configuration. The next paragraphs show how.


