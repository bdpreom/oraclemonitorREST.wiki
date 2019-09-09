change your database settings in **dbconnect.ini**


_`[oracleDB]`_
_`ip = 192.168.1.159`_
_`port = 1521`_
_`SID = 'shadman'`_
_`username = shadman`_
_`password = shadman`_

-----------------------------------------------------------------

change your ssh settings in **queryclass.py**

* `gateway_session = SSHSession('localhost','oracle', password='shadman').open()`
* `remote_session = gateway_session.get_remote_session('localhost','oracle',password='shadman')`

---------------------------------------------------------------------

for listener log and alert log collect connect to oracle as sysdba and perform followings:

sql scripts are available at sql file in the project.

------------------------------------------------------------------------
for performing stat gather as a post request give your input in queries.py

`* statgather = {`
`*     'schemastatgather' : schemastatgather,`
`*     'tablestatgather': tablestatgather,`
`*     'indexstatgather': indexstatgather,`
`*     'systemstatgather' : systemstatgather`
`* }`

