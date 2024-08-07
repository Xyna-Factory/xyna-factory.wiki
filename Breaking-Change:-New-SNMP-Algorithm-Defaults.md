### New SNMP Algorithm Defaults
* Component: xyna-factory/modules/xact/snmp
* Inactive in: 10.0.0.0
* Active in: 10.1.0.0
* Activate by setting the XynaProperties: 'xact.snmp.v3.authalgorithm' to 'SHA-256' and 'xact.snmp.v3.privalgorithm' to 'AES-128'
* Deactivate by setting the XynaProperties: 'xact.snmp.v3.authalgorithm' to 'MD5' and 'xact.snmp.v3.privalgorithm' to 'DES'
* Description: Use the XynaProperties 'xact.snmp.v3.authalgorithm' and 'xact.snmp.v3.privalgorithm' to configure default algorithms for snmp.