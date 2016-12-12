I plan to clean up and move these pages later, but I thought I should get something public for the team for now.

# libfid

- Make sure [libfid](https://github.com/mwsmith2/libfid) is installed on your virtual machine
- Check the Redmine link [here](https://cdcvs.fnal.gov/redmine/projects/gm2dqm/repository/show/art/field?rev=feature%2Ftier0v7-field)
  - The CMakelist.txt file in the linked folder shows how to link the library
  - The FixedProbeLibFidExample_module.cc file shows example usage

# DQM
## Setup
- Get the example working by following Aaron's instructions [here](https://cdcvs.fnal.gov/redmine/projects/gm2dqm/wiki/Installation_guide)
  - I'd recommend installing node using nvm(https://github.com/creationix/nvm)
- Once the example is working, my code should for delivering the layout at least

## Running
- Launch the node server in a terminal with `node indexFixedProbe.js`
- I would then run the fixed probe online publisher to push example data, but there is no test data in the repo
- Point your web browser at http://localhost:3334 and you should see the layout for fixed probe displays

## Important files ([art](https://cdcvs.fnal.gov/redmine/projects/gm2dqm/repository/show/art/field?rev=feature%2Ftier0v7-field) & [node](https://cdcvs.fnal.gov/redmine/projects/gm2dqm/repository/show/node?rev=feature%2Ftier0v7-field))
- node/indexFixedProbes.js 
  - the is the server side node code
  - register data streams here and setup the link serving here
- art/field/FixedProbeOnlinePublisher_module.cc
  - this interfaces with some art data source to stream in data (online or not)
  - then packages the data into labeled messages to be push over zmq
- node/field/
  - views - all the files in here control the html templates (pug templating + bulma css)
  - public/scripts/ - all the javascript code to create plots and visuals
  - public/style.css - custom stylesheet for certain containers like 'ring', 'yoke'