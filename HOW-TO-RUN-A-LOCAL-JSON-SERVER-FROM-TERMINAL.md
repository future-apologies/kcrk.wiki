in order to simulate and run a database locally follow these steps:

open a new terminal window
start a json server watching our server/data.json file with npx by running:

`npx json-server --watch server/data.json --port 8000`

the terminal should indicate that a server is running by displaying this message:

 _\{^_^}/ hi!_

  _Loading server/data.json_
  _Done_

  _Resources_
  _http://localhost:8000/products_

  _Home_
  _http://localhost:8000_


once the server is 'watch'ing data.json, just open a new terminal window and run start like so: 

`npm run start`

