#!/bin/sh
while [ 1 == 1 ]
do
DATE=$(date '+%Y%m%d')
CL_LOG=$(tail -5 /var/log/cluster/corosync.log)
CR_LOG=$(tail -5 /home/ttpl/test.txt)
clear;
echo "Current Time: $(date)\n"
echo "==============================="
echo "Tail of corosync log\n :$CL_LOG"
echo "==============================="
echo "Tail of cronn log :$CR_LOG"
echo "==============================="
echo "Press Ctrl+c to quit"
crm status
service httpd status
service nocout-etl status
service snmpd status
service crond status
#service redis status
echo "Press Ctrl+c to quit"
sleep 2
done
~
#!/bin/sh
while [ 1 == 1 ]
do
DATE=$(date '+%Y%m%d')
CL_LOG=$(tail -5 /var/log/cluster/corosync.log)
CR_LOG=$(tail -5 /home/ttpl/test.txt)
clear;
echo "Current Time: $(date)\n"
echo "==============================="
echo "Tail of corosync log\n :$CL_LOG"
echo "==============================="
echo "Tail of cronn log :$CR_LOG"
echo "==============================="
echo "Press Ctrl+c to quit"
crm status
service httpd status
service nocout-etl status
service snmpd status
service crond status
#service redis status
echo "Press Ctrl+c to quit"
sleep 2
done
~
