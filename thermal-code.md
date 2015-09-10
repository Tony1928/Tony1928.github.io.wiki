<pre>
###demo1a for thermal
import pprint, pickle
from pyonep import onep
import shlex, subprocess
from random import randint
from time import sleep

o = onep.OnepV1()
pickle_file = open('cikDict.pkl', 'rb')
cikDict = pickle.load(pickle_file)
pprint.pprint(cikDict)
print '--------------------------------'
pickle_file.close()

###cik and device----------------------------------
cik = cikDict["thermal"]
#print cik
device = ['condition', 'message','number','TEMP1','GPSdata']
dataport_alias = device[3]

while True:
    try:
        command_line = "cat /sys/class/thermal/thermal_zone0/temp"
        args = shlex.split(command_line)
        p=subprocess.Popen(args,stdin=subprocess.PIPE,stdout=subprocess.PIPE)
        thermal = int(p.communicate()[0])/1000.0    ###real cpu thermal
        p.stdin.close()
        p.stdout.close()
        val = randint(0,99)/10.0                    ###random value 0-10
        val_to_write = thermal + val                ###'Data' to update
        testvar = o.write(
                          cik,
                          {"alias": dataport_alias},
                          val_to_write,
                          {})
        print testvar
        isok, response = o.read(
                                cik,
                                {'alias': dataport_alias},
                                {'limit': 1, 'sort': 'desc', 'selection': 'all'})
        if isok:
          # expect Read back [[1374522992, 1]]
            print("Read back %s" % response)
        else:
          print("Read failed: %s" % response)
    except:
	    print "no-internet-connection"
	finally:
	    pass
    sleep(10)
</pre>