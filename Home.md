Welcome to the oraclemonitorREST wiki!

Endpoints :
    
* ` http://0.0.0.0:5600/sysinfo`
*  `http://0.0.0.0:5600/basicinfo                `
*  `http://0.0.0.0:5600/temptbslist                 `
*  `http://0.0.0.0:5600/tbslist`
*  `http://0.0.0.0:5600/defaulttbslist`
*  `http://0.0.0.0:5600/userspaceused`
*  `http://0.0.0.0:5600/tbsquota`
*  `http://0.0.0.0:5600/fralist`
*  `http://0.0.0.0:5600/recolist`
*  `http://0.0.0.0:5600/datafilelist`
*  `http://0.0.0.0:5600/loginfo`
*  `http://0.0.0.0:5600/alertlog`
*  `http://0.0.0.0:5600/rmanstartnstop`
*  `http://0.0.0.0:5600/rmanrunning`
*  `http://0.0.0.0:5600/rmanhist`
*  `http://0.0.0.0:5600/`



 

    api.add_resource(Frastatus, '/')
    api.add_resource(Recousage, '/')
    api.add_resource(Datafileusage, '/')
    api.add_resource(Loginfo, '/')
    api.add_resource(Alertlog, '/')
    api.add_resource(Rmanstartnstop, '/')
    api.add_resource(Rmanrunning, '/')
    api.add_resource(Rmanhistory, '/')
    api.add_resource(Listenerlog, '/listenerlog')
    api.add_resource(Lockedobj, '/lockedobj')
    api.add_resource(Pgainfo, '/pgainfo')
    api.add_resource(Asmdiskinfo, '/asmdiskinfo')
    api.add_resource(Asmstatinfo, '/asmstatinfo')
    api.add_resource(Racinstance, '/racstat')
    api.add_resource(Sshconnectivity, '/ssh')
    api.add_resource(Statgather, '/statgather')