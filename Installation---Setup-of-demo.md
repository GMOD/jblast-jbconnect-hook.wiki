Blast Database can be found here.
`ftp://ftp.ncbi.nlm.nih.gov/blast/db/`

However, this is a prepared HTGS blast database (about 6GB) that can be use for demo purposes.
`https://berkeley.box.com/s/t5vqmgpnvc3g48m9lmjwe437s7i3fdna`

Install galaxy
`git clone https://github.com/galaxyproject/galaxy.git`

Install jbrowse
`git clone https://github.com/GMOD/jbrowse.git`

Install jbserver
`Git clone https://github.com/GMOD/jbserver.git`
`npm install bower -g`
`cd jbserver`
`./setup.sh`

Install jblast
`cd jbserver`
`npm install jbh-jblast`

Launch Galaxy Server
`Sh run.sh`

Galaxy URL: http://localhost:8080
* Register a new user (Menu: Login or Register --> Register)
* Login
* Generate and API key (Menu: User-->Preferences-->Manage API Key, Create New Key)

Edit config.js, referencing jbrowse path, galaxy path and galaxy API key.
Edit config.js add paths:
```
	module.exports = {
	  jbrowse: {
	    galaxy: {
	      galaxyPath: '/var/www/html/3galaxy',
	      galaxyAPIKey: 'b00dcb62559547fcf7c455699e37d6b1'
	    },
	    jbrowsePath: '/var/www/html/3jbrowse/'
	  }
	}
```

`./jbutil --setupdata`
`./jbutil --blastdbpath <path to blast database>`

Edit the galaxy.ini file in the galaxy/config directory to add make the user an admin.
`admin_users = ericiam@berkeley.edu`

Restart galaxy server (sh run.sh)

This setups up galaxy with galaxy.ini, and Jblast simulation tools, creates Jblast Tools in the Galaxy sidebar.
`npm install jblast-simtool -g`
`./jbutil --setuptools`

Setup database path
`./sbutil --blastdbpath <path>`

Restart Galaxy

This setup sample workflows and are examples of how the workflow should be configured
`./jbutil --setupworkflows (optional - for demos)`

This copies a sample index.html file to the jbrowse directory (making a backup of the original)
`./jbutil --setupindex`

This will create a new history if historyName is defined, defaults is "Unnamed history"
`./jbutil --setuphistory (optional)`


