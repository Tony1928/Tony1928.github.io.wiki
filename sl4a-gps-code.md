import android, time 
droid = android.Android() 

droid.startLocating() 
time.sleep(60) 

for i in range(100):
    loc = droid.readLocation().result 
    #print "-----------loc----------"
    #print loc
    if loc == {}:
        loc = getLastKnownLocation().result 
        droid.getLastKnownLocation()

    if loc != {}:
        try:
            n = loc['gps'] 
        except KeyError:
            n = loc['network'] 
        la = n['latitude'] 
        lo = n['longitude'] 

    address = droid.geocode(la, lo).result 
    print "-------address------------"
    #print address
    print la, " ",lo
    #stri = 'hello'+str(i)
    droid.makeToast(str(la)+" : "+str(lo))
    time.sleep(5)
droid.stopLocating()
##
#droid.eventWaitFor('location', 60000)