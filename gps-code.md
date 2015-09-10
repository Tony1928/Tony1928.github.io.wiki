<pre>
###demo1a for gps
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
cik = cikDict["gps"]
#print cik
device = ['condition', 'message','number','TEMP1','GPSdata']
dataport_alias = device[4]
#val_to_write = "2408.448_12041.158" #'Data'
val_la = 2408.000
val_lu = 12041.000 

while True:
    try:
        la_d = randint(0,20)/1000.0                       ###random value 0-999
        lu_d = randint(0,20)/1000.0
        val_la = val_la + la_d
        val_lu = val_lu + lu_d
        val_to_write = "%s_%s" % (str(val_la), str(val_lu))                     ###'Data' to update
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