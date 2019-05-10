## Welcome to the Nexo-BCX19 wiki!

![NEXO BCX19 Toolkit](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%20BCX19%20Toolkit.PNG?raw=true)

<br/><br/>
## Tutorials:

* ### NEXO 
    Oficial Handbook for customers: https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/3608870A47_AE_EN_NEXO-V1300.pdf
    
    Open Protocol (Standard Tightening Protocol) java test program: https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/OpenProtocol%20Test%20Server.zip
  <br/><br/><br/>
* ### NEXO Real Time Interface
    #### Read and write commands using TCP/IP socket
     
     Handbook link : https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/Nexo%20TCP%20Socket%20JSON%20Interface.pdf
     
     NEXO RPC ("Remote Procedure Call") QT Example program to test the TCP/IP socket interface from nexo: https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NexoRPC.zip

    <br/><br/><br/>



* ### NEXO + Azure Cloud
    #### Send tightening data (e.g. torque, angle, quality status, timestamp etc) to Azure Cloud using Azure SDK.
   
    ![Nexo Ecosystem](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%20Ecosystem.PNG?raw=true)

    OK/NOK Nexo Tightening Curves

    ![NEXO Curves](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%20Curves%20Azure.PNG?raw=true)
    

    <br/>
    Python sample code for sending data to Azure Cloud:  
    https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/ftp-2-azure-nexo.py 
    <br/>
    
    `Requirements:`

    * Azure SDK for Python:  
      https://github.com/Azure/azure-sdk-for-python
   
    * Putty or VNC Viewer:  
      https://www.putty.org/  
      https://www.realvnc.com/de/connect/trial/

    * Raspberry Pi Login Info:  
      IP Address: 100.100.200.151... 100.100.200.161  
      Subnetmask: 255.255.0.0  
      User: pi  
      Password: raspberry  
     
    * Nexo FTP Client Setup:  
      https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%20-%20FTP%20Client%20Setup%20Handbook.docx

    * NEXO 
      IP Address: 100.100.200.162... 100.100.200.172  
      Subnetmask: 255.255.0.0  
      Username: Bosch  
      Password: Robert  

    <br/><br/><br/>


* ### NEXO + PiCamera + Azure Cloud

     #### Send images from the Nexo PiCamera to the Azure Cloud using Microsoft Azure SDK.
    
     ![NEXO Camera Azure Images](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%20Camera%20Azure%20Images.PNG?raw=true)

     ![TensorFlow Nexo](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/NEXO%20PiCamera.PNG?raw=true)

     <br/>    
     Python sample code for sending image to the Azure Cloud every 5 sec.

     https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/image-2-cloud-nexo-sample-image-each-5-secs.py
     <br/>
     
     
     Or execute from Raspberry Pi using Putty or VNC Viewer:
     
     `python /home/pi/Schreibtisch/azure-nexo-client/image-2-cloud-nexo-sample-image-each-5-secs.py`
     
     `Requirements:`

     * Azure SDK for Python:  
       https://github.com/Azure/azure-sdk-for-python  

     * Putty or VNC Viewer:  
       https://www.putty.org/  
       https://www.realvnc.com/de/connect/trial/

     * Raspberry Pi Login Info:  
       IP Address: 100.100.200.151... 100.100.200.161  
       Subnetmask: 255.255.0.0  
       User: pi  
       Password: raspberry
     <br/><br/><br/>


* ### NEXO + Bosch XDK + Azure Cloud
    #### Send audio data or any other sensor data with NEXO + Bosch XDK
    <br/>
    XDK sensors and interfaces:

    ![Bosch XDK](https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/XDK%20Sensors%20and%20Interfaces.png?raw=true)

    XDK userguide:
    
    https://github.com/Nexo-BCX19/Nexo-BCX19/blob/master/XDK_Datasheet.pdf   
    <br/>
    
    C sample for recording and sending audio data with XDK:
    
    FEHLT
    <br/><br/><br/>
