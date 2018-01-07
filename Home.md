Welcome to the cAsus-tweaks wiki!

=== Edit: There is a solution: 
While trying to compare the differences in system state when charging normally vs slowly by mistake I echoed into my /sys/ dir and it restarted charging at the faster rate. I need to figure out what it was but it should be a simple echo to restart fast charging. 

`sudo find -L /sys/class/ -maxdepth 7 -type f 2>/dev/null | grep -e power -e AC -e BAT -e supply  > /tmp/to.css ; len=$(cat /tmp/to.css | wc -l) ; offset=0 ; chunk=1000; end=$((offset+chunk)) ; while [ $offset -lt $len ]  ; do sudo head $(cat /tmp/to.css | awk -v voff=$offset -v vend=$end ' NR > voff && NR<= vend { print } ') ; offset=$end ; end=$((end + chunk)) ; done > ~/Documents/sfast.css 2>/dev/null`
 
`cat  ~/Documents/sfast.css | grep "power_on"  -A 1 ; cat  ~/Documents/sslow.css  | grep "power_on" -A 1`
(did this before but it's probably the above cat  `~/Documents/sfast.css | grep "power_on"  -A 1 ; cat  ~/Documents/sslow.css  | grep "power_on" -A 1`

=== The following is not needed

I'm sure the code here withe ectool can fix the charging problem
https://chromium.googlesource.com/chromiumos/platform/ec/+/master/test/charge_manager.c