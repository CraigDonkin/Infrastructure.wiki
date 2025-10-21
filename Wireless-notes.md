# Authentication types

* Wired Equivalent Privacy (WEP)
    * Outdated
    * Insecure
* WiFi Protected Access (WPA)
    * Temporal Key Integrity Protocol (TKIP)
* WPA2
    * AES
* WPA3
    * Most secure option


# Wireless pentest

* Passphrase complexity
* Configuration
    * Encryption protocols
    * Authentication methods
    * Network segregation
* Infrastructure
* Clients

# 802.11

* MAC Frame
* Management frames
    * Allows the access point and client to control the connection.
    * Beacon Frame
        * Used by the AP to communicated its presence to the client or station 
        * Includes information such as the ciphers, auth types and SSD
    * Probe Request & Probe Response 
        * Allow the client to discover access points. 
    * Authentication Request & Response
        * Used to identify the client to the AP
    * Association/Reassociation Requests
        * Sent after authentication to indicate if the client was able to associate with the AP.
    * Disassociation/Deauthentication
        * Sent from the AP to the client
        * Used to terminate the connection
        * Can be used to capture handshake captures and cause a Denial of Service

# Viewing the connection cycle in wireshark


| Connection phase                                           | Wireshark filter                                                                  |
|------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Beacon Frames                                              | (wlan.fc.type == 0) && (wlan.fc.type_subtype == 8)                              |
| Probe Request frames from the client                       | (wlan.fc.type == 0) && (wlan.fc.type_subtype == 4)                              |
| Probe request frames from the AP                           | (wlan.fc.type == 0) && (wlan.fc.type_subtype == 5)                              |
| Authentication Request and Response                        | (wlan.fc.type == 0) && (wlan.fc.type_subtype == 11)                             |
| Association Request from the station                       | (wlan.fc.type == 0) && (wlan.fc.type_subtype == 0)                              |
| Association response                                       | (wlan.fc.type == 0) && (wlan.fc.type_subtype == 1)                              |
| View Eaopol frames                                         | eapol                                                                           |
| Disassosiation and deauthentication frames                 | (wlan.fc.type == 0) && (wlan.fc.type_subtype == 12) or (wlan.fc.type_subtype == 10) |





 
