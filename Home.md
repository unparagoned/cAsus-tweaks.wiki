Welcome to the cAsus-tweaks wiki!

=== Edit: There is a solution: (Or maybe I just overwrote the charge time?)
While trying to compare the differences in system state when charging normally vs slowly by mistake I echoed into my /sys/ dir and it restarted charging at the faster rate. I need to figure out what it was but it should be a simple echo to restart fast charging. 

`sudo find -L /sys/class/ -maxdepth 7 -type f 2>/dev/null | grep -e power -e AC -e BAT -e supply  > /tmp/to.css ; len=$(cat /tmp/to.css | wc -l) ; offset=0 ; chunk=1000; end=$((offset+chunk)) ; while [ $offset -lt $len ]  ; do sudo head $(cat /tmp/to.css | awk -v voff=$offset -v vend=$end ' NR > voff && NR<= vend { print } ') ; offset=$end ; end=$((end + chunk)) ; done > ~/Documents/sfast.css 2>/dev/null`
 
`cat  ~/Documents/sfast.css | grep "power_on"  -A 1 ; cat  ~/Documents/sslow.css  | grep "power_on" -A 1`
(did this before but it's probably the above cat  `~/Documents/sfast.css | grep "power_on"  -A 1 ; cat  ~/Documents/sslow.css  | grep "power_on" -A 1`

history in case
` 2282  sudo find -L /sys/class/ -maxdepth 6 -type f 2>/dev/null | grep -e power -e AC -e BAT -e supply  > /tmp/to.css ; len=$(cat /tmp/to.css | wc -l) ; offset=0 ; chunk=1000; end=$((offset+chunk)) ; while [ $offset -lt $len ]  ; do sudo head $(cat /tmp/to.css | awk -v voff=$offset -v vend=$end ' NR > voff && NR<= vend { print } ') ; offset=$end ; end=$((end + chunk)) ; done > ~/Documents/soff.css
 2283  cat ~/Documents/soff.css 
 2284  sudo find -L /sys/class/ -maxdepth 7 -type f 2>/dev/null | grep -e power -e AC -e BAT -e supply  > /tmp/to.css ; len=$(cat /tmp/to.css | wc -l) ; offset=0 ; chunk=1000; end=$((offset+chunk)) ; while [ $offset -lt $len ]  ; do sudo head $(cat /tmp/to.css | awk -v voff=$offset -v vend=$end ' NR > voff && NR<= vend { print } ') ; offset=$end ; end=$((end + chunk)) ; done > ~/Documents/soff.css 2>/dev/null
 2285  cat ~/Documents/soff.css | wc -l
 2286  cat ~/Documents/soff.css | head
 2287  sudo find -L /sys/class/ -maxdepth 7 -type f 2>/dev/null | grep -e power -e AC -e BAT -e supply  > /tmp/to.css ; len=$(cat /tmp/to.css | wc -l) ; offset=0 ; chunk=1000; end=$((offset+chunk)) ; while [ $offset -lt $len ]  ; do sudo head $(cat /tmp/to.css | awk -v voff=$offset -v vend=$end ' NR > voff && NR<= vend { print } ') ; offset=$end ; end=$((end + chunk)) ; done > ~/Documents/sslow.css 2>/dev/null
 2288  suspend
 2289  sudo find -L /sys/class/ -maxdepth 7 -type f 2>/dev/null | grep -e power -e AC -e BAT -e supply  > /tmp/to.css ; len=$(cat /tmp/to.css | wc -l) ; offset=0 ; chunk=1000; end=$((offset+chunk)) ; while [ $offset -lt $len ]  ; do sudo head $(cat /tmp/to.css | awk -v voff=$offset -v vend=$end ' NR > voff && NR<= vend { print } ') ; offset=$end ; end=$((end + chunk)) ; done > ~/Documents/sfast.css 2>/dev/null
 2290  vimdiff ~/Documents/sfast.css  ~/Documents/sslow.css 
 2291  diff -C ~/Documents/sfast.css  ~/Documents/sslow.css 
 2292  diff -c ~/Documents/sfast.css  ~/Documents/sslow.css 
 2293  diff -c ~/Documents/sfast.css  ~/Documents/sslow.css  | sed '/time/d'
 2294  diff -c ~/Documents/sfast.css  ~/Documents/sslow.css  | sed '/time/d' | sed '/ms/d'
 2295  diff -c ~/Documents/sfast.css  ~/Documents/sslow.css  
 2296  cat  ~/Documents/sfast.css | grep "power_on"  ~/Documents/sslow.css  
 2297  cat  ~/Documents/sfast.css | grep "power_on"  -A 1 ; cat  ~/Documents/sslow.css  | grep "power_on" -A 1
 2298  --- 118163,118172 ----
 2299  ! 370073
 2300  ! 6685936
 2301  cat  ~/Documents/sfast.css | grep "power_on"  -A 1 ; cat  ~/Documents/sslow.css  | grep "power_on" -A 1
 2302  cat  ~/Documents/sfast.css | grep "power_on"  ~/Documents/sslow.css  
 2303  cat  ~/Documents/sfast.css | grep "power_on"  -A 1 ; cat  ~/Documents/sslow.css  | grep "power_on" -A 1
`

=== The following is not needed

I'm sure the code here withe ectool can fix the charging problem
https://chromium.googlesource.com/chromiumos/platform/ec/+/master/test/charge_manager.c