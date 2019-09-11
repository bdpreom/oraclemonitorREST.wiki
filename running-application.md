to run the application 👍 

* chmod +x run.py
* python3 run.py


`_ env_name = 'development'_`
  `_app = create_app(env_name)_`
  `_# run app_`
  `_app.run(host='0.0.0.0',port = 5600)_`

you can change the port at app.py file by defualt its running on 5600 port

change to env_name to = production while running in prod server .