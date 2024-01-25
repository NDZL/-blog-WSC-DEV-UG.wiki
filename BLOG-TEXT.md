<br>  

## Foreword
This blog is an annex to the Zebra Workstation Connect User Guide for Developers (wsc-dev-ug.pdf) and is published at the following address https://developer.zebra.com/blog/streamlining-workstation-connect-configuration-step-step-guide-developers

It aims to support developers with an annotated sample project that sits at https://github.com/xxxx/ABDC

A more thorough introduction to Zebra Workstation Connect (ZWC or WSC) is found in the Zebra DevCon 2023 archive. For slides and videos, visit

- [https://www.zebra.com/content/dam/zebra_dam/en/presentation/customer-facing/zebra-devcon2023-presentation-customer-facing-workstation-connect-nicola-de-zolt-en-us.pdf](https://www.zebra.com/content/dam/zebra_dam/en/presentation/customer-facing/zebra-devcon2023-presentation-customer-facing-workstation-connect-nicola-de-zolt-en-us.pdf)
- [https://www.zebra.com/content/dam/zebra_dam/en/video/web-production/zebra-devcon2023-video-website-emc-power-pos-and-workstations-with-workstation-connect-nicola-de-zolt-en-us.mp4](https://www.zebra.com/content/dam/zebra_dam/en/video/web-production/zebra-devcon2023-video-website-emc-power-pos-and-workstations-with-workstation-connect-nicola-de-zolt-en-us.mp4)

<br>  

<br>  

<br>  



## A high-level view of the Developer's perspective

When you need to add WSC support to your app, you have to master the following architecture

![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/9544a294-cfe9-433f-8c33-8d9dfc326fe6)

At a high level, these are the facts you need to know:
* The WSC restrictions APIs are exposed to developers through a Zebra Value Added service (ZVA), utilizing the standard Android Interface Definition Language (AIDL).
* Despite being aware of the specific WSC AIDL, the service is not accessible out of the box.
  * An Administrator must allow your app to access the ZVA by granting the appropriate permission. This happens through Stagenow and the Access Manager feature type.
* Once the circuit is closed (permission granted), your app can send WSC a configuration in the JSON format.

<br>  

<br>  

<br>  


## Setting up the Workstation Connect service

* As the first step, install the ZWC driver found at [https://www.zebra.com/us/en/support-downloads/software/productivity-apps/workstation-connect.html](https://www.zebra.com/us/en/support-downloads/software/productivity-apps/workstation-connect.html).

  Prefer the latest version, unless you have a specific version need.

* Be mindful to check the OS version compatibility.

  At the time of writing, this is where WSC is supported

    
    ![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/32dafe35-f58c-4b59-8fbb-31b6bec74475)


</br>


<br>  

<br>  

<br>  


## Setting up Stagenow, Granting permission

As mentioned earlier above, the Access Manager feature must be invoked to grant the needed permission to call a ZVA.

It appears as follows

![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/0437e8d9-e2f9-4c41-9353-823b40d2e6c4)

The relevant fields, to be filled in, are

* **Service Access Action**: set it to _"Allow Caller to Call Service"_
* **Service Identifier**: this is the ZVA service name you want to interface, so type in _"delegation-zebra-workstationconnect-api-access-configuration-service"_
* **Caller Package Name**: this is your app's "**applicationId**" as found in the module Build.gradle file under the defaultConfig section; e.g. _"com.zebra.wsc-sample-app"_
* **Caller Signature**: your app signature in DER format, provided in a *.CRT file. To get the certificate, see the next paragraph.

Be sure the app you are going to authorize is already installed

### Extracting an app signature

Follow this link [https://techdocs.zebra.com/emdk-for-android/latest/samples/sigtools/](https://techdocs.zebra.com/emdk-for-android/latest/samples/sigtools/) to get the basic instructions on how to extract the app signature.

Tip: along the development stage, when your app is still in a debug flavor,
* build your app as apk
* locate the apk file and copy it to the same folder as SigTools.jar
* create a batch procedure that looks like this one
  
  
    ![image](https://github.com/NDZL/-blog-WSC-DEV-UG/assets/11386676/30b21f89-dfc0-40a9-8acd-0e95e4eb317d)
* from Stagenow link the app-debug.crt file to the Caller Signature field
* update the signature in Stagenow once you release your app signed with a production key

<br>  

<br>  

<br>  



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

