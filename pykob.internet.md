# pykob.internet — connect to remote stations over the internet

**Source code:** [pykob/internet.py](https://github.com/MorseKOB/PyKOB/blob/master/pykob/internet.py)

This module defines a class whose objects correspond to telegraph wires, using the facilities of the internet and the KOB server.

## Internet class

_class_ pykob.internet.**Internet**(_officeID, callback=None_)
* _officeID_: a string containing identifying information (e.g., office call, name, location)
* _callback_: function called whenever a [code sequence](Code-sequences#code-sequences) is received from the internet

### Internet methods

Internet.**connect**(_wireNo_)
* _wireNo_: the KOB wire to connect to

Internet.**disconnect**()

Internet.**read**()
* returns the next code sequence coming in from the wire; if there's a discontinuity in the packet sequence numbers then the first element of the returned code sequence is changed to -32767 (-0x7fff); this can either mean a different station has started sending, in which case the second element will be +1, or a packet has been dropped by the network

Internet.**write**(_code_)
* _code_: the code sequence to be sent

Internet.**set_officeID**(officeID)
* _officeID_: the office/station ID to be used on the connected wire

Internet.**monitor_IDs**(ID_callback)
* _ID_callback_: the function to call when incoming and outgoing station IDs are detected

Internet.**monitor_sender**(sender_callback)
* _sender_callback_: the function to call when a sender is detected

### Internet attribute

Internet.**tLastListener**
* the most recent time some other station on the same wire sent an ID or code packet (this read-only attribute can be used to determine whether an active listener is on the wire)

### Callback functions

_callback_(_code_)
* _code_: a code sequence received from the internet

_ID_callback_(_id_)
* _id_: the office ID that was sent or received

_sender_callback_(_id_)
* _id_: the sender's office ID
