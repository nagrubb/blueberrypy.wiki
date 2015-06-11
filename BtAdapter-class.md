The BtAdapter class deals with all Bluetooth adapter actions.

#### Namespace
`from blueberrypyhelper import BtAdapter`

#### Creation
##### BtAdapter(id)
`btAdapter = BtAdapter(0)  #create BtAdapter for hci0`

#### Actions
##### Start Scanning
`success = btAdapter.enableScanning()`

##### Stop Scanning
`success = btAdapter.disableScanning()`

##### Scan Results
    import time    
    from blueberrypyhelper import BtAdapter

    class CustomScanner(BtAdapter):
      def __init__(self):
         BtAdapter.__init__(self, 0)  #use hci0
    
      def onAdvertisementScanned(self, adv):
        #Handle advertisement
        self.printAdvertisement(adv)
 
     scanner = CustomScanner()
     scanner.enableScanning()
     time.sleep(5)
     scanner.disableScanning()
