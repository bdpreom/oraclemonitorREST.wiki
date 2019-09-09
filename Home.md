Welcome to the oraclemonitorREST wiki!

Endpoints :
    
 http://0.0.0.0:5600/sysinfo
 http://0.0.0.0:5600/basicinfo                
 http://0.0.0.0:5600/temptbslist                 
 http://0.0.0.0:5600/tbslist
 http://0.0.0.0:5600/defaulttbslist
 http://0.0.0.0:5600/userspaceused
 http://0.0.0.0:5600/tbsquota
 http://0.0.0.0:5600/fralist
 http://0.0.0.0:5600/recolist
 http://0.0.0.0:5600/datafilelist
 http://0.0.0.0:5600/
http://0.0.0.0:5600/
http://0.0.0.0:5600/
http://0.0.0.0:5600/
http://0.0.0.0:5600/
http://0.0.0.0:5600/



 

    api.add_resource(Frastatus, '/')
    api.add_resource(Recousage, '/')
    api.add_resource(Datafileusage, '/')
    api.add_resource(Loginfo, '/loginfo')
    api.add_resource(Alertlog, '/alertlog')
    api.add_resource(Rmanstartnstop, '/rmanstartnstop')
    api.add_resource(Rmanrunning, '/rmanrunning')
    api.add_resource(Rmanhistory, '/rmanhist')
    api.add_resource(Listenerlog, '/listenerlog')
    api.add_resource(Lockedobj, '/lockedobj')
    api.add_resource(Pgainfo, '/pgainfo')
    api.add_resource(Asmdiskinfo, '/asmdiskinfo')
    api.add_resource(Asmstatinfo, '/asmstatinfo')
    api.add_resource(Racinstance, '/racstat')
    api.add_resource(Sshconnectivity, '/ssh')
    api.add_resource(Statgather, '/statgather')