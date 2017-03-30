# g-2 Field-DAQ Machines

You must have a kerberos account to get access.  The method we use is to jump into the FNAL network via a gateway, then jump to destination machine.  Email mwsmith2@uw.edu or rhong@anl.gov to be added to the .k5login file for a machine.

## Machines
- `g2gateway01.fnal.gov` - the access point
- `g2field-be.fnal.gov` - the field-daq backend
- `g2field-fe1.fnal.gov` - the front-end machine for trolley, fluxgates, and surface coils
- `g2field-fe2.fnal.gov` - the front-end machine for fixed probes
- `g2field-server.fnal.gov` - a machine for local data access and nearline analysis
- `192.168.31.106` - CENPA machine used for initial probe data taking

## Example ssh config
If you want simplified ssh setup, add these lines to your `~/.ssh/config` file.

```
Host g2gate
	HostName g2gateway01.fnal.gov
	User G2Muon

Host field-server
	HostName g2field-server.fnal.gov
	User newg2
	ProxyCommand ssh g2gate -W %h:%p

Host field-be
	HostName g2field-be.fnal.gov
	User newg2
	ProxyCommand ssh g2gate -W %h:%p

Host field-fe1
	HostName g2field-fe1.fnal.gov
	User newg2
	ProxyCommand ssh g2gate -W %h:%p

Host field-fe2
	HostName g2field-fe2.fnal.gov
	User newg2
	ProxyCommand ssh g2gate -W %h:%p

Host field-cenpa
	HostName 192.168.31.106
	User cenpa
	ProxyCommand ssh g2gate -W %h:%p

```