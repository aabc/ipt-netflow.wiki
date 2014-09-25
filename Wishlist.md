Possible development directions:

- [ ] BGP support, i.e. filling of src/dst AS fields;
- [ ] filling AS from routing realm (tclassid); ([quagga realms](http://linux.mantech.ro/quagga+realm_en.php) patch is not maintained since 2009-07-24, quagga-0.99.14)
- [x] IPv6 support;
- [x] NAT start/stop events (NEL) support; for both v9 and v5 protocol;
- [x] ip and tcp options for flows (for v9);
- [x] nexthop field;
- [ ] <s>arptables, brtables; (not really needed)</s>
- [x] Flow sampling;
- [x] Option Templates;
 - [x] Metering Statistics, Metering Reliability Statistics, Exporting Reliability Statistics
 - [x] Flow sampling mode
 - [x] Interfaces Names
 - [x] Meering/Exporting process identification (for version string)
- [x] SNMP support; (probably net-snmp plug-in)
- [ ] split destinations;
- [ ] TCP, SCTP destination;
