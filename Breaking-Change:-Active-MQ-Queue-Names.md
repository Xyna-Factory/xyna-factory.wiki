### Active MQ Queue Names
* Component: xyna-factory/modules/xact/queue/activemq
* Inactive in: 10.5.0.0
* Active in: 10.6.0.0
* Activate by setting the XynaProperty: 'xact.activemq.filter.forwarding.useLegacyOrdertype' to false
* Deactivate by setting the XynaProperty: 'xact.activemq.filter.forwarding.useLegacyOrdertype' to true
* Description: Determine the ordertype called by ActiveMQForwardingFilter. If the XynaProperty is set to true (legacy), the ordertype is ```xact.activemq.filter.forwarding.``` followed by the external queue name with the first letter capitalized. If the XynaProperty is set to false (new), the ordertype is ```xact.activemq.filter.forwarding.ProcessActiveMQMessage.queue=``` followed by the queue name.