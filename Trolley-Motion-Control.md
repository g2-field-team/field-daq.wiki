### Connecting to the backend (g2field-be)
"mhttpd" should be always running on g2field-be. If you are using any control room desktops, put `g2field-be:8080` to the address bar of the browser, and the Midas status page will show up. If not, ssh to g2field-be and check if mhttpd is running well. If you are using your laptop (on the fgz network), ssh to g2field-be and forward the 8080 port: `ssh -L8080:localhost:8080 newg2@g2field-be`. If you are not on fgz network, ssh through G2Muon@g2gateway01.fnal.gov. (kinit before you run ssh)
### Start Hardware
### Start frontend
### DAQ operations