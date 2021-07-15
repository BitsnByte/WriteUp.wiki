[Reference to Mobile Application Testing](https://www.youtube.com/watch?v=KWofjrHNNqs&list=WL&index=1&t=2030s)

### Configure Zap with IOS Device   
Limitation with IOS, certificate cannot be copy to device.  
workaround: Run HTTP base server to download certificate  
``python2 -m SimpleHTTPServer 8888``

### Configure ZAP with iOS device  
configure proxy to download the certificate
on the iOS device, go to   
``Settings > General > About > Certificate Trust Settings``  
Enable FULL TRUST for ROOT CERTIFICATES for OWASP ZAP Proxy Root CA
Then change the proxy settings of the connected Wifi to the system IP of where the Zap is running and where the proxy listener is running

Now traffic is filtered through ZAP Zed Attack.